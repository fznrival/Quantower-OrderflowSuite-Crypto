# Konfigurasi Final & Absolut — OrderFlowSuite CryptoPerp v2 (4-Chart Top-Down Bus)

Dokumen ini merupakan spesifikasi konfigurasi **final dan absolut** untuk `OrderFlowSuite.Crypto` edisi revisi **Cross-Chart Top-Down Bus** (`OrderFlowSuite.Crypto.Source.CrossChartBus.zip`), mencakup seluruh lima indikator beserta seluruh **Composite Profile dari Weekly hingga 1H** untuk setup 4-chart **`1H` → `15M` → `5M` → `30s`** di Quantower.

---

## 1. Arsitektur 4-Chart Top-Down & Aturan Bus v2

### 1.1 Split Scope Bus (`BusHistory.cs` v2)
- **`LevelScope` (`ConnectionId + SymbolId` — Lintas Semua Timeframe Chart):** Seluruh key level (`HVN`, `LVN`, `POC`, `VAH`, `VAL`, `DeltaZone`, `Imbalance`) dari chart **`1H`**, **`15M`**, **`5M`**, dan **`30s`** menyatu dalam **1 bus bersama** per exchange & simbol (identik fleksibilitasnya dengan versi CME, namun tetap aman: Binance tidak bocor ke Bybit/Hyperliquid).
- **`StepScope` (`ConnectionId + SymbolId + Chart Period` — Dinamis per Chart):** `CanonicalEffectiveStep` dihitung dan dikunci secara independen mengikuti volatilitas timeframe masing-masing chart. Jika chart `30s` tidak memuat `HvnProfile`, `StepReader` di `AbsorptionMarkers` & `HeavyAbsorption` otomatis mengaktifkan quantizer lokal `30s` sehingga `TouchToleranceSteps` tetap presisi pada skala `30s`.

### 1.2 Peta Penempatan Indikator pada 4 Chart Anda

| Chart | Peran Top-Down | Indikator yang Dimuat (Publishers / Consumers) | Tujuan & Keuntungan |
|---|---|---|---|
| **Chart 1: `1H`** | **Macro Structure** | `HvnProfile (Weekly)` + `DeltaProfile (Weekly)` | Menghitung profil **Weekly** dengan beban ringan (`MaxBars = 25000` di `1H` = **~2,8 tahun** histori) dan memublikasikan Macro POC/VAH/VAL/HVN/LVN/Delta ke seluruh chart di bawahnya. |
| **Chart 2: `15M`** | **Session & 4H Map** | `HvnProfile (Overnight)` + `HvnProfile (RTH)` + `HvnProfile (4H)` + `DeltaProfile (ON + RTH + 4H)` | Memenuhi syarat alignment `30m` untuk slot `Overnight` (08:00–24:00 UTC LDN+NY) & `RTH` (00:00–08:00 UTC Asia), sambil memublikasikan struktur sesi & 4H ke `5M` dan `30s`. |
| **Chart 3: `5M`** | **Tactical & Swing Execution** | `HvnProfile (1H)` + `DeltaProfile (1H)` + `ImbalanceLevels` + `AbsorptionMarkers` + `HeavyAbsorption` | Menjadi pusat eksekusi swing/intraday `5M` sekaligus menyuplai level `1H` & Stacked Imbalance ke bus bersama. |
| **Chart 4: `30s`** | **Sniper Micro-Entry** | `ImbalanceLevels` *(opsional)* + `AbsorptionMarkers` + `HeavyAbsorption` | **Ultra-ringan** (tanpa duplikasi `HvnProfile`/`DeltaProfile`!). Consumer di `30s` langsung membaca seluruh A+ Confluence dari `Weekly` (`1H`), `ON/RTH/4H` (`15M`), dan `1H/IMB` (`5M`) lewat `LevelScope`, dengan toleransi jarak dinamis mengikuti `StepScope` `30s`. |

> **Urutan Loading Mutlak:** Buka dan biarkan **Chart `1H` → `15M` → `5M` (Publishers)** selesai mengindeks volume terlebih dahulu sebelum mengaktifkan/me-reload `AbsorptionMarkers` dan `HeavyAbsorption` di **`5M`** dan **`30s`**. Setiap kali mengubah setting publisher di HTF, cukup klik **Reload** pada consumer di `5M`/`30s`.

