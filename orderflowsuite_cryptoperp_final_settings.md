# Konfigurasi Final & Absolut — OrderFlowSuite CryptoPerp (Quantower)

Dokumen ini merupakan spesifikasi konfigurasi **final dan absolut** untuk seluruh lima indikator `OrderFlowSuite.Crypto` (`QbitPort_HvnProfile_Crypto`, `DeltaProfile_Crypto`, `QbitPort_ImbalanceLevels_Crypto`, `AbsorptionMarkers_Crypto`, dan `QbitPort_HeavyAbsorption_Crypto`) beserta seluruh **Composite Profile dari Weekly hingga 1H**.

Seluruh angka di bawah telah dikalibrasi langsung terhadap logika matematika dan arsitektur kode sumber C# (`OrderFlowSuite.Crypto.Core`, `CanonicalEffectiveStep`, `CryptoMath`, `OrderFlowLevelBus`, `BusHistory`, dan lima engine indikator) untuk pasar **Linear Crypto Perpetual Futures** (Binance USDT-M, Bybit Linear, Hyperliquid) yang beroperasi 24/7 berbasis UTC.

---

## 1. Arsitektur Chart, Aturan Bus, & Urutan Loading Mutlak

### 1.1 Spesifikasi Chart Utama Tunggal
Berdasarkan `OrderFlowLevelBus.Scope(Symbol, HistoricalData)` di `BusHistory.cs`, isolasi bus dikunci pada kombinasi **`ConnectionId + SymbolId + Chart Aggregation Period`**. Jika publisher dan consumer dipasang di timeframe chart berbeda, keduanya **tidak akan saling berkomunikasi**.

| Parameter Chart | Nilai Final Absolut | Rasional Arsitektur Kode |
|---|---|---|
| **Chart Timeframe Utama** | **`5m` (5 Menit)** | Memenuhi syarat `QbitCalendar.AlignedTimeBarTicks` (habis membagi `30m` untuk slot `RTH`/`ON` sekaligus habis membagi `60m` untuk `Weekly`/`4H`/`1H`), menjaga sinyal `AbsorptionMarkers` dan `HeavyAbsorption` bersih dari micro-noise `1m`, serta membuat `MaxBars = 25000` mencakup **86,8 hari (~12,4 minggu)** agar profil **Weekly** selalu terindeks penuh di chart yang sama. |
| **Volume Analysis Mode** | **Tick / Trade (Bid × Ask)** | Wajib aktif dengan data footprint penuh (`IsRequirePriceLevelsCalculation = true`). |
| **Kontrak yang Didukung** | **Linear USDT-M / USDC-M Perp** | Formula `DualGate.Row = Price × Volume` mengasumsikan volume dalam base-asset dan quote USD/USDT 1:1. Jangan gunakan pada kontrak Inverse (Coin-M). |
| **Urutan Loading (Wajib)** | **1. Publishers → Tunggu Indexing → 2. Consumers** | Muat 5× `HvnProfile`, 2× `DeltaProfile`, dan 1× `ImbalanceLevels` terlebih dahulu hingga seluruh histori volume selesai terindeks. Baru muat `AbsorptionMarkers` dan `HeavyAbsorption`. Setiap kali mengubah setting publisher, **re-init/reload** kedua consumer agar badge historis terhitung ulang. |

### 1.2 Global Canonical Effective Step (Wajib Identik di Semua Instance HVN)
Fungsi `OrderFlowLevelBus.StepAt` memilih step dengan prioritas `Locked > Warm-up`, lalu **nilai `Step` terkecil**. Agar tidak terjadi pergeseran grid antar-timeframe, seluruh 5 instance `HvnProfile` **wajib** memakai parameter Canonical Step yang **100% identik**:

| Parameter `[Crypto]` di HVN | Nilai Absolut | Fungsi dalam `CanonicalEffectiveStep.cs` |
|---|---|---|
| `[Crypto] Enable 24/7 Calendar (No Weekend Skip)` | **`true`** | Menonaktifkan libur/akhir pekan CME; membuka sesi 24/7. |
| `[Crypto] Session mode` | **`UtcDaily`** | **Mutlak.** `DeltaProfile` (`BlockCalendar.cs`) dan `AbsorptionMarkers` (`Session.cs`) secara internal mengunci kalender ke **UTC**. `UtcDaily` menyinkronkan rollover step, blok harian, dan siklus funding 8-jam (`00:00`, `08:00`, `16:00 UTC`). |
| `[Crypto] Enable Canonical Effective Step` | **`true`** | Mengganti native tick mikro exchange dengan grid adaptif yang dikunci per hari UTC. |
| `[Crypto] Manual step override (0 = auto)` | **`0`** | Biarkan otomatis (`Snap` ke `{1, 2, 2.5, 5, 10} × 10^k` selaras tick). |
| `[Crypto] Target rows per bar` | **`28`** | Membagi median range 24 bar terakhir ke ~28 baris efektif per bar `5m`. |
| `[Crypto] Minimum step (bps)` | **`1.000`** | Lantai minimal 1 basis point (`0.01%` harga; ~$9–$10 pada BTC $90k–$100k) agar grid tidak terlalu rapat saat pasar sepi. |
| `[Crypto] Range lookback bars` | **`24`** | 24 bar `5m` = 2 jam terakhir sebagai baseline volatilitas rollover. |
| `[Crypto] Minimum warm-up bars` | **`12`** | 12 bar `5m` = 1 jam sebelum step dikunci (`locked`). |
| `[Crypto] Enable Integer Bucket Re-Bucketing` | **`true`** | Mengagregasi seluruh level footprint ke bucket integer presisi desimal (`EffectiveStep`). |
| `[Crypto] Show Step & Warm-Up HUD` | **`true` hanya di instance `1H`**, **`false`** di 4 instance lain | Mencegah teks HUD di pojok chart saling menumpuk. |

