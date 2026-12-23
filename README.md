# Modul 11: Destruktor di Python

Folder ini berisi contoh dan latihan tentang **destruktor** dalam pemrograman berorientasi objek (OOP) menggunakan Python.

README ini ditujukan untuk pemula. Sebaiknya jalankan file satu per satu dan amati pesan yang muncul di terminal.

## Apa itu destruktor?

Destruktor adalah metode khusus bernama `__del__()` yang dapat dipanggil Python ketika sebuah objek sedang dibersihkan. Metode ini sering diperkenalkan sebagai tempat untuk melakukan pembersihan, misalnya menutup file.

Sebagai perbandingan:

- `__init__()` dipanggil ketika objek dibuat.
- `__del__()` dapat dipanggil ketika objek tidak lagi digunakan dan dibersihkan.

`del nama_objek` menghapus sebuah referensi atau nama. Itu tidak selalu berarti objek langsung dihapus saat itu juga, karena mungkin masih ada nama lain yang merujuk ke objek tersebut. Waktu pemanggilan `__del__()` juga tidak selalu dapat dipastikan, jadi jangan mengandalkannya sebagai satu-satunya cara menutup file atau koneksi.

## Isi folder

| File | Yang dipelajari |
| --- | --- |
| `KonsepDestruktor.py` | Membuat objek, lalu menghapus referensinya menggunakan `del`. |
| `DestruktorSkalaLingkup.py` | Melihat apa yang terjadi pada objek lokal ketika fungsi selesai. |
| `DestruktorSkalaLingkup2.py` | Mengembalikan objek dari fungsi agar tetap dapat digunakan di luar fungsi. |
| `LatihanDestruktor.py` | Contoh objek yang menampilkan pesan ketika dibuat dan dibersihkan. |
| `StudiKasus.py` | Mengelola file teks menggunakan sebuah kelas. |
| `TugasDestruktor.py` | Contoh lain menulis dan menutup file melalui sebuah kelas. |
| `contoh.txt` | File teks yang digunakan oleh `StudiKasus.py`. |
| `output.txt` | File teks yang digunakan oleh `TugasDestruktor.py`. |

## Menjalankan contoh

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu file, misalnya:

```powershell
python .\KonsepDestruktor.py
```

Ganti nama file sesuai contoh yang ingin dicoba. Contoh:

```powershell
python .\DestruktorSkalaLingkup.py
python .\DestruktorSkalaLingkup2.py
python .\StudiKasus.py
```

Tidak ada paket tambahan yang perlu dipasang untuk contoh-contoh ini.

## Memahami contoh pengelolaan file

`StudiKasus.py` menulis teks ke `contoh.txt`, sedangkan `TugasDestruktor.py` menulis teks ke `output.txt`. Keduanya membuka file dengan mode `"w"`, yang berarti isi lama file akan **diganti** ketika program dijalankan.

Untuk program nyata, cara yang lebih aman dan umum untuk memastikan file ditutup adalah menggunakan `with`:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Halo!")
```

File ditutup otomatis ketika blok `with` selesai, termasuk jika terjadi kesalahan. Karena itu, destruktor berguna untuk dipelajari, tetapi pengelolaan sumber daya seperti file sebaiknya menggunakan cara yang penutupannya jelas.
