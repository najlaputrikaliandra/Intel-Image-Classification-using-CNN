# Submission Project - Intel Image Classification



##### Identitas

* **Nama:** Najla Putri Kaliandra Sabilillah
* **Email:** najlakaliandra@gmail.com
* **ID Dicoding:** najla\_sabilillah



#### **----------------------------------------------------------------------------**



##### Deskripsi Proyek

Proyek ini merupakan implementasi klasifikasi citra menggunakan **Convolutional Neural Network (CNN)** pada dataset **Intel Image Classification** dari Kaggle.

Tujuan proyek ini adalah membangun model CNN dengan arsitektur **Sequential** yang mampu membedakan gambar berdasarkan kategori scene (bangunan, hutan, gunung, laut, jalan, esalju).



#### **----------------------------------------------------------------------------**



##### Dataset

* **Sumber:** \[Intel Image Classification (Kaggle - puneet6060)] (https://www.kaggle.com/datasets/puneet6060/intel-image-classification)
* **Jumlah gambar:** ±25.000 gambar
* **Jumlah kelas:** 6 kelas (`buildings, forest, glacier, mountain, sea, street`)
* **Pembagian data:**

   - Train: 80%

   - Validation: 10%

   - Test: 10%



Dataset digunakan dalam kondisi **asli tanpa preprocessing manual**.

Satu-satunya preprocessing yang dilakukan adalah **resize otomatis** ke `(224,224)` agar seragam sesuai input model CNN.



#### **----------------------------------------------------------------------------**



##### Arsitektur Model

Model dibangun menggunakan **Keras Sequential API** dengan lapisan utama:

* Conv2D + BatchNormalization + ReLU + MaxPooling (4 blok)
* Fully Connected Layer (128 → 256 neuron, ReLU + Dropout 0.5)
* Output Layer: Softmax dengan 6 neuron (sesuai jumlah kelas)



Optimizer: **Adam (lr=1e-4)**

Loss Function: **Categorical Crossentropy**

Callbacks: **EarlyStopping, ModelCheckpoint, ReduceLROnPlateau**



#### **----------------------------------------------------------------------------**



##### Training Strategy

1\. **Stage 1 (Warm-up):** Training awal selama 15 epoch.

2\. **Stage 2 (Fine-tuning):** Training lanjutan selama 40 epoch dengan learning rate kecil.

3\. **Class Weight:** Ditambahkan untuk mengatasi ketidakseimbangan jumlah data antar kelas.

4\. **Augmentasi:**

   - Ringan (flip, rotation, zoom kecil, translasi, kontras)

   - Penuh (flip, rotation lebih besar, zoom, translasi, kontras, brightness)



#### **----------------------------------------------------------------------------**



##### Hasil Evaluasi

* **Train Accuracy:** 89.29%
* **Test Accuracy:** 86.40%
* **Classification Report:** Tersedia (precision, recall, F1 per kelas)
* **Plot:** Grafik akurasi dan loss selama training



Model mampu mencapai target submission Dicoding yaitu akurasi **≥85% pada train \& test set**.



#### **----------------------------------------------------------------------------**



##### Export Model

Model disimpan dalam beberapa format agar fleksibel digunakan:

1\. **Native Keras (.keras)**

2\. **SavedModel** (untuk TensorFlow Serving / TFLite)

3\. **TFLite (.tflite)** → dioptimalkan untuk perangkat mobile

4\. **TFJS** → untuk penggunaan di browser (jika converter tersedia)



#### **----------------------------------------------------------------------------**



##### Inference

Tersedia dua opsi inference:

1\. **Random sample dari test set** → menampilkan prediksi model dibanding label asli.

2\. **Upload gambar manual** → pengguna dapat mengupload file gambar dan mendapatkan hasil prediksi (class + skor probabilitas).



#### **----------------------------------------------------------------------------**



##### Cara Menjalankan Notebook

Cara run:

1\. **Gunakan GPU T4 di Google Colab** agar proses training lebih cepat dan stabil.

2\. Jalankan semua cell dari **awal hingga akhir** secara berurutan di notebook ini.

3\. Model akan otomatis disimpan di folder `./submission` dalam berbagai format (SavedModel, Keras, TFLite, TFJS).

4\. Gunakan cell **Inference (Cell 16)** untuk mencoba prediksi gambar baru (bisa random dari test set atau upload manual).

