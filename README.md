# TSA Airport Claims Dashboard

Dashboard Power BI untuk menganalisis klaim penumpang terhadap TSA (Transportation Security Administration) yang diterima pada 2002 sampai 2015.

![Tampilan dashboard](images/Dashboard.jpeg)

## Tujuan

Melihat tren klaim, nilai yang diklaim dibandingkan yang dibayarkan, status klaim, serta bandara, maskapai, dan barang yang paling sering terkait klaim.

## Dataset

- Jumlah data: 140.320 klaim

## Tools dan Proses

- **Power Query:** menghapus kolom nomor klaim dan indeks, mengubah tipe data, menyeragamkan status (`Approve` menjadi `Approved`, `Deny` menjadi `Denied`), dan mengisi nilai kosong pada beberapa kolom dengan `Not Define`.
- **Power BI:** KPI card, area/line chart, filled map, bar chart, column chart, dan donut chart.

## KPI Utama

| Total Klaim | Nilai Diklaim | Nilai Dibayarkan | Bandara Terbanyak |
|---|---|---|---|
| 140.320 | $617,05 juta | $202,57 juta | LAX |

## Insight

- **Tren:** klaim memuncak pada 2004 (19.612), turun hingga 4.486 pada 2014, lalu naik menjadi 5.815 pada 2015.
- **Status:** 58,26% ditolak, 26,11% disetujui, dan 15,63% diselesaikan lewat *settlement*.
- **Pembayaran:** total yang dibayarkan sekitar 32,8% dari total yang diklaim.
- **Bandara:** LAX (6.083), JFK (5.945), dan ORD (4.831) memiliki klaim terbanyak.
- **Jenis klaim:** Passenger Property Loss (79.778) dan Property Damage (55.328) mendominasi.
- **Maskapai:** Delta Air Lines memiliki nilai klaim tertinggi (sekitar $80,96 juta), disusul American Airlines (sekitar $77,84 juta).

## Keterbatasan

- Klaim tanpa nama maskapai (`Not Define`) bernilai sekitar $79,07 juta dan tidak ditampilkan pada grafik maskapai.
- Jumlah klaim tidak dibandingkan dengan jumlah penumpang, sehingga tidak menunjukkan tingkat risiko bandara atau maskapai.
- Analisis bersifat deskriptif dan tidak menjelaskan penyebab perubahan tren.

## Catatan Dashboard

- Grafik **Claim by Type & Site** belum memuat *Employee Loss* (300 klaim pada Checked Baggage dan Checkpoint). Yang tampil adalah *Personal Injury* (271 klaim).
- Peta berjudul *Average Claim Amount by Airport* sebenarnya menampilkan **total** nilai klaim.

## Author

**Nazwa Alifa Rahmadhani**
