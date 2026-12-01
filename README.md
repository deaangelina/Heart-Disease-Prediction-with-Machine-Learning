
# Heart Disease Prediction with Machine Learning

## Tentang Dataset

Dataset Heart Disease merupakan dataset yang berisi informasi medis pasien untuk mengidentifikasi kemungkinan adanya penyakit jantung berdasarkan karakteristik demografis serta hasil pemeriksaan kesehatan. Dataset ini terdiri atas 294 data pasien dengan 14 variabel yang mencakup usia, jenis kelamin, jenis nyeri dada, tekanan darah, kadar kolesterol, hasil elektrokardiogram, hingga diagnosis penyakit jantung. Dataset berasal dari beberapa institusi medis, seperti Cleveland Clinic Foundation dan Hungarian Institute of Cardiology. Data ini digunakan untuk mengembangkan model klasifikasi yang dapat membedakan pasien yang memiliki penyakit jantung dan pasien yang tidak memiliki penyakit jantung.

### Keterangan Variabel

- `age`: Usia pasien dalam tahun.
- `sex`: Jenis kelamin pasien (1 = laki-laki, 0 = perempuan).
- `cp`: Jenis nyeri dada yang dialami pasien, meliputi typical angina, atypical angina, non-anginal pain, dan asymptomatic.
- `trestbps`: Tekanan darah pasien saat istirahat (mm Hg).
- `chol`: Kadar kolesterol dalam darah (mg/dl).
- `fbs`: Kadar gula darah puasa (1 = lebih dari 120 mg/dl, 0 = kurang atau sama dengan 120 mg/dl).
- `restecg`: Hasil pemeriksaan elektrokardiogram saat istirahat.
- `thalach`: Detak jantung maksimum yang dicapai pasien saat tes.
- `exang`: Angina atau nyeri dada yang dipicu aktivitas fisik (1 = ya, 0 = tidak).
- `oldpeak`: Penurunan segmen ST pada hasil ECG akibat olahraga dibandingkan kondisi istirahat.
- `slope`: Kemiringan segmen ST saat puncak latihan.
- `ca`: Jumlah pembuluh darah utama yang terlihat melalui pemeriksaan fluoroskopi.
- `thal`: Hasil pemeriksaan thalassemia yang menunjukkan kondisi aliran darah.
- `num`: Diagnosis penyakit jantung sebagai variabel target (0 = tidak memiliki penyakit jantung, 1 = memiliki penyakit jantung).

## Kesimpulan

1. **Naive Bayes (NB)** menunjukkan performa terbaik berdasarkan hasil evaluasi dengan akurasi sebesar 86,44%, precision 78%, recall 86%, dan F1-score 82% pada kelas positif. Model ini memiliki recall tertinggi serta jumlah False Negative paling rendah berdasarkan confusion matrix, sehingga mampu mengidentifikasi pasien dengan penyakit jantung secara lebih baik dibandingkan model lainnya.

2. **Logistic Regression (LR)** memperoleh akurasi sebesar 84,75%, precision 80%, recall 76%, dan F1-score 78% pada kelas positif. Model ini menunjukkan performa yang relatif stabil dalam mengklasifikasikan kedua kelas, dengan nilai precision tertinggi pada kelas positif di antara model yang diuji.

3. **Random Forest (RF)** menghasilkan akurasi sebesar 83,05%, precision 79%, recall 71%, dan F1-score 75% pada kelas positif. Meskipun akurasinya berada di bawah Naive Bayes dan Logistic Regression, Random Forest memiliki kemampuan diskriminasi kelas terbaik berdasarkan ROC-AUC sebesar 0,90.

4. **Support Vector Machine (SVM)** memperoleh akurasi sebesar 79,66%, precision 71%, recall 71%, dan F1-score 71% pada kelas positif. Model ini menunjukkan performa klasifikasi yang cukup baik, tetapi kemampuan mendeteksi pasien dengan penyakit jantung masih berada di bawah Naive Bayes dan Logistic Regression. Nilai ROC-AUC yang diperoleh sebesar 0,86.

5. **Decision Tree (DT)** memperoleh akurasi sebesar 77,97%, precision 68%, recall 71%, dan F1-score 70% pada kelas positif. Model ini memiliki performa paling rendah dibandingkan empat model lainnya. Nilai ROC-AUC sebesar 0,77 juga menunjukkan kemampuan diskriminasi kelas yang relatif lebih rendah.

## Rekomendasi

Berdasarkan hasil evaluasi, **Naive Bayes direkomendasikan sebagai model utama** karena menghasilkan akurasi tertinggi sebesar 86,44%, recall kelas positif sebesar 86%, serta jumlah False Negative paling rendah. Hal ini menjadikannya pilihan yang lebih baik dalam eksperimen ini, terutama ketika kemampuan mendeteksi pasien yang memiliki penyakit jantung menjadi prioritas. Sementara itu, Random Forest dapat dipertimbangkan sebagai alternatif apabila kemampuan membedakan kelas berdasarkan ROC-AUC menjadi pertimbangan utama. Untuk pengembangan selanjutnya, optimasi hyperparameter, penggunaan dataset yang lebih besar, serta evaluasi dengan validasi silang dapat dilakukan guna meningkatkan keandalan model.
