# Simple Flutter Shopping App
Project ini merupakan aplikasi belanja sederhana yang dikembangkan menggunakan Flutter. Aplikasi berfokus pada dua fitur utama, yaitu tampilan daftar produk dan pengelolaan keranjang belanja dengan perhitungan harga otomatis.

## Gambaran Umum
Aplikasi memungkinkan pengguna untuk melihat beberapa produk elektronik, menambahkan produk ke keranjang, serta mengatur jumlah pembelian. Sistem akan menghitung total harga berdasarkan item yang dipilih secara dinamis.

## Halaman Daftar Produk
Halaman utama aplikasi menampilkan seluruh produk dalam bentuk grid. Setiap produk ditampilkan menggunakan komponen Card agar tampilan lebih terstruktur dan rapi.

<img width="634" height="1280" alt="image" src="https://github.com/user-attachments/assets/d7cce186-86d9-450b-ba77-bc69ba83aac9" />

Setiap item produk memuat:

Gambar produk
- Nama produk
- Harga dalam mata uang Rupiah
- Tombol Add untuk memasukkan produk ke keranjang
- Pada bagian atas layar terdapat icon keranjang yang menampilkan jumlah total item yang telah ditambahkan. Nilai tersebut akan berubah secara otomatis setiap kali pengguna menambahkan produk.

Produk yang tersedia dalam aplikasi:
- Laptop Gaming – Rp 15.000.000
- Smartphone Pro – Rp 8.000.000
- Wireless Headphones – Rp 1.500.000
- Smart Watch – Rp 3.000.000
- Camera DSLR – Rp 12.000.000
- Tablet Pro – Rp 7.000.000

Sistem akan langsung menyimpan produk yang dipilih ke dalam state keranjang tanpa perlu berpindah halaman.

## Halaman Keranjang Belanja
Halaman ini berfungsi untuk menampilkan seluruh produk yang sudah dipilih oleh pengguna.

<img width="634" height="1280" alt="image" src="https://github.com/user-attachments/assets/0235875c-43cb-4559-ac2e-28e13be1ad4c" />

Pada setiap item di dalam keranjang tersedia:

- Informasi gambar, nama, dan harga produk
- Tombol untuk menambah jumlah pembelian
- Tombol untuk mengurangi jumlah pembelian
- Tombol hapus untuk menghapus produk dari daftar
- Aplikasi secara otomatis menghitung:
- Subtotal masing-masing produk berdasarkan jumlah
- Total keseluruhan belanja yang ditampilkan di bagian bawah layar
- Setiap perubahan jumlah item akan langsung memperbarui total harga secara real-time. Jika produk dihapus, total juga akan menyesuaikan secara otomatis.