### 1.3 Global Canonical Effective Step (Identik di Semua Instance HVN pada Chart yang Sama)

| Parameter `[Crypto]` di `HvnProfile` | Nilai Absolut | Fungsi dalam `CanonicalEffectiveStep.cs` |
|---|---|---|
| `[Crypto] Enable 24/7 Calendar (No Weekend Skip)` | **`true`** | Membuka kalender 24/7 tanpa celah akhir pekan. |
| `[Crypto] Session mode` | **`UtcDaily`** | Menyinkronkan rollover step, `DeltaProfile`, `AbsorptionMarkers`, dan siklus funding 8-jam (`00:00`, `08:00`, `16:00 UTC`). |
| `[Crypto] Enable Canonical Effective Step` | **`true`** | Mengganti native tick mikro exchange dengan grid adaptif harian. |
| `[Crypto] Manual step override (0 = auto)` | **`0`** | Otomatis `Snap` ke `{1, 2, 2.5, 5, 10} × 10^k` selaras tick. |
| `[Crypto] Target rows per bar` | **`28`** | Menjaga ~28 baris efektif per bar sesuai timeframe chart masing-masing. |
| `[Crypto] Minimum step (bps)` | **`1.000`** | Lantai minimal 1 bp (`0.01%` harga). |
| `[Crypto] Range lookback bars` | **`24`** | Lookback median range 24 bar terakhir di chart tempat HVN dipasang. |
| `[Crypto] Minimum warm-up bars` | **`12`** | 12 bar tertutup sebelum step berstatus `locked`. |
| `[Crypto] Enable Integer Bucket Re-Bucketing` | **`true`** | Agregasi presisi desimal ke bucket `EffectiveStep`. |
| `[Crypto] Show Step & Warm-Up HUD` | **`true` (1 instance per chart)** | Aktifkan hanya di `HVN Weekly` (`1H`), `HVN 4H` (`15M`), dan `HVN 1H` (`5M`) agar tidak menumpuk. |

### 1.4 Matriks Kalibrasi USD Dust Floor per Tier Aset & Timeframe
Seluruh tabel indikator di bawah menggunakan **`BTCUSDT` sebagai Master Default Absolut**. Untuk aset lain, **hanya sesuaikan baris USD Dust Floor berikut**:

| Parameter USD Floor | Tier 1: `BTCUSDT` | Tier 2: `ETHUSDT` | Tier 3: `SOLUSDT` / Top-10 | Tier 4: Mid / Alt Perp |
|---|---:|---:|---:|---:|
| `DeltaProfile` Macro (`Weekly` di `1H`) — `MinRowNotionalUsd` | **`100,000`** | `50,000` | `25,000` | `10,000` |
| `DeltaProfile` Session/4H (`ON/RTH/4H` di `15M`) — `MinRowNotionalUsd` | **`50,000`** | `25,000` | `15,000` | `5,000` |
| `DeltaProfile` Tactical (`1H` di `5M`) — `MinRowNotionalUsd` | **`25,000`** | `15,000` | `10,000` | `3,500` |
| `ImbalanceLevels` (`5M`) — `DustFloorUsd` | **`25,000`** | `15,000` | `10,000` | `3,500` |
| `ImbalanceLevels` (`30s`, opsional) — `DustFloorUsd` | **`10,000`** | `6,000` | `4,000` | `1,500` |
| `AbsorptionMarkers` (`5M`) — `BarDustFloorUsd` / `ZoneDustFloorUsd` | **`150,000` / `15,000`** | `100,000` / `10,000` | `50,000` / `5,000` | `20,000` / `2,500` |
| `AbsorptionMarkers` (`30s`) — `BarDustFloorUsd` / `ZoneDustFloorUsd` | **`30,000` / `10,000`** | `20,000` / `6,000` | `10,000` / `3,000` | `4,000` / `1,500` |
| `HeavyAbsorption` (`5M` & `30s`) — `DustFloorUsd` | **`100,000`** | `50,000` | `25,000` | `10,000` |

---