### 1.3 Matriks Kalibrasi USD Dust Floor per Tier Aset
Seluruh tabel indikator di bagian selanjutnya menggunakan **Tier 1 (`BTCUSDT`) sebagai Master Default Absolut**. Jika Anda trading aset selain BTC, **hanya ubah kolom USD Dust Floor berikut** — seluruh parameter rasio, Z-score, step, dan kalender tetap 100% sama.

| Parameter USD Floor | Tier 1: `BTCUSDT` (Master) | Tier 2: `ETHUSDT` | Tier 3: `SOLUSDT` / Top-10 Perp | Tier 4: Mid / Alt Perp |
|---|---:|---:|---:|---:|
| `DeltaProfile` (Macro `W/ON/RTH`) — `MinRowNotionalUsd` | **`50,000`** | `25,000` | `15,000` | `5,000` |
| `DeltaProfile` (Tactical `4H/1H`) — `MinRowNotionalUsd` | **`25,000`** | `15,000` | `10,000` | `3,500` |
| `ImbalanceLevels` — `DustFloorUsd` | **`25,000`** | `15,000` | `10,000` | `3,500` |
| `AbsorptionMarkers` — `BarDustFloorUsd` | **`150,000`** | `100,000` | `50,000` | `20,000` |
| `AbsorptionMarkers` — `ZoneDustFloorUsd` | **`15,000`** | `10,000` | `5,000` | `2,500` |
| `HeavyAbsorption` — `DustFloorUsd` | **`100,000`** | `50,000` | `25,000` | `10,000` |

---

## 2. Composite Profile — `QbitPort_HvnProfile` (5 Instance: Weekly → 1H)

> **Temuan Kritis Kode Sumber (`HvnProfile.cs:486`):** Saat `EnableIntegerBuckets = true`, variabel internal `Tick` di-assign menjadi **`EffectiveStep`**, bukan native tick exchange. Artinya, `Smoothing`, `MinTicks`, `Gap`, dan `LvnMinTicks` bekerja dalam **satuan `EffectiveStep`**. Oleh karena itu, profil yang lebih rendah (`1H`, `4H`) **wajib** memakai `MinTicks`, `Gap`, dan `LvnMinTicks` lebih kecil dibandingkan `Weekly` agar node tidak melebar secara artifisial.

### 2.1 Pemetaan Jendela Waktu 24/7 UTC (`CryptoCalendar.cs`)

| Instance HVN | Pilihan `Time frame` | Jendela Waktu UTC | Peran Struktural di CryptoPerp |
|---|---|---|---|
| **HVN-1 (Macro)** | `Weekly` | Senin 00:00 UTC – Senin 00:00 UTC (+7 hari) | Jangkar likuiditas mingguan (Macro POC, VAH/VAL, HVN/LVN utama). |
| **HVN-2 (Main Session)** | `Overnight` | 08:00 UTC – 24:00 UTC (16 jam: **London + NY**) | Sesi likuiditas tertinggi & overlap CME/US Cash; 2 siklus funding (`08:00` & `16:00 UTC`). |
| **HVN-3 (Asia Session)** | `RTH` | 00:00 UTC – 08:00 UTC (8 jam: **Asia / Tokyo**) | Rentang konsolidasi Asia & sweep target London Open (siklus funding `00:00 UTC`). |
| **HVN-4 (Swing Intraday)** | `4H` | `00:00`, `04:00`, `08:00`, `12:00`, `16:00`, `20:00 UTC` | Struktur distribusi institusional 4-jam (inti playbook Dynamic 4H LVN-FA). |
| **HVN-5 (Tactical)** | `1H` | Setiap jam penuh (`:00 UTC`) | Zona eksekusi presisi tinggi & pemicu Failed Auction 1-jam (inti playbook Dynamic 1H LVN-FA). |

### 2.2 Tabel Settingan Final Absolut — Seluruh 5 Instance `HvnProfile`

