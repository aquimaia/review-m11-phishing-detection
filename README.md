# Review Paper dan GitHub: Deteksi Email Phishing Menggunakan Machine Learning

**Nama:** Estaquio Maia Dos Reis 
**NPM:** 1052600075
**Mata kuliah:** Implementasi Kecerdasan Buatan – Pertemuan 11

1. Permasalahan
Email digunakan setiap hari untuk komunikasi dan pertukaran informasi di lingkungan kerja. Namun, tidak semua email yang terlihat resmi berasal dari pengirim yang sah. Email phishing dapat mengelabui pengguna agar memberikan informasi rahasia, seperti kata sandi atau data akun. Pemeriksaan manual terhadap seluruh pesan menjadi sulit ketika jumlah email terus meningkat.
Machine Learning dapat membantu mengenali pola pada isi pesan dan mengelompokkan email menjadi dua kategori, yaitu email sah (legitimate atau safe email) dan email phishing. Sistem ini dapat menjadi alat bantu penyaringan email sebelum pengguna mengambil keputusan.
Jenis data: teks (isi email).
2. Referensi
Aspek	Keterangan
Judul paper	Enhancing phishing email detection with stylometric features and classifier stacking
Penulis	Ilias Chanis dan Avi Arampatzis
Tahun	2025 (terbit daring 7 November 2024)
Jurnal	International Journal of Information Security, Vol. 24, Artikel 15
DOI / link paper	https://doi.org/10.1007/s10207-024-00928-7
Repositori GitHub	https://github.com/liakoyras/thesis-phishing-email-detection
3. Metode
Penelitian menggunakan supervised learning untuk mengklasifikasikan email berdasarkan label yang sudah diketahui. Peneliti memanfaatkan beberapa jenis fitur, yaitu TF-IDF untuk menghitung kepentingan kata, Word2Vec untuk merepresentasikan kata dalam bentuk vektor, dan stylometry untuk mengenali karakteristik gaya penulisan.
Notebook baseline pada repositori acuan membandingkan lima algoritma, yaitu Logistic Regression, Decision Tree, Random Forest, Gradient Boosting dan Naive Bayes. Penelitian juga menggunakan classifier stacking, yaitu penggabungan prediksi beberapa model untuk memanfaatkan informasi dari berbagai jenis fitur.
4. Alur Proses
Data: email phishing dari korpus Jose Nazario dan email sah dari Enron.
Pra-pemrosesan: membersihkan teks, melakukan lemmatization, serta menyiapkan komposisi kelas seimbang (1:1) dan tidak seimbang (1:10).
Ekstraksi fitur: mengubah isi email menjadi fitur numerik menggunakan TF-IDF dan Word2Vec, serta mengekstraksi ciri gaya penulisan.
Pemodelan: melatih dan membandingkan algoritma klasifikasi, serta menggabungkan model melalui stacking.
Evaluasi: mengukur kinerja model. Paper melaporkan F1-score 98,43% pada dataset seimbang dan 96,56% pada dataset tidak seimbang.
Alur ringkas: Dataset email → Pra-pemrosesan → Ekstraksi fitur → Pelatihan model → Klasifikasi → Evaluasi.
Angka pada bagian ini merupakan hasil yang dilaporkan dalam paper, bukan hasil eksperimen pribadi.
5. Kelebihan
Penggabungan fitur isi email dan gaya penulisan membantu model memanfaatkan lebih dari sekadar kata tertentu.
Perbandingan beberapa algoritma membantu memahami perbedaan kinerja masing-masing model.
Evaluasi pada komposisi kelas seimbang dan tidak seimbang relevan dengan kondisi ketika email phishing lebih jarang daripada email sah.
Repositori kode tersedia sehingga proses penelitian dapat dipelajari dan dicoba kembali.
6. Keterbatasan
Analisis isi email saja tidak mencakup seluruh indikator keamanan, seperti autentikasi pengirim dan reputasi domain.
Kemampuan model pada email berbahasa Tetun atau Indonesia belum dapat disimpulkan dari hasil yang tersedia.
Notebook asli membutuhkan modul Python, dataset hasil pra-pemrosesan, dan konfigurasi lingkungan yang sesuai agar eksperimen dapat dijalankan kembali.
Pola email phishing dapat berubah sehingga penerapan di lingkungan nyata membutuhkan evaluasi berkala menggunakan data baru.
7. Insight
Dari review ini, saya memahami bahwa akurasi tinggi tidak selalu berarti sistem keamanan sudah mampu mendeteksi seluruh ancaman. Email phishing yang salah diprediksi sebagai email aman dapat menimbulkan risiko bagi pengguna, sedangkan email sah yang salah diblokir dapat mengganggu pekerjaan.
Oleh karena itu, precision, recall dan F1-score perlu diperhatikan bersama dengan accuracy. Dalam lingkungan organisasi, model Machine Learning dapat digunakan sebagai lapisan tambahan untuk menyaring email mencurigakan, tetapi tidak menggantikan pemeriksaan manusia, autentikasi pengirim dan kesadaran keamanan pengguna.
8. Uji Coba di Google Colab
8.1. Pengujian notebook asli
Notebook acuan: Text Data Classification (baseline).ipynb.
Pada percobaan awal, notebook asli mengalami kendala berikut:
```text
ModuleNotFoundError: No module named 'machine_learning'
```
Modul `machine_learning` merupakan file pendukung yang diperlukan notebook. Membuka notebook saja tidak otomatis menyediakan seluruh file dalam repositori.
Upaya perbaikan dilakukan dengan menambahkan kode untuk mengunduh repositori asli, mengatur direktori kerja dan jalur import, serta menyiapkan dependensi Python. Keberhasilan training penuh pada notebook asli belum terverifikasi karena notebook juga membutuhkan file CSV hasil pra-pemrosesan.
Dokumentasi error notebook asli:
![Error modul machine_learning pada notebook asli](screenshot-error.png)
8.2. Eksperimen tambahan
Untuk memahami proses klasifikasi secara langsung, saya menjalankan notebook tambahan `M11_Eksperimen_Tambahan_Phishing.ipynb` menggunakan dataset alternatif Phishing Email Dataset.
Eksperimen ini menggunakan TF-IDF dan Logistic Regression, bukan keseluruhan metode stacking dari paper. Langkah yang dilakukan adalah:
Mengunduh dataset dan memilih kolom teks serta label email.
Membersihkan teks, menghapus data kosong, duplikat dan teks yang memiliki label bertentangan.
Membagi data menjadi 80% training dan 20% testing dengan pembagian kelas secara stratified.
Membentuk fitur TF-IDF dari data training dan melatih Logistic Regression.
Menguji model pada data testing serta menghitung metrik evaluasi dan confusion matrix.
8.3. Hasil evaluasi eksperimen tambahan
Proses training dan evaluasi berhasil dijalankan di Google Colab. Berikut hasil yang ditampilkan pada screenshot pengujian:
Metrik	Hasil
Accuracy	97,78%
Precision (kelas phishing)	98,33%
Recall (kelas phishing)	95,75%
F1-score (kelas phishing)	97,03%
Jumlah data testing	3.429 email
Confusion matrix:
Kelas aktual	Prediksi Safe Email	Prediksi Phishing Email
Safe Email	2.113	21
Phishing Email	55	1.240
Dari 3.429 email yang diuji, terdapat 3.353 prediksi benar dan 76 prediksi salah. Model berhasil mendeteksi 1.240 email phishing, tetapi masih terdapat 55 email phishing yang diprediksi sebagai email aman dan 21 email aman yang diprediksi sebagai phishing.
8.4. Analisis hasil
Hasil accuracy 97,78% menunjukkan bahwa sebagian besar email pada data uji berhasil diklasifikasikan dengan benar. Namun, recall 95,75% menunjukkan bahwa masih ada email phishing yang tidak terdeteksi. Hal ini penting karena kesalahan tersebut dapat menimbulkan risiko keamanan.
Hasil eksperimen tambahan tidak dapat dibandingkan secara langsung dengan angka dalam paper karena dataset, metode dan prosedur pengujiannya berbeda. Kinerja pada data uji ini juga belum menjamin hasil yang sama pada email baru di lingkungan kerja.
8.5. Dokumentasi hasil Google Colab
![Hasil training, evaluasi dan confusion matrix di Google Colab](screenshot-hasil.png)
9. Sumber
Chanis, I., & Arampatzis, A. (2025). Enhancing phishing email detection with stylometric features and classifier stacking. International Journal of Information Security, 24, 15. https://doi.org/10.1007/s10207-024-00928-7
Chanis, I. Repositori eksperimen phishing email detection. https://github.com/liakoyras/thesis-phishing-email-detection
Zefang Liu. Phishing Email Dataset (dataset alternatif untuk eksperimen tambahan). https://huggingface.co/datasets/zefang-liu/phishing-email-dataset