## 2. Composite Profile — `QbitPort_HvnProfile` (Weekly → 1H)

> **Catatan Unit Kode (`HvnProfile.cs:486`):** Saat `EnableIntegerBuckets = true`, `Smoothing`, `MinTicks`, `Gap`, dan `LvnMinTicks` bekerja dalam **satuan `EffectiveStep`** milik chart tempat instance tersebut dipasang.

| Parameter (`InputParameter`) | `Weekly` *(Chart `1H`)* | `Overnight` *(LDN+NY, Chart `15M`)* | `RTH` *(Asia, Chart `15M`)* | `4H` *(Chart `15M`)* | `1H` *(Chart `5M`)* |
|---|---|---|---|---|---|
| **Time frame** | `Weekly` | `Overnight` | `RTH` | `4H` | `1H` |
| **Profile width (bars)** | `30` | `20` | `14` | `10` | `8` |
| **Smoothing passes** | `2` | `1` | `1` | `1` | `0` |
| **HVN min % of POC** | `70.0` | `70.0` | `70.0` | `72.0` | `75.0` |
| **Cluster drop-off %** | `78.0` | `80.0` | `80.0` | `82.0` | `85.0` |
| **Min cluster ticks** *(unit: EffectiveStep)* | `3` | `3` | `3` | `2` | `2` |
| **Gap tolerance (ticks)** *(unit: EffectiveStep)* | `2` | `2` | `1` | `1` | `1` |
| **Touch grace bars** | `1` | `2` | `2` | `1` | `1` |
| **Extend POC until touched** | `true` | `true` | `true` | `true` | `true` |
| **Max bars back** | `25000` | `25000` | `25000` | `25000` | `25000` |
| **Show volume labels** | `true` | `true` | `false` | `false` | `false` |
| **Min volume filter / Min volume** *(bypassed)* | `false` / `0` | `false` / `0` | `false` / `0` | `false` / `0` | `false` / `0` |
| **HVN touch alert** | `true` | `true` | `false` | `false` | `false` |
| **Show LVN zones** | `true` | `true` | `true` | `true` | `true` |
| **LVN max % of POC** | `22.0` | `25.0` | `25.0` | `25.0` | `28.0` |
| **LVN min consecutive ticks** *(unit: EffectiveStep)* | `2` | `2` | `2` | `1` | `1` |
| **Extend LVN until touched** | `true` | `true` | `true` | `true` | `true` |
| **Show developing profile** | `true` | `true` | `false` | `true` | `false` |
| **Extend right (blocks)** | `1` | `1` | `1` | `3` | `4` |
| **Show VAH / Show VAL** | `true` / `true` | `true` / `true` | `true` / `true` | `true` / `true` | `true` / `true` |
| **Value area %** | `70.0` | `70.0` | `70.0` | `70.0` | `70.0` |
| **Extend VAH/VAL until touched** | `true` | `true` | `true` | `true` | `true` |
| **Show VAH/VAL labels** | `true` | `true` | `true` | `true` | `false` |
| **VAH/VAL line width** | `3` | `2` | `2` | `1` | `1` |
| **Live transparency** | `15` | `12` | `5` | `10` | `5` |
| **POC line (ARGB)** | `180,255,165,0` | `130,255,165,0` | `90,255,190,80` | `75,255,165,0` | `55,255,165,0` |
| **LVN fill (ARGB)** | `55,186,103,255` | `48,186,103,255` | `40,170,110,240` | `45,186,103,255` | `38,186,103,255` |
| **VAH / VAL color (ARGB)** | `220,0,210,255` / `220,255,90,145` | `185,0,200,255` / `185,255,100,150` | `150,80,210,230` / `150,240,130,170` | `135,0,190,240` / `135,255,100,150` | `100,0,180,230` / `100,230,100,150` |
| **`[Crypto]` Enable 24/7 Calendar** | `true` | `true` | `true` | `true` | `true` |
| **`[Crypto]` Session mode** | `UtcDaily` | `UtcDaily` | `UtcDaily` | `UtcDaily` | `UtcDaily` |
| **`[Crypto]` Canonical Step (Auto / Rows / Bps / Lookback / Warmup)** | `true / 0 / 28 / 1.0 / 24 / 12` | `true / 0 / 28 / 1.0 / 24 / 12` | `true / 0 / 28 / 1.0 / 24 / 12` | `true / 0 / 28 / 1.0 / 24 / 12` | `true / 0 / 28 / 1.0 / 24 / 12` |
| **`[Crypto]` Enable Integer Bucket Re-Bucketing** | `true` | `true` | `true` | `true` | `true` |
| **`[Crypto]` Show Step & Warm-Up HUD** | **`true`** | `false` | `false` | **`true`** | **`true`** |