| Parameter (`InputParameter`) | `Weekly` | `Overnight` (LDN+NY) | `RTH` (Asia) | `4H` | `1H` |
|---|---|---|---|---|---|
| **Time frame** | `Weekly` | `Overnight` | `RTH` | `4H` | `1H` |
| **Profile width (bars)** | `40` | `24` | `16` | `12` | `8` |
| **Smoothing passes** | `2` | `1` | `1` | `1` | `0` |
| **HVN min % of POC** | `70.0` | `70.0` | `70.0` | `72.0` | `75.0` |
| **Cluster drop-off %** | `78.0` | `80.0` | `80.0` | `82.0` | `85.0` |
| **Min cluster ticks** *(unit: EffectiveStep)* | `4` | `3` | `3` | `2` | `2` |
| **Gap tolerance (ticks)** *(unit: EffectiveStep)* | `2` | `2` | `1` | `1` | `1` |
| **Touch grace bars** | `2` | `2` | `2` | `1` | `1` |
| **Extend POC until touched** | `true` | `true` | `true` | `true` | `true` |
| **Max bars back** | `25000` | `25000` | `25000` | `25000` | `25000` |
| **Show volume labels** | `true` | `true` | `false` | `false` | `false` |
| **Min volume filter** *(bypassed/raw base-unit)* | `false` | `false` | `false` | `false` | `false` |
| **Min volume** *(tidak aktif saat Filter=false)* | `0` | `0` | `0` | `0` | `0` |
| **HVN touch alert** | `true` | `true` | `false` | `false` | `false` |
| **Show LVN zones** | `true` | `true` | `true` | `true` | `true` |
| **LVN max % of POC** | `22.0` | `25.0` | `25.0` | `25.0` | `28.0` |
| **LVN min consecutive ticks** *(unit: EffectiveStep)* | `2` | `2` | `2` | `1` | `1` |
| **Extend LVN until touched** | `true` | `true` | `true` | `true` | `true` |
| **Show developing profile** | `true` | `true` | `false` | `true` | `false` |
| **Extend right (blocks)** | `1` | `1` | `1` | `3` | `4` |
| **Show VAH** | `true` | `true` | `true` | `true` | `true` |
| **Show VAL** | `true` | `true` | `true` | `true` | `true` |
| **Value area %** | `70.0` | `70.0` | `70.0` | `70.0` | `70.0` |
| **Extend VAH/VAL until touched** | `true` | `true` | `true` | `true` | `true` |
| **Show VAH/VAL labels** | `true` | `true` | `true` | `true` | `false` |
| **VAH/VAL line width** | `3` | `2` | `2` | `1` | `1` |
| **Live transparency** | `15` | `12` | `5` | `10` | `5` |
| **Profile bar color (ARGB)** | `15,100,180,255` | `18,100,180,255` | `15,120,160,210` | `18,90,170,240` | `14,80,150,220` |
| **POC bar color (ARGB)** | `30,255,165,0` | `25,255,165,0` | `20,255,185,60` | `20,255,165,0` | `18,255,165,0` |
| **HVN fill (ARGB)** | `32,70,130,230` | `26,100,149,237` | `22,110,160,220` | `20,100,149,237` | `16,100,149,237` |
| **POC fill (ARGB)** | `28,255,165,0` | `22,255,165,0` | `18,255,180,50` | `18,255,165,0` | `14,255,165,0` |
| **POC line (ARGB)** | `180,255,165,0` | `130,255,165,0` | `90,255,190,80` | `75,255,165,0` | `55,255,165,0` |
| **LVN fill (ARGB)** | `55,186,103,255` | `48,186,103,255` | `40,170,110,240` | `45,186,103,255` | `38,186,103,255` |
| **VAH line color (ARGB)** | `220,0,210,255` | `185,0,200,255` | `150,80,210,230` | `135,0,190,240` | `100,0,180,230` |
| **VAL line color (ARGB)** | `220,255,90,145` | `185,255,100,150` | `150,240,130,170` | `135,255,100,150` | `100,230,100,150` |
| **`[Crypto]` Enable 24/7 Calendar** | `true` | `true` | `true` | `true` | `true` |
| **`[Crypto]` Session mode** | `UtcDaily` | `UtcDaily` | `UtcDaily` | `UtcDaily` | `UtcDaily` |
| **`[Crypto]` Enable Canonical Effective Step** | `true` | `true` | `true` | `true` | `true` |
| **`[Crypto]` Manual step override** | `0` | `0` | `0` | `0` | `0` |
| **`[Crypto]` Target rows per bar** | `28` | `28` | `28` | `28` | `28` |
| **`[Crypto]` Minimum step (bps)** | `1.000` | `1.000` | `1.000` | `1.000` | `1.000` |
| **`[Crypto]` Range lookback bars** | `24` | `24` | `24` | `24` | `24` |
| **`[Crypto]` Minimum warm-up bars** | `12` | `12` | `12` | `12` | `12` |
| **`[Crypto]` Enable Integer Bucket Re-Bucketing** | `true` | `true` | `true` | `true` | `true` |
| **`[Crypto]` Show Step & Warm-Up HUD** | `false` | `false` | `false` | `false` | **`true`** |

### 2.3 Rasional Spesifik Per Composite Profile
- **Weekly:** Rentang 7 hari mencakup ratusan `EffectiveStep`. `Smoothing = 2` merapikan distribusi multi-hari menjadi puncak institusional yang jelas tanpa menggeser VAH/VAL (karena VAH/VAL dihitung **pre-smooth** dari histogram mentah). `LVN max % = 22%` dan `LvnMinTicks = 2` memastikan hanya jurang likuiditas sejati yang dipublikasikan ke bus. `ExtendBlocks = 1` memproyeksikan level tepat untuk 1 minggu penuh berikutnya.
- **Overnight (08:00–24:00 UTC — LDN+NY) & RTH (00:00–08:00 UTC — Asia):** `ExtendBlocks = 1` pada slot sesi Crypto (`HvnProfile.cs:320`) memproyeksikan level hingga akhir sesi yang sama pada hari berikutnya (24 jam ke depan), menjaga bus selalu segar tanpa level sesi 3 hari lalu yang kadaluwarsa. `ShowDeveloping = true` diaktifkan pada `Overnight` (dan `Weekly`/`4H`) untuk memantau migrasi POC/VA real-time saat sesi utama berlangsung.
- **4H:** `ExtendBlocks = 3` (12 jam ke depan) mencakup 3 blok 4H berikutnya (tepat satu setengah hari sesi utama). `MinTicks = 2`, `Gap = 1`, dan `LvnMinTicks = 1` menjaga zona LVN 4H tetap tajam dan tidak terlewat saat range 4H sedang terkompresi.
- **1H:** `Smoothing = 0` menjaga integritas distribusi mentah 1 jam (tidak memburamkan jurang LVN tipis 1–2 step). `Threshold = 75%` dan `DropOff = 85%` mencegah zona HVN 1H melebar terlalu besar, sementara `LvnPercent = 28%` + `LvnMinTicks = 1` menangkap LVN 1H secara presisi untuk konfluensi A+ dengan `DeltaProfile`. `ExtendBlocks = 4` menyelaraskan umur level 1H tepat dengan 1 siklus `4H`.

---

