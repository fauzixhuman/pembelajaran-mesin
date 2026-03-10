*Praktikum Pembelajaran Mesin - Minggu 2
Eksplorasi Data Visual untuk Persiapan Model CNN (Deteksi Kerusakan Kendaraan)

*Latar Belakang & Motivasi
Repositori ini memuat hasil pengerjaan tugas Praktikum Minggu ke-2. Meskipun fokus materi minggu ini adalah Visualisasi Data dan Statistik Komparatif, saya mengambil inisiatif untuk mengimplementasikan konsep-konsep tersebut ke dalam **dataset citra (gambar)**.

Langkah ini diambil sebagai fondasi awal yang berkesinambungan untuk *final project* yang sedang saya rancang. Saat ini, saya sedang mengembangkan **Sipantau**, sebuah sistem *fleet management* berbasis CodeIgniter 4. Untuk meningkatkan efisiensi operasional, Sipantau ke depannya akan dilengkapi dengan fitur inspeksi visual otomatis berbasis *Convolutional Neural Network* (CNN) yang mampu mengklasifikasikan kondisi bodi mobil armada (Aman/Mulus vs. Rusak/Lecet) dari foto.

*Relevansi dengan Materi Praktikum Minggu 2
Sebelum model Deep Learning (CNN) dilatih, dataset gambar wajib dipahami dan dieksplorasi terlebih dahulu menggunakan teknik analisis data minggu ini:
1. **Visualisasi Keseimbangan Data:** Menggunakan *Bar Chart* atau *Pie Chart* untuk melihat distribusi jumlah sampel foto mobil "Mulus" dan "Rusak", untuk mencegah bias pada model AI nantinya.
2. **Eksplorasi Matriks Citra:** Memvisualisasikan gambar dari dataset ke dalam bentuk angka (matriks piksel) dan melihat sebaran warna RGB-nya.
3. **Statistik Deskriptif:** Mengelompokkan data berdasarkan variasi dimensi ukuran (*width/height*) gambar sebelum dilakukan penyeragaman (*resizing*).

*Target Integrasi Masa Depan (Sipantau Project)
Algoritma CNN yang dicicil perakitannya melalui mata kuliah ini nantinya akan diekspor menjadi *microservice* API (menggunakan Python). API tersebut akan dihubungkan dengan *environment* PHP/CodeIgniter 4 pada web Sipantau. Dengan begitu, petugas lapangan hanya perlu memotret mobil yang kembali ke garasi, dan sistem akan langsung memberikan status kondisi fisik kendaraan secara otomatis.