---

## 3. Composite Profile — `DeltaProfile` (3 Instance Terdistribusi di `1H`, `15M`, `5M`)

| Parameter (`InputParameter`) | Chart `1H` (`Weekly`) | Chart `15M` (`ON + RTH + 4H`) | Chart `5M` (`1H`) |
|---|---|---|---|
| **EnableMonthly / EnableWeekly** | `false` / **`true`** | `false` / `false` | `false` / `false` |
| **EnableOvernight / EnableRth** | `false` / `false` | **`true`** / **`true`** | `false` / `false` |
| **Enable4H / Enable1H** | `false` / `false` | **`true`** / `false` | `false` / **`true`** |
| **BlocksPerComposite** | `1` | `1` | `1` |
| **Mode / MinAbsRatio** | `B: RatioWithFloor (1)` / `0.30` | `B: RatioWithFloor (1)` / `0.30` | `B: RatioWithFloor (1)` / `0.30` |
| **UseZFilter** *(Binomial Legacy — WAJIB false)* | **`false`** | **`false`** | **`false`** |
| **UseTopK / TopK** | **`true`** / `3` | **`true`** / `3` | **`true`** / `3` |
| **MergeAdjacentRows** | `true` | `true` | `true` |
| **ComputeHvnLvn / HvnPct / LvnPct** | `true` / `70.0` / `25.0` | `true` / `70.0` / `25.0` | `true` / `70.0` / `25.0` |
| **OnlyOverlap** *(WAJIB false agar VAH/VAL/Edge masuk bus)* | **`false`** | **`false`** | **`false`** |
| **ToleranceTicks** | `2` | `2` | `2` |
| **ExtendBlocks** | **`1`** *(1 minggu)* | **`3`** *(ON/RTH otomatis ke sesi lawan; 4H = 12 jam)* | **`4`** *(4 jam = 1 blok 4H)* |
| **ShowForming / ShowDevelopingZone** | `false` / `false` | `false` / `true` | `false` / `true` |
| **ShowHistogram** | `false` | `false` | `false` |
| **ScaleOpacity / OpacityMin / OpacityMax** | `true` / `25` / `70` | `true` / `20` / `60` | `true` / `18` / `55` |
| **LabelRatio / LabelOverlap / LabelBlock** | `true` / `true` / `true` | `true` / `true` / `true` | `true` / `true` / `true` |
| **LabelDelta / LabelVolume / LabelZ** | `false` / `false` / `false` | `false` / `false` / `false` | `false` / `false` / `false` |
| **TextOnRight / FontSize / AlertOnTouch** | `true` / `9` / `true` | `true` / `9` / `true` | `true` / `8` / `false` |
| **`[Crypto]` Enable 24/7 Crypto Sessions** | **`true`** | **`true`** | **`true`** |
| **`[Crypto]` Sync to Canonical Effective Step** | **`true`** | **`true`** | **`true`** |
| **`[Crypto]` Enable Adaptive Dual-Gate (USD + MAD Z)** | **`true`** | **`true`** | **`true`** |
| **`[Crypto]` Minimum row Z** | **`1.75`** | **`1.60`** | **`1.50`** |
| **`[Crypto]` Dust floor (USD)** *(BTC Master)* | **`100,000`** | **`50,000`** | **`25,000`** |
| **`[Crypto]` Median multiplier** | **`1.75`** | **`1.60`** | **`1.50`** |
| **`[Crypto]` Enable Opposing Delta % Filter** | **`true`** | **`true`** | **`true`** |
| **`[Crypto]` Opposing delta fraction** | **`0.30`** | **`0.30`** | **`0.30`** |

---