## 3. Composite Profile — `DeltaProfile` (2 Instance: Macro/Session & Tactical)

> **Rasional 2 Instance:** Di `ProfileTimeline.cs`, setiap `BlockType` yang aktif sudah memiliki `NotionalWindow(512)` terpisah sehingga Z-score selalu terkalibrasi per timeframe. Namun `ExtendBlocks` dan `MinRowNotionalUsd` berlaku global per instance indikator. Memisahkan menjadi **Instance A (Macro/Session: `Weekly + Overnight + RTH`)** dan **Instance B (Tactical: `4H + 1H`)** menghasilkan umur proyeksi dan lantai USD yang presisi di setiap horizon.

### 3.1 Tabel Settingan Final Absolut — `DeltaProfile`

| Parameter (`InputParameter`) | Instance A: Macro & Session (`W / ON / RTH`) | Instance B: Tactical (`4H / 1H`) | Keterangan & Status di Mode Crypto |
|---|---|---|---|
| **EnableMonthly** | `false` | `false` | Di luar cakupan Weekly–1H. |
| **EnableWeekly** | **`true`** | `false` | Aktif di Instance A (Senin 00:00 UTC). |
| **EnableOvernight** *(08:00–24:00 UTC)* | **`true`** | `false` | Aktif di Instance A (London + NY). |
| **EnableRth** *(00:00–08:00 UTC)* | **`true`** | `false` | Aktif di Instance A (Asia). |
| **Enable4H** | `false` | **`true`** | Aktif di Instance B (`00/04/08/12/16/20 UTC`). |
| **Enable1H** | `false` | **`true`** | Aktif di Instance B (per jam UTC). |
| **BlocksPerComposite** | `1` | **`1`** | Wajib `1` agar arah `move = Close - Open` tidak saling meniadakan antar blok 1H/4H yang berlawanan arah (otomatis `1` untuk W/ON/RTH). |
| **Mode** | `B: RatioWithFloor (1)` | `B: RatioWithFloor (1)` | Mempertahankan evaluasi `MinAbsRatio`. |
| **MinAbsRatio** | `0.30` | `0.30` | Selaras dengan `OpposingDeltaPctThreshold = 0.30`. |
| **UseZFilter** *(Binomial Legacy)* | **`false`** | **`false`** | **Wajib `false`.** Z binomial rusak oleh unit fraksional base-asset Crypto; digantikan MAD Robust Z di Dual-Gate. |
| **MinAbsZ** *(tidak aktif)* | `2.0` | `2.0` | Diabaikan saat `UseZFilter = false`. |
| **UseTopK** | **`true`** | **`true`** | Mencegah chart dan bus dibanjiri puluhan zona delta minor. |
| **TopK** | `3` | `3` | Hanya 3 zona trapped delta terkuat (ranking `|Ratio|` lalu `Volume`) per blok. |
| **MergeAdjacentRows** | **`true`** | **`true`** | Menggabungkan baris `EffectiveStep` bersebelahan menjadi satu zona solid. |
| **ComputeHvnLvn** | **`true`** | **`true`** | **Wajib `true`** untuk memberi tag `Overlap.LVN` → memicu **A+ Priority 3** di bus. |
| **HvnPct** | `70.0` | `70.0` | Selaras dengan `HvnProfile`. |
| **LvnPct** | `25.0` | `25.0` | Selaras dengan `HvnProfile`. |
| **OnlyOverlap** | **`false`** | **`false`** | **Wajib `false`** agar zona Delta di VAH/VAL/HVN-Edge tetap masuk bus (Priority 2 & 1), tidak hanya LVN internal blok. |
| **ToleranceTicks** | `2` | `2` | Toleransi re-entry sentuhan untuk `TouchTracker`. |
| **ExtendBlocks** | **`1`** | **`3`** | Instance A: 1 minggu untuk Weekly; sesi `RTH`/`ON` otomatis meluas ke sesi lawan hari itu (`BlockCalendar.cs:105`). Instance B: 3 blok ke depan (`12 jam` untuk 4H, `3 jam` untuk 1H). |
| **ShowForming** | `false` | `false` | Menghindari noise visual blok yang belum tutup. |
| **ShowDevelopingZone** | `false` | `true` | Hanya di Tactical (`4H/1H`) untuk memantau pembentukan trapped delta real-time sebelum close. |
| **ShowHistogram** | `false` | `false` | Histogram sudah ditampilkan oleh `HvnProfile`; hindari tumpang tindih. |
| **HistogramWidth** | `80` | `80` | Default (tidak digambar saat `ShowHistogram = false`). |
| **BuyColor** | `SeaGreen` | `MediumSeaGreen` | Bedakan nuansa warna Macro vs Tactical. |
| **SellColor** | `IndianRed` | `Crimson` | Bedakan nuansa warna Macro vs Tactical. |
| **ScaleOpacity** | `true` | `true` | Opasitas proporsional terhadap kekuatan rasio delta. |
| **OpacityMin / OpacityMax** | `22` / `65` | `18` / `55` | Macro sedikit lebih tegas daripada Tactical. |
| **LabelRatio / LabelOverlap / LabelBlock** | `true` / `true` / `true` | `true` / `true` / `true` | Menampilkan info inti: blok (`4H`/`1H`/`W`), `% ratio`, dan tag `LVN`/`HVN`. |
| **LabelDelta / LabelVolume / LabelZ** | `false` / `false` / `false` | `false` / `false` / `false` | Menjaga label tetap ringkas dan tidak menumpuk. |
| **TextOnRight / FontSize / FontColor** | `true` / `9` / `White` | `true` / `8` / `White` | Mudah dibaca di tepi kanan zona. |
| **ShowDiagnostics** | `false` | `false` | Aktifkan hanya saat audit/debugging. |
| **AlertOnTouch** | `true` | `false` | Alert sentuhan hanya untuk zona Macro/Session agar tidak spam. |
| **LogLevels / LogTouches** | `false` / `false` | `false` / `false` | Aktifkan hanya saat pengumpulan dataset riset CSV. |
| **Legacy Bypassed** *(Anchor, CustomAnchor, CashOpen/Close, OvernightStart, CashCalendarOverrides, RowSizeTicks, FloorType, FloorValue, MinBlockVolume, RawDeltaPct, RandomSeed)* | *Default* | *Default* | **Otomatis di-bypass** saat `EnableCryptoSessions`, `SyncCanonicalStep`, dan `EnableDualGate` aktif. |
| **`[Crypto]` Enable 24/7 Crypto Sessions** | **`true`** | **`true`** | Mengaktifkan kalender UTC 24/7 tanpa celah akhir pekan. |
| **`[Crypto]` Sync to Canonical Effective Step** | **`true`** | **`true`** | Mengunci grid baris ke `EffectiveStep` milik `HvnProfile`. |
| **`[Crypto]` Enable Adaptive Dual-Gate (USD + MAD Z)** | **`true`** | **`true`** | Mengaktifkan filter USD notional + MAD Robust Z-Score. |
| **`[Crypto]` Minimum row Z** | **`1.75`** | **`1.50`** | Macro lebih selektif (`1.75σ`); Tactical responsif (`1.50σ`). |
| **`[Crypto]` Dust floor (USD)** *(BTC Master)* | **`50,000`** | **`25,000`** | Lihat Tabel 1.3 untuk penyesuaian ETH/SOL/Alt. |
| **`[Crypto]` Median multiplier** | **`1.75`** | **`1.50`** | Baris wajib minimal `1.75×` (Macro) atau `1.50×` (Tactical) di atas median notional historis blok tersebut. |
| **`[Crypto]` Enable Opposing Delta % Filter** | **`true`** | **`true`** | **Inti Playbook:** hanya memilih delta yang berlawanan dengan arah candle/blok (`move × Delta < 0`, trapped traders). |
| **`[Crypto]` Opposing delta fraction** | **`0.30`** | **`0.30`** | Minimal `30%` net opposing delta terhadap total volume baris. |

