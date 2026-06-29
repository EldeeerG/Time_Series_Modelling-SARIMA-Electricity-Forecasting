# PRW - Peramalan Penjualan Ritel Listrik dengan Model SARIMA

## Deskripsi

Project ini merupakan implementasi model **SARIMA (Seasonal Autoregressive Integrated Moving Average)** untuk meramalkan penjualan ritel listrik di Amerika Serikat. Analisis ini menggunakan data historis bulanan dari tahun 2001 hingga 2026.

## Dataset

- **Sumber**: [Retail Sales of Electricity — U.S. Energy Information Administration (EIA)](https://www.eia.gov/electricity/data/browser/)
- **File**: `Retail_Sales_of_Electricity_EIA_Gov.xlsx`
- **Periode**: Januari 2001 – April 2026
- **Total Observasi**: 304 data bulanan
- **Satuan**: kWh (Kilowatt-hour)

## Metodologi

1. **Eksplorasi Data** — Visualisasi deret waktu dan dekomposisi musiman
2. **Uji Stasioneritas** — ADF Test dan KPSS Test
3. **Transformasi Data** — Transformasi akar kuadrat (sqrt) untuk stabilisasi varians
4. **Identifikasi Model** — Analisis ACF/PACF dan Auto ARIMA
5. **Estimasi Parameter** — Fitting model SARIMA
6. **Diagnostik Model** — Uji Ljung-Box, uji normalitas residual
7. **Peramalan** — Forecasting 12 bulan ke depan dengan interval kepercayaan

## Teknologi

- **Python 3.x**
- **Pandas** — Manipulasi data
- **NumPy** — Komputasi numerik
- **Matplotlib** — Visualisasi
- **Statsmodels** — Model SARIMA dan uji statistik
- **SciPy** — Uji statistik tambahan
- **pmdarima** — Auto ARIMA

## Struktur File

```
PRW/
├── Forecast_SARIMA_Electricity_Time_Series_Modelling.ipynb  # Notebook utama
├── Retail_Sales_of_Electricity_EIA_Gov.xlsx                 # Dataset (sumber: EIA.gov)
├── FINAL PROJECT PRW - Model SARIMA.pdf                     # Laporan final
├── README.md                                                # Dokumentasi
└── .gitignore                                               # Git ignore rules
```

## Cara Penggunaan

1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib scipy statsmodels pmdarima openpyxl
   ```

2. Buka notebook:
   ```bash
   jupyter notebook "Forecast_SARIMA_Electricity_Time_Series_Modelling.ipynb"
   ```

3. Jalankan semua cell secara berurutan.

## Hasil

Model SARIMA berhasil memodelkan pola musiman tahunan pada data penjualan listrik dan menghasilkan peramalan 12 bulan ke depan (out-of-sample) dengan evaluasi menggunakan metrik MAPE, RMSE, dan MAE.

## Penulis

**Arfianti Fadilah Putri 	()**

**Tresnaldi Galih Pratama 	()** 

**Reihan Maulana Alhaidar 	()**

## Lisensi

Project ini dibuat untuk keperluan akademik (Tugas Akhir Mata Kuliah Pemodelan Runtun Waktu, Program Studi Teknolodi Sains Data, Universitas Airlangga).
