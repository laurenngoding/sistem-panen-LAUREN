# Sistem Pencatatan Hasil Panen Digital
Program Python sederhana untuk menghitung total nilai hasil panen beserta potongan diskonnya.

## Cara Menjalankan Program
1. Pastikan Python sudah terpasang atau buka berkas `panen.py` di Google Colab.
2. Jalankan perintah `python panen.py` di terminal.
def input_data_panen():
    berat = float(input("Masukkan berat panen (kg): "))
    harga = float(input("Masukkan harga per kg (Rp): "))
    return berat, harga