---

## 4. Publisher 3 — `QbitPort_ImbalanceLevels` (1 Instance)

Bertugas mempublikasikan zona **Stacked Diagonal Imbalance** yang telah tervalidasi (bukan zona mati/zombie) ke `OrderFlowLevelBus` untuk memicu tag **`[A+ <Node> + IMB-Aligned]`**.

| Parameter (`InputParameter`) | Nilai Final Absolut | Rasional & Perilaku Kode Sumber |
|---|---|---|
| **Min imbalance ratio (%)** | **`450`** | 4,5× dominasi diagonal. Kalibrasi optimal CryptoPerp (lebih ketat dari CME 300% untuk menyaring market-order retail, tanpa kelaparan sinyal seperti 500%+). |
| **Min stack range** | **`3`** | Minimal 3 bucket `EffectiveStep` berurutan. |
| **Min volume** *(legacy)* | `0` | Otomatis di-bypass oleh `EnableDualGate = true`. |
| **Ignore zero values** *(legacy)* | `false` | Digantikan oleh `EnableZeroGuard = true`. |
| **Touch alert** | `false` | Biarkan consumer (`AbsorptionMarkers`/`HeavyAbsorption`) yang membunyikan alert eksekusi. |
| **Min row Z-score (0 = legacy)** | **`1.50`** | Setiap baris dalam stack wajib memiliki MAD Z notional `≥ 1.50`. |
| **Max gap ticks** *(legacy)* | `0` | Otomatis di-bypass oleh `SyncCanonicalStep = true`. |
| **Scale opacity by strength** | **`true`** | Membedakan kekuatan stack (bobot 40% Ratio, 35% RelVol, 25% MinZ). |
| **Extreme Z-score threshold (0 = off)** | **`3.50`** | Memberi bingkai emas & label `[EXT]` pada stack institusional ekstrem (`MinZ > 3.5`). |
| **Show intrabar preview** | **`false`** | **Wajib `false`.** Strict bar-close commitment, nol repainting. |
| **Require armed (anti-zombie)** | **`true`** | **Wajib `true` di CryptoPerp.** Harga wajib keluar dulu dari zona (`bar.Low > High` untuk Buy, `bar.High < Low` untuk Sell) sebelum dipublikasikan ke bus; jika langsung tembus balik, zona gugur sebagai `Invalidated` dan tidak mencemari bus. |
| **Bus touch grace bars** | **`3`** | Menahan zona yang baru disentuh selama 3 bar `5m` (15 menit) di bus agar marker absorpsi yang muncul saat retest tetap menangkap `[IMB-Aligned]`. |
| **Max zone age bars (0 = unlimited)** | **`144`** | 144 bar `5m` = **12 jam** (3 blok `4H`). Mencegah imbalance basi berumur berhari-hari menumpuk di bus. |
| **Log stacks to CSV (shadow)** | `false` | Aktifkan (`true`) hanya saat riset MFE/MAE; `CsvOutcomeBars = 12` (1 jam). |
| **CSV folder / CSV outcome bars** | `""` / `12` | Default folder Crypto terisolasi. |
| **`[Crypto]` Sync to Canonical Effective Step** | **`true`** | Mengelompokkan baris ke `EffectiveStep` milik `HvnProfile`. |
| **`[Crypto]` Max gap steps** | **`0`** | Diagonal ketat antar-bucket bersebelahan (`distance == 1`). |
| **`[Crypto]` Enable Linear MAD Robust Z-Score** | **`true`** | Menggantikan Z binomial dengan MAD Robust Z berbasis USD notional (`NotionalWindow(512)`). |
| **`[Crypto]` Enable Adaptive Dual-Gate (USD + Median)** | **`true`** | Mengaktifkan filter ganda USD floor + median multiplier. |
| **`[Crypto]` Dust floor (USD)** *(BTC Master)* | **`25,000`** | Lihat Tabel 1.3 untuk ETH/SOL/Alt. |
| **`[Crypto]` Median multiplier** | **`1.50`** | Setiap baris dalam stack minimal `1.5×` median notional historis. |
| **`[Crypto]` Enable Zero-Denominator Guard** | **`true`** | **Wajib `true`.** Menolak rasio tak hingga palsu saat sisi lawan `0` di book Crypto yang tipis. |