## 4. Publisher 3 — `QbitPort_ImbalanceLevels` (Utama di `5M`, Opsional di `30s`)

| Parameter (`InputParameter`) | Chart `5M` *(Utama)* | Chart `30s` *(Opsional Sniper)* |
|---|---|---|
| **Min imbalance ratio (%)** | **`450`** | **`450`** |
| **Min stack range** | **`3`** | **`3`** |
| **Min volume / Ignore zero values** *(legacy)* | `0` / `false` | `0` / `false` |
| **Touch alert** | `false` | `false` |
| **Min row Z-score (0 = legacy)** | **`1.50`** | **`1.50`** |
| **Max gap ticks** *(legacy)* | `0` | `0` |
| **Scale opacity by strength** | `true` | `true` |
| **Extreme Z-score threshold (0 = off)** | **`3.50`** | **`3.50`** |
| **Show intrabar preview** *(anti-repaint)* | **`false`** | **`false`** |
| **Require armed (anti-zombie)** | **`true`** | **`true`** |
| **Bus touch grace bars** | **`3`** *(15 menit)* | **`4`** *(2 menit)* |
| **Max zone age bars** | **`144`** *(12 jam)* | **`240`** *(2 jam)* |
| **Log stacks to CSV (shadow) / Outcome bars** | `false` / `12` | `false` / `20` |
| **`[Crypto]` Sync to Canonical Effective Step** | **`true`** | **`true`** |
| **`[Crypto]` Max gap steps** | **`0`** | **`0`** |
| **`[Crypto]` Enable Linear MAD Robust Z-Score** | **`true`** | **`true`** |
| **`[Crypto]` Enable Adaptive Dual-Gate (USD + Median)** | **`true`** | **`true`** |
| **`[Crypto]` Dust floor (USD)** *(BTC Master)* | **`25,000`** | **`10,000`** |
| **`[Crypto]` Median multiplier** | **`1.50`** | **`1.50`** |
| **`[Crypto]` Enable Zero-Denominator Guard** | **`true`** | **`true`** |

---

## 5. Consumer 1 — `AbsorptionMarkers` (Chart `5M` & Chart `30s`)

> **Temuan Kode Kritis:** `BandTicks` diukur dalam **native exchange tick**, sehingga wajib disetel **`10`** pada CryptoPerp. Kedua chart (`5M` dan `30s`) sama-sama membaca **seluruh Key Level HTF–LTF** melalui `LevelScope`, sementara `TouchToleranceSteps = 1.5` otomatis diskalakan ke `StepScope` lokal masing-masing chart.

| Parameter (`InputParameter`) | Chart `5M` | Chart `30s` |
|---|---|---|
| **Use relative sizing / Scale bubbles** | `true` / `true` | `true` / `true` |
| **Medium / Thick threshold multiplier** | `1.5` / `2.2` | `1.5` / `2.2` |
| **Baseline sessions / Local delta percentile** | `14` / `90` | `14` / `90` |
| **Maximum range (% of session median)** | **`75`** | **`75`** |
| **Minimum local dominance (%)** | **`25`** | **`25`** |
| **Extreme band width (ticks)** *(native tick)* | **`10`** | **`10`** |
| **Allow wick-snapback absorption** | **`true`** | **`true`** |
| **Max snapback body (%) / Min snapback close (%)** | **`45`** / **`65`** | **`45`** / **`65`** |
| **Restrict to 30s/1m timeframes** | **`false`** | **`false`** |
| **Enable live alerts** | **`true`** | **`true`** |
| **Enable level confluence / Out-of-zone mode** | **`true`** / **`Hide Out-of-Zone`** | **`true`** / **`Hide Out-of-Zone`** |
| **Highlight first-touch A+** | **`true`** | **`true`** |
| **Track outcome bars / Show failed absorption** | **`3`** *(15 menit)* / **`true`** | **`5`** *(2,5 menit)* / **`true`** |
| **Alert on outcome** | `false` | `false` |
| **`[Crypto]` Enable 24/7 Crypto Sessions** | **`true`** | **`true`** |
| **`[Crypto]` Enable Step-Normalized Bus Proximity** | **`true`** | **`true`** |
| **`[Crypto]` Touch tolerance (steps)** | **`1.50`** | **`1.50`** |
| **`[Crypto]` Require Armed Key Level (Bus Gate)** | **`true`** | **`true`** |
| **`[Crypto]` Bus touch grace bars** | **`2`** *(10 menit)* | **`4`** *(2 menit)* |
| **`[Crypto]` Enable Linear MAD Robust Z-Score** | **`true`** | **`true`** |
| **`[Crypto]` Minimum bar Z** | **`1.50`** | **`1.50`** |
| **`[Crypto]` Enable Adaptive Dual-Gate (USD Notional)** | **`true`** | **`true`** |
| **`[Crypto]` Bar dust floor (USD)** *(BTC Master)* | **`150,000`** | **`30,000`** |
| **`[Crypto]` Zone dust floor (USD)** *(BTC Master)* | **`15,000`** | **`10,000`** |
| **`[Crypto]` Median multiplier** | **`1.50`** | **`1.50`** |
| **`[Crypto]` Enable Min Wick Ratio Filter / Min ratio** | **`true`** / **`0.30`** | **`true`** / **`0.30`** |

