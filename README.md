# 🥇 M4DI Gold HedgeGrid — No SL EA

<div align="center">

![Version](https://img.shields.io/badge/version-2.0-gold?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-MetaTrader%205-blue?style=for-the-badge)
![Symbol](https://img.shields.io/badge/symbol-XAUUSD-yellow?style=for-the-badge)
![Timeframe](https://img.shields.io/badge/timeframe-M5-orange?style=for-the-badge)
![License](https://img.shields.io/badge/license-Private-red?style=for-the-badge)

**Expert Advisor agresif untuk XAUUSD — Follow Trend + Hedging Grid tanpa Stop Loss**

*Dikembangkan oleh* **M4DI~UciH4** | [github.com/RizkyEvory](https://github.com/RizkyEvory)

</div>

---

## 📋 Daftar Isi

- [Tentang EA](#-tentang-ea)
- [Cara Kerja](#-cara-kerja)
- [Persyaratan Sistem](#-persyaratan-sistem)
- [Instalasi](#-instalasi)
- [Parameter Input](#-parameter-input)
- [Dashboard Real-Time](#-dashboard-real-time)
- [Strategi Trading](#-strategi-trading)
- [Manajemen Risiko](#-manajemen-risiko)
- [Backtesting & Optimasi](#-backtesting--optimasi)
- [Rekomendasi Pengaturan](#-rekomendasi-pengaturan)
- [FAQ](#-faq)
- [Peringatan Risiko](#️-peringatan-risiko)

---

## 🚀 Tentang EA

**M4DI Gold HedgeGrid v2.0** adalah Expert Advisor (EA/Robot Trading) untuk MetaTrader 5 yang dirancang khusus untuk trading pasangan **XAUUSD (Gold)** pada timeframe **M5**. EA ini menggabungkan tiga teknik canggih:

| Teknik | Deskripsi |
|--------|-----------|
| 🔥 **Follow Trend** | Mendeteksi arah trend menggunakan indikator SuperTrend (ATR-based) |
| 🕸️ **Grid System** | Menempatkan pending orders secara bertingkat mengikuti arah trend |
| 🛡️ **Hedging** | Membuka posisi berlawanan sebagai perlindungan saat floating loss besar |

> ⚠️ **Mode Khusus:** EA ini beroperasi **TANPA STOP LOSS** — proteksi dilakukan melalui sistem hedging dan Auto Take Profit berbasis ATR.

---

## 🧠 Cara Kerja

### Alur Eksekusi Utama

```
OnTick() dipanggil setiap tick
│
├── 1. Cek Target Profit Harian
│       └── Jika tercapai → Close All Positions
│
├── 2. Update ATR & Spread
│
├── 3. Deteksi Bar Baru (M5)
│       ├── Hitung SuperTrend
│       ├── Deteksi arah trend (BULLISH / BEARISH)
│       └── Jika trend berubah → Hapus pending order berlawanan
│
├── 4. Update Grid (Pasang Pending Orders)
│       ├── BULLISH → BUY STOP di atas harga
│       └── BEARISH → SELL STOP di bawah harga
│
├── 5. Cek Kondisi Hedging
│       ├── Long floating loss ≥ HedgeTrigger ATR → Buka SELL hedge
│       └── Short floating loss ≥ HedgeTrigger ATR → Buka BUY hedge
│
├── 6. Manajemen Posisi
│       ├── Trailing Take Profit
│       ├── Auto Close jika profit ≥ ATR Multiplier
│       └── Close Hedge jika profit ≥ 1 ATR
│
└── 7. Update Dashboard
```

### Logika SuperTrend

SuperTrend dihitung secara manual (built-in, tanpa indikator eksternal):

```
Median = (High + Low) / 2
Upper Band = Median + (Multiplier × ATR)
Lower Band = Median − (Multiplier × ATR)

BULLISH  → jika Close > Lower Band (sebelumnya)
BEARISH  → jika Close < Upper Band (sebelumnya)
```

### Logika Grid

```
Trend BULLISH:
  Level 1: BUY STOP @ Ask + (1 × GridStep)
  Level 2: BUY STOP @ Ask + (2 × GridStep)  [Lot × Multiplier¹]
  Level 3: BUY STOP @ Ask + (3 × GridStep)  [Lot × Multiplier²]
  ...hingga MaxGridLevels

Trend BEARISH:
  Level 1: SELL STOP @ Bid − (1 × GridStep)
  Level 2: SELL STOP @ Bid − (2 × GridStep)  [Lot × Multiplier¹]
  ...
```

### Logika Hedging

```
Posisi LONG yang rugi:
  Jika (AvgHargaLong − BidSaat ini) ≥ HedgeTrigger × ATR
  → Buka SELL sebesar (TotalVolumeLong × HedgeRatio)

Posisi SHORT yang rugi:
  Jika (AskSaat ini − AvgHargaShort) ≥ HedgeTrigger × ATR
  → Buka BUY sebesar (TotalVolumeShort × HedgeRatio)
```

---

## 💻 Persyaratan Sistem

| Komponen | Spesifikasi Minimum |
|----------|-------------------|
| **Platform** | MetaTrader 5 (Build 3000+) |
| **Symbol** | XAUUSD / Gold |
| **Timeframe** | M5 (Wajib) |
| **Akun** | Hedging Account (bukan Netting) |
| **Modal Minimum** | $500 (rekomendasi $1000+) |
| **Leverage** | 1:100 atau lebih tinggi |
| **Koneksi** | VPS dengan ping rendah (<50ms) |

> 💡 Pastikan akun Anda mendukung **hedging** (memiliki posisi BUY dan SELL secara bersamaan pada pair yang sama).

---

## 📥 Instalasi

### Langkah 1 — Salin File EA

```
Salin file  M4DI_Gold_HedgeGrid_NoSL.mq5
ke folder:  [MT5 Data Folder]\MQL5\Experts\
```

Untuk menemukan folder MT5:
`MT5 → File → Open Data Folder → MQL5 → Experts`

### Langkah 2 — Kompilasi

1. Buka MetaEditor (tekan `F4` di MT5)
2. Buka file `M4DI_Gold_HedgeGrid_NoSL.mq5`
3. Tekan `F7` atau klik tombol **Compile**
4. Pastikan tidak ada error (warning boleh ada)

### Langkah 3 — Pasang ke Chart

1. Buka chart **XAUUSD, M5**
2. Buka panel **Navigator** → **Expert Advisors**
3. Drag & drop EA ke chart
4. Sesuaikan parameter (lihat bagian [Parameter Input](#-parameter-input))
5. Centang **Allow Algo Trading**
6. Klik **OK**

### Langkah 4 — Aktifkan AutoTrading

Pastikan tombol **AutoTrading** di toolbar MT5 berwarna **hijau** ✅

---

## ⚙️ Parameter Input

### 🎯 Pengaturan Lot & Posisi

| Parameter | Default | Deskripsi |
|-----------|---------|-----------|
| `InpLotSize` | `0.01` | Lot dasar untuk order pertama di setiap level grid |
| `InpMaxPositions` | `10` | Batas maksimum total posisi (long + short + hedge) |
| `InpLotMultiplier` | `1.5` | Pengali lot untuk setiap level grid berikutnya (efek averaging) |

**Contoh perhitungan lot dengan multiplier 1.5:**
```
Level 1: 0.01
Level 2: 0.01 × 1.5¹ = 0.015
Level 3: 0.01 × 1.5² = 0.0225
Level 4: 0.01 × 1.5³ = 0.034
Level 5: 0.01 × 1.5⁴ = 0.051
```

---

### 🕸️ Pengaturan Grid

| Parameter | Default | Deskripsi |
|-----------|---------|-----------|
| `InpGridStep` | `500` | Jarak antar level grid dalam poin (500 poin = 50 pip untuk XAUUSD) |
| `InpMaxGridLevels` | `5` | Jumlah maksimum level grid yang dipasang secara bersamaan |
| `InpGridExpireBars` | `100` | Pending order otomatis dihapus setelah N bar tidak tereksekusi |

> 💡 Untuk XAUUSD dengan 5 digit: 1 pip = 10 poin. Grid 500 poin = 50 pip = $5 per 0.01 lot.

---

### 📈 Pengaturan Take Profit

| Parameter | Default | Deskripsi |
|-----------|---------|-----------|
| `InpATRPeriod` | `14` | Periode perhitungan ATR (Average True Range) |
| `InpATRMultiplierTP` | `2.0` | TP ditempatkan pada jarak 2× ATR dari harga entry |
| `InpMinTPPips` | `30` | Jarak minimum TP dalam pips, sebagai floor protection |
| `InpTrailTPStart` | `1.0` | Trailing TP mulai aktif setelah profit mencapai 1× ATR |
| `InpTrailTPOffset` | `0.5` | Jarak trailing TP dari harga saat ini (dalam ATR) |
| `InpUseAutoTP` | `true` | Aktifkan Auto Take Profit berbasis ATR |
| `InpQuickTPPips` | `50` | TP cepat dalam pips (digunakan jika Auto TP dinonaktifkan) |

**Cara kerja Trailing TP:**
```
Saat profit ≥ TrailTPStart × ATR:
  BUY:  TP baru = Bid + (TrailTPOffset × ATR)  [selalu naik, tidak turun]
  SELL: TP baru = Ask − (TrailTPOffset × ATR)  [selalu turun, tidak naik]
```

---

### 🛡️ Pengaturan Hedge

| Parameter | Default | Deskripsi |
|-----------|---------|-----------|
| `InpHedgeRatio` | `0.5` | Ukuran posisi hedge = 50% dari total volume posisi yang dilindungi |
| `InpHedgeTrigger` | `2.0` | Hedging aktif saat floating loss mencapai 2× ATR |
| `InpHedgeTPMulti` | `1.5` | TP posisi hedge = 1.5× ATR dari harga entry hedge |

---

### 🎯 Pengaturan Target Profit

| Parameter | Default | Deskripsi |
|-----------|---------|-----------|
| `InpUseProfitTarget` | `true` | Aktifkan sistem target profit harian |
| `InpDailyTarget` | `100.0` | Target profit harian dalam USD |
| `InpCloseAllOnTarget` | `true` | Tutup semua posisi secara otomatis saat target tercapai |

> 📌 Profit harian dihitung dari: **posisi tertutup hari ini + floating profit saat ini**

---

### 🔧 Pengaturan Lainnya

| Parameter | Default | Deskripsi |
|-----------|---------|-----------|
| `InpMagicNumber` | `20240318` | ID unik EA ini — jangan sama dengan EA lain di chart |
| `InpSuperTrendPeriod` | `10` | Periode ATR untuk perhitungan SuperTrend |
| `InpSuperTrendMult` | `3.0` | Multiplier SuperTrend (lebih besar = lebih lambat ganti arah) |

---

## 📊 Dashboard Real-Time

EA dilengkapi dashboard interaktif yang tampil di sudut kiri atas chart:

```
┌─────────────────────────────┐
│  ⚡ M4DI GOLD HEDGE GRID   │
│         v2.0 NoSL           │
├─────────────────────────────┤
│  TREND   ▲ BULLISH          │
│  SuperTrend  2345.67        │
├─────────────────────────────┤
│  Ask     2350.12            │
│  Bid     2349.98            │
│  Spread  14.0 pts           │
│  ATR     8.45               │
├─────────────────────────────┤
│  Long    3  │  Short   0    │
│  Hedge   1  │  Pending 4    │
│  Total   4/10               │
│  Volume  0.06               │
├─────────────────────────────┤
│  Float   +12.34 USD         │
│  Daily   +45.67 USD         │
│  Target  $100.00            │
├─────────────────────────────┤
│  Grid Step: [−] 500 [+]     │
├─────────────────────────────┤
│  [    CLOSE ALL    ]        │
├─────────────────────────────┤
│  Status: RUNNING            │
│  Time:   14:23:45           │
└─────────────────────────────┘
```

### Kontrol Dashboard

| Tombol | Fungsi |
|--------|--------|
| `[−]` | Kurangi grid step sebesar 10 poin (min: 10) |
| `[+]` | Tambah grid step sebesar 10 poin (maks: 5000) |
| `[CLOSE ALL]` | Tutup semua posisi & hapus semua pending order |

### Kode Warna Status

| Warna | Status | Arti |
|-------|--------|------|
| 🟢 Hijau | `RUNNING` | EA aktif berjalan normal |
| 🟡 Kuning | `HEDGING` | Sedang ada posisi hedge aktif |
| 🟠 Oranye | `MAX POS` | Jumlah posisi mencapai batas maksimum |
| 🥇 Gold | `TARGET ✓` | Target profit harian telah tercapai |

---

## 📐 Strategi Trading

### Fase 1 — Deteksi Trend (Per Bar M5)

EA menghitung SuperTrend setiap kali bar M5 baru terbentuk menggunakan data OHLC dan ATR. Arah trend ditentukan berdasarkan posisi harga close terhadap garis SuperTrend.

### Fase 2 — Grid Placement (Per Tick)

Setelah trend terdeteksi:
- **BULLISH:** EA memasang 1–5 level BUY STOP di atas harga Ask
- **BEARISH:** EA memasang 1–5 level SELL STOP di bawah harga Bid

Jika trend berubah, semua pending order berlawanan dihapus otomatis dan grid baru dibuat sesuai trend baru.

### Fase 3 — Take Profit Management

Setiap posisi yang tereksekusi mendapat TP otomatis berbasis ATR. Saat profit mulai tumbuh, sistem Trailing TP akan menggeser TP mengikuti harga untuk mengunci profit.

### Fase 4 — Hedging (Proteksi Darurat)

Jika harga berbalik melawan posisi yang ada dan floating loss melebihi threshold:
1. EA menghitung rata-rata harga tertimbang (volume-weighted average price)
2. Membuka posisi berlawanan dengan ukuran = `Total Volume × HedgeRatio`
3. Posisi hedge ditutup otomatis saat mencapai profit ≥ 1 ATR

### Fase 5 — Daily Target & Reset

Setiap hari EA memantau total profit (closed + floating). Jika target harian tercapai dan `InpCloseAllOnTarget = true`, semua posisi ditutup dan EA berhenti membuka posisi baru hingga hari berikutnya.

---

## ⚠️ Manajemen Risiko

### Risiko Utama

Karena EA ini beroperasi **TANPA STOP LOSS**, risiko drawdown bisa sangat besar. Berikut langkah mitigasi yang sudah built-in:

| Mekanisme | Cara Kerja |
|-----------|-----------|
| **Auto TP berbasis ATR** | Setiap posisi punya target profit dinamis |
| **Trailing TP** | Mengunci profit saat harga bergerak favorable |
| **Hedging** | Membuka posisi berlawanan saat floating loss besar |
| **Max Positions** | Membatasi jumlah posisi agar tidak overeksposur |
| **Grid Expiry** | Pending order otomatis dihapus jika tidak tereksekusi |
| **Daily Target** | Menghentikan trading saat target harian tercapai |

### Kalkulasi Modal yang Disarankan

Untuk lot dasar `0.01` dengan grid 5 level dan multiplier 1.5:

```
Total eksposur maksimum:
Level 1: 0.01 lot  (~$1/pip)
Level 2: 0.015 lot (~$1.5/pip)
Level 3: 0.023 lot (~$2.3/pip)
Level 4: 0.034 lot (~$3.4/pip)
Level 5: 0.051 lot (~$5.1/pip)

Total: ~0.13 lot = ~$13/pip untuk XAUUSD

Rekomendasi modal minimum: $1,000 per 0.01 lot dasar
```

---

## 🔬 Backtesting & Optimasi

### Pengaturan Strategy Tester yang Disarankan

| Setting | Nilai |
|---------|-------|
| **Symbol** | XAUUSD |
| **Timeframe** | M5 |
| **Model** | Every Tick Based on Real Ticks |
| **Spread** | Current / Use actual |
| **Deposit** | $10,000 |
| **Leverage** | 1:100 |
| **Periode** | Minimal 3 bulan |

### Parameter untuk Optimasi

Urutan prioritas parameter yang dioptimasi:

1. `InpGridStep` — range: 200–1000, step: 50
2. `InpSuperTrendMult` — range: 2.0–5.0, step: 0.5
3. `InpATRMultiplierTP` — range: 1.0–3.0, step: 0.5
4. `InpHedgeTrigger` — range: 1.0–4.0, step: 0.5
5. `InpLotMultiplier` — range: 1.0–2.0, step: 0.1

### Fitness Function

EA menggunakan formula custom untuk backtesting:

```
Score = (Total Profit / Max Drawdown) × Profit Factor
```

Carilah kombinasi parameter dengan Score tertinggi dan Drawdown < 30%.

---

## 💡 Rekomendasi Pengaturan

### Setup Konservatif (Risiko Rendah)

```
InpLotSize        = 0.01
InpMaxPositions   = 6
InpLotMultiplier  = 1.2
InpGridStep       = 800
InpMaxGridLevels  = 3
InpHedgeTrigger   = 3.0
InpDailyTarget    = 50.0
```

### Setup Standar (Risiko Sedang)

```
InpLotSize        = 0.01
InpMaxPositions   = 10
InpLotMultiplier  = 1.5
InpGridStep       = 500
InpMaxGridLevels  = 5
InpHedgeTrigger   = 2.0
InpDailyTarget    = 100.0
```

### Setup Agresif (Risiko Tinggi — Ahli)

```
InpLotSize        = 0.02
InpMaxPositions   = 15
InpLotMultiplier  = 1.8
InpGridStep       = 300
InpMaxGridLevels  = 5
InpHedgeTrigger   = 1.5
InpDailyTarget    = 200.0
```

> ⚠️ Setup agresif hanya untuk akun yang siap menghadapi drawdown besar. Gunakan dengan modal yang memadai.

---

## ❓ FAQ

**Q: Mengapa EA tidak membuka posisi pertama?**
> A: EA menggunakan sistem grid — ia memasang pending order, bukan market order langsung. Posisi akan terbuka saat harga mencapai level grid yang telah ditentukan. Pastikan ATR berhasil dihitung (cek tab Experts di MT5 untuk pesan error).

**Q: Kenapa ada pesan "Grid step terlalu kecil"?**
> A: Grid step akan otomatis disesuaikan agar lebih besar dari `StopLevel + Spread` yang ditetapkan broker. Ini adalah keamanan wajib.

**Q: Apakah EA bisa dijalankan di timeframe selain M5?**
> A: EA dirancang untuk M5. Bisa dijalankan di timeframe lain, namun performa tidak dioptimasi untuk itu. Gunakan M5 untuk hasil terbaik.

**Q: Magic Number untuk apa?**
> A: Magic Number adalah ID unik EA ini. Jika kamu menjalankan beberapa EA di akun yang sama, pastikan setiap EA punya Magic Number yang berbeda agar tidak saling mengganggu.

**Q: Apakah bisa digunakan di pair selain XAUUSD?**
> A: Secara teknis bisa, tapi semua parameter (terutama GridStep dan lot) perlu disesuaikan ulang karena setiap pair memiliki volatilitas dan pip value yang berbeda.

**Q: Kenapa EA tiba-tiba Close All posisi?**
> A: Kemungkinan target profit harian (`InpDailyTarget`) telah tercapai. Ini adalah fitur, bukan bug. Atur `InpUseProfitTarget = false` jika tidak ingin ada auto close harian.

---

## ⚡ Changelog

### v2.0 (Current)
- ✅ Sistem TANPA STOP LOSS — full Auto TP
- ✅ Dashboard interaktif dengan tombol kontrol real-time
- ✅ Trailing Take Profit berbasis ATR
- ✅ SuperTrend built-in (tanpa indikator eksternal)
- ✅ Lot multiplier untuk averaging grid
- ✅ Auto-delete pending order kadaluarsa
- ✅ Target profit harian dengan auto close
- ✅ Custom fitness function untuk Strategy Tester

### v1.0
- Implementasi awal grid + hedge dasar

---

## 🛡️ Peringatan Risiko

```
╔══════════════════════════════════════════════════════════╗
║                  ⚠️  PERINGATAN RISIKO  ⚠️              ║
╠══════════════════════════════════════════════════════════╣
║                                                          ║
║  EA ini beroperasi TANPA STOP LOSS. Dalam kondisi pasar  ║
║  yang ekstrem (news besar, gap, black swan event), EA    ║
║  dapat mengalami drawdown yang sangat besar atau bahkan  ║
║  margin call.                                            ║
║                                                          ║
║  • Jangan gunakan modal yang tidak siap hilang           ║
║  • Selalu monitor EA secara berkala                      ║
║  • Gunakan VPS untuk menjaga koneksi tetap stabil        ║
║  • Backtest terlebih dahulu sebelum live trading         ║
║  • Mulai dengan lot terkecil (0.01) untuk live testing   ║
║                                                          ║
║  PAST PERFORMANCE DOES NOT GUARANTEE FUTURE RESULTS.    ║
║                                                          ║
╚══════════════════════════════════════════════════════════╝
```

---

## 👤 Author

**M4DI~UciH4**
- GitHub: [github.com/RizkyEvory](https://github.com/RizkyEvory)
- Magic Number Default: `20240318`

---

<div align="center">

**⚡ Happy Trading & Manage Your Risk! ⚡**

*"The market is a device for transferring money from the impatient to the patient."*
— Warren Buffett

</div>