---

## 5. Consumer 1 — `AbsorptionMarkers` (1 Instance)

Bertugas mendeteksi **Bid/Ask Absorption** (baik mode *Grinding* maupun *Wick-Snapback*) pada penutupan candle `5m` dan memfilternya secara ketat terhadap **Armed Key Levels** di `OrderFlowLevelBus`.

> **Temuan Kritis Kode Sumber (`AbsorptionMarkersIndicator.cs:442` & `FootprintBuilder.cs:27`):** Parameter `BandTicks` (batas `1–10`) masih diukur dalam **native `Symbol.TickSize`**, bukan `EffectiveStep`. Pada `BTCUSDT` (`$0.10`), nilai default `2` hanya membaca rentang `$0.20` (terlalu sempit sehingga sering gagal menangkap absorpsi di ujung wick). Menyetel **`BandTicks = 10`** adalah **wajib** untuk CryptoPerp agar ujung ekstrem wick terukur akurat (sementara `ZoneDustFloorUsd` tetap menyaring debu).

| Parameter (`InputParameter`) | Nilai Final Absolut | Rasional & Perilaku Kode Sumber |
|---|---|---|
| **Bid color / Ask color** | `41,206,137` / `240,91,98` | Hijau Bid (Bullish) / Merah Ask (Bearish). |
| **Marker length (px) / Bubble diameter (px)** | `11` / `15` | Proporsional untuk chart `5m`. |
| **Scale bubbles to session threshold** | `true` | Visualisasi ukuran gelembung adaptif. |
| **Use relative sizing** | `true` | Mengabaikan `MediumDelta`/`ThickDelta` absolut (unit kontrak CME). |
| **Medium / Thick threshold multiplier** | `1.5` / `2.2` | Skalasi ketebalan marker relatif terhadap distribusi sesi. |
| **Medium / Thick marker `|delta|`** *(tidak aktif)* | `250` / `500` | Diabaikan saat `UseRelativeSizing = true`. |
| **Show details on hover** | `true` | Menampilkan detail confluence, delta, dan outcome saat hover. |
| **Show baseline diagnostics** | `false` | Aktifkan hanya saat verifikasi warm-up awal. |
| **Baseline sessions** | `14` | 14 hari UTC terakhir (2 minggu penuh siklus Crypto 24/7). |
| **Minimum samples per side** *(legacy)* | `60` | Di-bypass untuk gate sinyal saat `EnableDualGate = true` (`AbsorptionEngine.cs:180`). |
| **Local delta percentile** | `90` | Digunakan untuk penentuan skala visual relatif (tetap dipertahankan di `90`). |
| **Maximum range (% of session median)** | **`75`** | Mode *Grinding*: candle terkompresi `≤ 75%` dari median range harian. |
| **Minimum local dominance (%)** | **`25`** | **Aktif di Crypto.** Minimal `25%` dominasi delta bersih pada pita ekstrem. |
| **Extreme band width (ticks)** | **`10`** | **Wajib `10` di CryptoPerp** (native exchange ticks; maksimum yang diizinkan kode). |
| **Allow wick-snapback absorption** | **`true`** | **Wajib `true`** untuk menangkap sweep + snapback cepat di CryptoPerp (inti playbook Failed Auction). |
| **Max snapback body (% of median range)** | **`45`** | Body candle snapback wajib terkompresi `≤ 45%` median range. |
| **Min snapback close (%)** | **`65`** | Candle wajib menutup di `65%` sisi berlawanan dari sweep (tolakan tegas). |
| **Restrict to 30s/1m timeframes** | **`false`** | **Wajib `false`** agar berjalan di chart eksekusi utama `5m`. |
| **Enable live alerts** | **`true`** | Mengirim alert real-time saat penutupan bar terkonfirmasi di zona bus. |
| **Enable level confluence** | **`true`** | Mengaktifkan pembacaan `OrderFlowLevelBus`. |
| **Confluence tolerance (ticks)** *(legacy)* | `2` | Otomatis di-bypass oleh `EnableStepProximity = true`. |
| **Out-of-zone display mode** | **`Hide Out-of-Zone`** | Hanya menampilkan sinyal yang terkonfirmasi di Key Level (nol clutter). |
| **Out-of-zone alpha** | `70` | Cadangan jika sewaktu-waktu diganti ke `Dim Out-of-Zone`. |
| **Highlight first-touch A+** | **`true`** | Memberi halo emas pada sinyal A+ (`LVN/VAH/VAL + Fresh Delta T0/T1` atau `Structure + IMB-Aligned`). |
| **Track outcome bars (0 = off)** | **`3`** | Evaluasi `Confirmed` vs `Failed (Run-Through)` dalam 3 bar `5m` (15 menit). |
| **Show failed absorption** | **`true`** | Menampilkan tanda silang pada absorpsi gagal (sangat berguna sebagai sinyal inversi/breakout). |
| **Alert on outcome** | `false` | Hindari double-alert; evaluasi outcome cukup dilihat secara visual atau di `HeavyAbsorption`. |
| **`[Crypto]` Enable 24/7 Crypto Sessions** | **`true`** | **Wajib `true`.** Tanpa ini, seluruh bar Sabtu & Minggu akan dibuang. |
| **`[Crypto]` Enable Step-Normalized Bus Proximity** | **`true`** | Toleransi jarak terhadap Key Level dinormalisasi ke `EffectiveStep`. |
| **`[Crypto]` Touch tolerance (steps)** | **`1.50`** | Toleransi `1.5 × EffectiveStep` (~15–30 USD di BTC) untuk menangkap front-run/overshoot tipis di Key Level. |
| **`[Crypto]` Require Armed Key Level (Bus Gate)** | **`true`** | **Hard Gate:** meniadakan sinyal di ruang kosong tanpa sentuhan Key Level. |
| **`[Crypto]` Bus touch grace bars** | **`2`** | Jendela 2 bar `5m` (10 menit) setelah Key Level tersentuh agar absorpsi follow-through tetap masuk zona. |
| **`[Crypto]` Enable Linear MAD Robust Z-Score** | **`true`** | Menilai Z-score notional bar (`100` bar) dan baris anchor (`512` baris). |
| **`[Crypto]` Minimum bar Z** | **`1.50`** | Batas minimal signifikansi statistik (1,5σ MAD). |
| **`[Crypto]` Enable Adaptive Dual-Gate (USD Notional)** | **`true`** | Mengaktifkan lantai notional bar + lantai notional anchor row. |
| **`[Crypto]` Bar dust floor (USD)** *(BTC Master)* | **`150,000`** | Minimal $150k volume notional satu candle `5m` BTC (lihat Tabel 1.3 untuk aset lain). |
| **`[Crypto]` Zone dust floor (USD)** *(BTC Master)* | **`15,000`** | Minimal $15k pada baris anchor di ujung wick (lihat Tabel 1.3 untuk aset lain). |
| **`[Crypto]` Median multiplier** | **`1.50`** | Minimal `1.5×` di atas median notional historis. |
| **`[Crypto]` Enable Min Wick Ratio Filter** | **`true`** | Memastikan keberadaan penolakan wick yang nyata. |
| **`[Crypto]` Minimum wick ratio** | **`0.30`** | Panjang wick searah absorpsi minimal `30%` dari total range candle. |

