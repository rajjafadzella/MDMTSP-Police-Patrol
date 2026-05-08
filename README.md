# allpolsek — TSP Patroli (Surabaya)

Repositori ini berisi notebook `TSP Patroli.ipynb` untuk membentuk rute patroli (permasalahan TSP) dari setiap **polsek** menuju **titik rawan** per kecamatan, serta membandingkan beberapa metode (NN, SA, ACO, PSO, GA beserta variasinya). Output utama berupa file CSV hasil rute, peta HTML, dan dashboard ringkasan.

## Prasyarat

- Python **3.11+** (notebook ini tercatat menggunakan 3.11.x).
- Koneksi internet saat eksekusi pertama (OSMnx akan mengambil graph jalan Surabaya dari OpenStreetMap).
- Pada Windows, apabila instalasi `osmnx` melalui `pip` bermasalah, disarankan menggunakan **Conda (conda-forge)**.
- Untuk menjalankan dashboard melalui VS Code, diperlukan ekstensi **Live Server** (`ritwickdey.LiveServer`).

## Instalasi (pip + venv) — PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Instalasi (Conda) — direkomendasikan untuk Windows

```powershell
conda create -n allpolsek python=3.11 -y
conda activate allpolsek
conda install -c conda-forge osmnx folium matplotlib networkx pandas numpy jupyterlab -y
```

## Menjalankan notebook

1. Jalankan Jupyter:

   ```powershell
   jupyter lab
   ```

2. Buka `TSP Patroli.ipynb`
3. Jalankan notebook dari awal hingga selesai (mis. **Kernel → Restart & Run All**)

Notebook akan membaca input berikut:
- `polsek_surabaya.csv`
- `titik_rawan.csv`

Kemudian akan menghasilkan output (contoh):
- `hasil_*.csv` (mis. `hasil_GA.csv`, `hasil_ACO.csv`, dst.)
- `Peta_*.html` (mis. `Peta_GA.html`, `Peta_ACO.html`, dst.)
- `summary.json` (ringkasan jarak & waktu untuk dashboard)

## Menjalankan dashboard (setelah notebook selesai)

Dashboard hanya akan menampilkan data lengkap setelah notebook selesai dijalankan, karena file `summary.json` dan `Peta_*.html` dibuat/di-update oleh notebook.

`Dashboard.html` melakukan `fetch('summary.json')`, sehingga umumnya **tidak berfungsi** apabila dibuka langsung melalui `file://`. Jalankan dashboard melalui HTTP server.

### Opsi A (disarankan): VS Code Live Server

1. Pastikan ekstensi **Live Server** terpasang di VS Code.
2. Klik kanan `Dashboard.html` → **Open with Live Server**.

### Opsi B: Python HTTP server

Jalankan server lokal:

```powershell
python -m http.server 8000
```

Lalu buka:
- `http://localhost:8000/Dashboard.html`

## Format data input

`polsek_surabaya.csv` wajib memiliki kolom:
- `polsek_id`
- `nama_polsek`
- `kecamatan`
- `wilayah`
- `latitude`
- `longitude`
- `kapasitas_mobil`

`titik_rawan.csv` wajib memiliki kolom:
- `rawan_id`
- `wilayah`
- `kecamatan`
- `polsek`
- `nama_lokasi`
- `latitude`
- `longitude`

## Catatan & troubleshooting

- Eksekusi pertama dapat memerlukan waktu lebih lama karena `osmnx.graph_from_place("Surabaya, East Java, Indonesia", network_type="drive")` akan mengunduh data jalan.
- Folder `cache/` digunakan untuk caching agar eksekusi berikutnya lebih cepat.
- Apabila instalasi `osmnx` melalui `pip` gagal (terutama pada Windows), gunakan metode Conda di atas.
- Apabila aktivasi venv diblokir oleh PowerShell, jalankan terlebih dahulu:

  ```powershell
  Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
  ```