---

## 6. Consumer 2 — `QbitPort_HeavyAbsorption` (Chart `5M` & Chart `30s`)

| Parameter (`InputParameter`) | Chart `5M` | Chart `30s` |
|---|---|---|
| **Alert at bar close / Alert on outcome** | **`true`** / **`true`** | **`true`** / **`true`** |
| **Enable wick imbalance filter / Min wick dominance (%)** | **`true`** / **`25`** | **`true`** / **`25`** |
| **Enable level confluence / Out-of-zone mode** | **`true`** / **`Hide Out-of-Zone`** | **`true`** / **`Hide Out-of-Zone`** |
| **Highlight first-touch A+** | **`true`** | **`true`** |
| **Track outcome bars / Show failed absorption** | **`3`** / **`true`** | **`5`** / **`true`** |
| **`[Crypto]` Enable 24/7 Session Baseline** | **`true`** | **`true`** |
| **`[Crypto]` Enable Step-Normalized Bus Proximity** | **`true`** | **`true`** |
| **`[Crypto]` Touch tolerance (steps)** | **`1.50`** | **`1.50`** |
| **`[Crypto]` Require Armed A+ Confluence** | **`true`** | **`true`** |
| **`[Crypto]` Bus touch grace bars** | **`2`** | **`4`** |
| **`[Crypto]` Enable Linear MAD Robust Z-Score** | **`true`** | **`true`** |
| **`[Crypto]` Heavy Z threshold** | **`2.75`** | **`2.75`** |
| **`[Crypto]` Enable Adaptive Dual-Gate (Whale USD Floor)** | **`true`** | **`true`** |
| **`[Crypto]` Dust floor (USD)** *(BTC Master)* | **`100,000`** | **`100,000`** |
| **`[Crypto]` Median multiplier** | **`2.50`** | **`2.50`** |

---

## 7. Panduan Build 6 DLL Baru di WSL (0 Kuota Codex/Antigravity)

Setelah mengunduh **`OrderFlowSuite.Crypto.Source.CrossChartBus.zip`**, ekstrak ke direktori kerja WSL Anda (mis. `~/OrderFlowSuite_CryptoPerp_v2`) lalu jalankan perintah berikut di terminal WSL:

```sh
export PATH="$HOME/.dotnet:$PATH"
dotnet build OrderFlowSuite.Crypto.sln -c Release -m:1 -p:UseSharedCompilation=false
dotnet test OrderFlowSuite.Crypto.sln --no-build -c Release -m:1 -p:UseSharedCompilation=false -p:InProcessXunit=true
```

Seluruh **6 DLL Release** siap pakai akan keluar di folder `dist/` (`OrderFlowSuite.Crypto.Core.dll` + 5 file `*_Crypto.dll`), dan seluruh **73 xUnit test** (72 test bawaan + 1 test baru `CrossChartLevelScopeUnifiesTimeframesWhileKeepingStepsAndConnectionsIsolated`) akan terverifikasi otomatis. Salin keenam DLL tersebut ke folder indikator Quantower Anda, lalu muat chart berurutan dari **`1H` → `15M` → `5M` → `30s`**.