---

## 6. Consumer 2 — `QbitPort_HeavyAbsorption` (1 Instance)

Bertugas sebagai **Sniper Institutional Whale Filter** — hanya menembakkan lingkaran besar saat terjadi penyerapan volume raksasa di wick **tepat di atas konfluensi A+**.

> **Catatan Arsitektur (`HeavyAbsorption.cs:808`):** `HeavyAbsorption` membaca baris footprint pada **native exchange tick**, lalu menyaring setiap baris wick dengan `HeavyZThreshold = 2.75`, `DustFloorUsd`, dan `MedianMultiplier = 2.5`. Saat `EnableRobustZ = true`, `MinWickZScore` binomial otomatis dinolkan (`HeavyAbsorptionEngine.cs:308`), namun `MinWickDominancePercent` **tetap aktif**.

| Parameter (`InputParameter`) | Nilai Final Absolut | Rasional & Perilaku Kode Sumber |
|---|---|---|
| **Lookback period** *(legacy)* | `100` | Di-bypass saat `EnableRobustZ = true` (menggunakan `NotionalWindow(512)`). |
| **Threshold multiplier / Mode / Percentile** *(legacy)* | `2.0` / `Robust MAD` / `95.0` | Di-bypass oleh `EnableRobustZ = true`. |
| **Bull circle color / Bear circle color / Text color** | `200,0,180,80` / `200,200,40,40` / `White` | Kontras tinggi dengan halo A+ emas. |
| **Enable volume filter / Minimum volume** *(legacy)* | `false` / `0` | Di-bypass oleh `EnableDualGate = true`. |
| **Alert at bar close** | **`true`** | **Wajib `true`.** Sinyal A+ Whale sangat langka dan bernilai eksekusi tinggi. |
| **Use session split** *(legacy)* | `false` | Di-bypass oleh `EnableCryptoBaseline = true`. |
| **Enable wick imbalance filter** | **`true`** | **Tetap aktif di Crypto.** Memastikan pihak agresor yang terserap benar-benar dominan di wick. |
| **Min wick dominance (%)** | **`25`** | Minimal `25%` dominasi bersih di total baris wick yang lolos filter. |
| **Min wick binomial Z-score** *(legacy)* | `2.0` | Otomatis di-override ke `0` saat `EnableRobustZ = true`. |
| **Enable level confluence** | **`true`** | Mengaktifkan evaluasi bus. |
| **Confluence tolerance (ticks)** *(legacy)* | `2` | Di-bypass oleh `EnableStepProximity = true`. |
| **Out-of-zone display mode** | **`Hide Out-of-Zone`** | Bersinergi dengan `RequireArmedAPlus = true`. |
| **Out-of-zone alpha** | `70` | Cadangan visual. |
| **Highlight first-touch A+** | **`true`** | Menampilkan cincin & halo emas A+. |
| **Track outcome bars (0 = off)** | **`3`** | Evaluasi konfirmasi 3 bar `5m` (15 menit) pasca-sinyal. |
| **Show failed absorption** | **`true`** | Menandai kegagalan whale wall (tanda silang = potensi akselerasi/squeeze). |
| **Alert on outcome** | **`true`** | Mengirim notifikasi segera saat whale absorption berubah status menjadi `CONFIRMED` atau `FAILED`. |
| **`[Crypto]` Enable 24/7 Session Baseline** | **`true`** | Baseline distribusi notional kontinu 24/7 tanpa pemotongan sesi CME. |
| **`[Crypto]` Enable Step-Normalized Bus Proximity** | **`true`** | Jarak sentuhan Key Level diukur dalam `EffectiveStep`. |
| **`[Crypto]` Touch tolerance (steps)** | **`1.50`** | Selaras dengan `AbsorptionMarkers`. |
| **`[Crypto]` Require Armed A+ Confluence** | **`true`** | **Hard A+ Gate:** HANYA muncul jika mengenai konfluensi **A+** (bukan sekadar In-Zone biasa). |
| **`[Crypto]` Bus touch grace bars** | **`2`** | Jendela 2 bar `5m` (10 menit) pasca-sentuhan level A+. |
| **`[Crypto]` Enable Linear MAD Robust Z-Score** | **`true`** | Mengaktifkan penilaian Z-score MAD pada USD notional baris wick. |
| **`[Crypto]` Heavy Z threshold** | **`2.75`** | Ambang ketat `2.75σ` MAD untuk mengisolasi anomali whale sejati. |
| **`[Crypto]` Enable Adaptive Dual-Gate (Whale USD Floor)** | **`true`** | Mengaktifkan lantai notional whale per baris wick. |
| **`[Crypto]` Dust floor (USD)** *(BTC Master)* | **`100,000`** | Minimal $100k notional pada satu baris harga wick BTC (lihat Tabel 1.3 untuk ETH/SOL/Alt). |
| **`[Crypto]` Median multiplier** | **`2.50`** | Baris wick wajib minimal `2.5×` di atas median notional historis. |

