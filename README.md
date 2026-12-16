# Review Paper dan GitHub: Deteksi Email Phishing Menggunakan Machine Learning

**Nama:** Estaquio Maia Dos Reis 
**NPM:** 1052600075
**Mata kuliah:** Implementasi Kecerdasan Buatan – Pertemuan 11

\---

## 1\. Permasalahan

Email merupakan salah satu sarana komunikasi dalam organisasi. Namun, pesan yang tampak resmi belum tentu berasal dari pihak yang sah. Email phishing dapat membujuk pengguna untuk menyerahkan informasi rahasia. Pemeriksaan manual terhadap setiap pesan juga tidak efisien apabila jumlah email sangat banyak. Machine learning dapat digunakan sebagai alat bantu untuk mengelompokkan pesan menjadi phishing atau email yang sah.

**Jenis data:** teks pada isi email.

## 2\. Referensi

|Aspek|Keterangan|
|-|-|
|Judul paper|Enhancing phishing email detection with stylometric features and classifier stacking|
|Penulis|Ilias Chanis dan Avi Arampatzis|
|Tahun|2025 (terbit daring 7 November 2024)|
|Jurnal|International Journal of Information Security, Vol. 24, Artikel 15|
|DOI|https://doi.org/10.1007/s10207-024-00928-7|
|Repositori GitHub|https://github.com/liakoyras/thesis-phishing-email-detection|

## 3\. Metode

Penelitian menggunakan klasifikasi terawasi. Representasi isi pesan dibuat menggunakan TF-IDF dan Word2Vec. TF-IDF menilai kepentingan kata dalam dokumen, sedangkan Word2Vec merepresentasikan kata sebagai vektor. Peneliti juga mempertimbangkan karakteristik gaya penulisan (stylometry), misalnya penggunaan tanda baca. Prediksi dari beberapa model kemudian digabungkan melalui classifier stacking agar informasi isi dan gaya bahasa dapat saling melengkapi.

## 4\. Alur Proses

1. **Data:** email phishing dari korpus Jose Nazario dan email sah dari Enron.
2. **Pra-pemrosesan:** menghapus baris kosong, menyiapkan dua komposisi kelas (1:1 dan 1:10), serta melakukan lemmatization untuk fitur teks.
3. **Ekstraksi fitur:** membentuk representasi numerik TF-IDF dan Word2Vec serta fitur gaya penulisan.
4. **Pemodelan:** melatih model klasifikasi dengan masing-masing jenis fitur dan mengombinasikannya menggunakan stacking.
5. **Evaluasi:** paper melaporkan F1-score 0,9843 pada data seimbang dan 0,9656 pada data tidak seimbang. Angka tersebut merupakan hasil penelitian penulis, bukan hasil uji coba pribadi.

## 5\. Kelebihan

* Menggabungkan informasi isi dan gaya bahasa sehingga klasifikasi tidak hanya bergantung pada kata tertentu.
* Menguji data dengan distribusi kelas yang berbeda, termasuk situasi ketika email phishing lebih sedikit daripada email sah.
* Kode eksperimen tersedia dalam notebook sehingga alur penelitian dapat dipelajari kembali.

## 6\. Keterbatasan

* Pendekatan berfokus pada isi email, sehingga informasi tambahan seperti autentikasi pengirim atau reputasi domain tidak dianalisis dalam pendekatan ini.
* Menurut analisis saya, penerapan pada bahasa Tetun atau Indonesia membutuhkan data dan pengujian tambahan; kinerja pada bahasa tersebut belum dapat disimpulkan dari hasil yang tersedia.
* Reproduksi eksperimen memerlukan beberapa notebook, dataset eksternal, dependensi dan konfigurasi jalur file.

## 7\. Insight

\[Sesuaikan bagian ini dengan pemahaman Anda sendiri.] Saya melihat bahwa model keamanan informasi tidak seharusnya dinilai hanya dari akurasi. Email phishing yang tidak terdeteksi dapat menimbulkan risiko, sedangkan email sah yang salah diklasifikasikan dapat menghambat pekerjaan. F1-score membantu mempertimbangkan precision dan recall. Untuk penerapan di organisasi, sistem seperti ini dapat menjadi alat bantu penyaringan, bukan pengganti seluruh kontrol keamanan dan pemeriksaan manusia.

## 8\. Uji Coba di Google Colab

**Notebook:** [Text Data Classification (baseline).ipynb](https://colab.research.google.com/github/liakoyras/thesis-phishing-email-detection/blob/main/Text%20Data%20Classification%20%28baseline%29.ipynb)

**Status:** Belum diuji. Isi setelah menjalankan notebook sendiri.

**Hasil atau pesan error:** \[Tuliskan hasil yang benar-benar muncul.]  
**Upaya perbaikan:** \[Tuliskan langkah yang benar-benar dicoba, jika terjadi error.]  
**Screenshot:** \[Unggah screenshot hasil atau error pada bagian ini.]

## 9\. Sumber

1. Chanis, I., \& Arampatzis, A. (2025). Enhancing phishing email detection with stylometric features and classifier stacking. *International Journal of Information Security*, 24, 15. https://doi.org/10.1007/s10207-024-00928-7
2. Chanis, I. Repositori eksperimen phishing-email-detection. https://github.com/liakoyras/thesis-phishing-email-detection

\---

Catatan penyusunan: Draf ini berdasarkan abstrak/pratinjau penerbit dan dokumentasi repositori. Lengkapi dengan pembacaan paper melalui akses kampus bila tersedia, pengujian pribadi dan bahasa sendiri sebelum dikumpulkan.