---

## 7. Matriks Konfluensi Bus & Checklist Verifikasi Quantower

### 7.1 Hierarki Klasifikasi Sinyal di `OrderFlowLevelBus.cs`
Dengan konfigurasi final di atas, seluruh 8 publisher (`5× HVN`, `2× Delta`, `1× Imbalance`) menyuplai 7 tipe level ke bus yang memicu sistem peringkat deterministik pada kedua consumer:

| Peringkat Bus | Tag pada Chart & Alert | Syarat Matematis di `OrderFlowLevelBus.Evaluate` | Consumer yang Aktif |
|---|---|---|---|
| **A+ Priority 3 (Tertinggi)** | `[A+ LVN + Delta T0/T1 (+ IMB-Aligned)]` | Fresh Delta Zone (`TouchCount ≤ 1`) yang overlap dengan LVN (`Weekly`/`ON`/`RTH`/`4H`/`1H`), opsional diperkuat Imbalance searah. | `AbsorptionMarkers` + `HeavyAbsorption` |
| **A+ Priority 2** | `[A+ VAH/VAL + Delta T0/T1 (+ IMB-Aligned)]` | Fresh Delta Zone (`TouchCount ≤ 1`) yang overlap dengan VAH atau VAL (raw 70% Value Area). | `AbsorptionMarkers` + `HeavyAbsorption` |
| **A+ Priority 1** | `[A+ HVN Edge + Delta T0/T1 (+ IMB-Aligned)]` | Fresh Delta Zone (`TouchCount ≤ 1`) yang menyentuh tepi atas/bawah HVN atau POC. | `AbsorptionMarkers` + `HeavyAbsorption` |
| **A+ Structural-IMB** | `[A+ <Node> + IMB-Aligned]` | Imbalance searah yang sudah `Armed` bertumpuk dengan `LVN`/`VAH`/`VAL`/`Delta`/`POC`/`HVN`. | `AbsorptionMarkers` + `HeavyAbsorption` |
| **In-Zone (Standar)** | `[<Level 1> + <Level 2>]` / `[IMB-Aligned]` | Menyentuh minimal 1 Key Level aktif dalam jarak `1.5 × EffectiveStep` (grace 2 bar). | `AbsorptionMarkers` saja |
| **Out-of-Zone** | *(Disembunyikan)* | Tidak ada sentuhan Key Level dalam 2 bar terakhir. | Disaring total oleh kedua consumer |

### 7.2 Checklist Verifikasi Wajib Setelah Pemasangan di Quantower
1. **Verifikasi 6 DLL:** Pastikan `OrderFlowSuite.Crypto.Core.dll` berada di folder yang sama dengan 5 DLL indikator (`*_Crypto.dll`).
2. **Verifikasi Step HUD:** Pastikan di pojok chart `5m` hanya tampil **1 baris HUD** (dari instance `HVN 1H`) bertuliskan `Step <nilai> · locked` (bukan `warm-up` setelah 12 bar tertutup).
3. **Verifikasi Urutan Bus:** Pastikan 8 publisher selesai memuat histori volume terlebih dahulu sebelum `AbsorptionMarkers` dan `HeavyAbsorption` ditambahkan; jika tidak ada marker yang muncul, reload kedua consumer sekali agar indeks historis sinkron dengan bus.
4. **Verifikasi Transisi Akhir Pekan:** Periksa grafik hari Sabtu dan Minggu UTC — seluruh profil `1H`, `4H`, `RTH`, `ON`, `Weekly`, `DeltaProfile`, dan marker absorpsi harus berjalan mulus tanpa jeda atau celah kosong.
5. **Verifikasi Unit Volume Konektor:** Pastikan konektor exchange (Binance/Bybit/Hyperliquid) melaporkan volume dalam **base-asset** (mis. BTC/ETH/SOL), bukan jumlah kontrak/lot, agar kalkulasi USD `Price × Volume` pada Dual-Gate akurat 100%.
