<h1>🏞️ Submission Project – Intel Image Classification</h1>

<hr>

<h2>👤 Identitas</h2>

<ul>
  <li><b>Nama:</b> Najla Putri Kaliandra Sabilillah</li>
  <li><b>Email:</b> najlakaliandra@gmail.com</li>
  <li><b>ID Dicoding:</b> najla_sabilillah</li>
</ul>

<hr>

<h2>📌 Deskripsi Proyek</h2>

<p>
Proyek ini merupakan implementasi klasifikasi citra menggunakan 
<b>Convolutional Neural Network (CNN)</b> pada dataset 
<b>Intel Image Classification</b> dari Kaggle.
</p>

<p>
Tujuan proyek ini adalah membangun model CNN dengan arsitektur 
<b>Sequential</b> yang mampu membedakan gambar berdasarkan kategori scene:
</p>

<ul>
  <li>🏢 Bangunan</li>
  <li>🌲 Hutan</li>
  <li>⛰️ Gunung</li>
  <li>🌊 Laut</li>
  <li>🛣️ Jalan</li>
  <li>❄️ Esalju</li>
</ul>

<hr>

<h2>📂 Dataset</h2>

<ul>
  <li><b>Sumber:</b> 
    <a href="https://www.kaggle.com/datasets/puneet6060/intel-image-classification">
    Intel Image Classification (Kaggle - puneet6060)
    </a>
  </li>
  <li><b>Jumlah gambar:</b> ±25.000 gambar</li>
  <li><b>Jumlah kelas:</b> 6 kelas (buildings, forest, glacier, mountain, sea, street)</li>
</ul>

<h3>📊 Pembagian Data</h3>

<ul>
  <li>Train: 80%</li>
  <li>Validation: 10%</li>
  <li>Test: 10%</li>
</ul>

<p>
Dataset digunakan dalam kondisi <b>asli tanpa preprocessing manual</b>.
</p>

<p>
Satu-satunya preprocessing yang dilakukan adalah 
<b>resize otomatis</b> ke <code>(224,224)</code> agar seragam sesuai input model CNN.
</p>

<hr>

<h2>🧠 Arsitektur Model</h2>

<p>
Model dibangun menggunakan <b>Keras Sequential API</b> dengan struktur:
</p>

<ul>
  <li>4 Blok Convolution (Conv2D + BatchNormalization + ReLU + MaxPooling)</li>
  <li>Fully Connected Layer (128 → 256 neuron, ReLU + Dropout 0.5)</li>
  <li>Output Layer: Softmax dengan 6 neuron</li>
</ul>

<h3>⚙️ Konfigurasi Training</h3>

<ul>
  <li><b>Optimizer:</b> Adam (lr = 1e-4)</li>
  <li><b>Loss Function:</b> Categorical Crossentropy</li>
  <li><b>Callbacks:</b> EarlyStopping, ModelCheckpoint, ReduceLROnPlateau</li>
</ul>

<hr>

<h2>🚀 Training Strategy</h2>

<h3>🟢 Stage 1 – Warm-up</h3>
<ul>
  <li>Training awal selama 15 epoch</li>
  <li>Menstabilkan proses feature extraction</li>
</ul>

<h3>🔵 Stage 2 – Fine-Tuning</h3>
<ul>
  <li>Training lanjutan selama 40 epoch</li>
  <li>Menggunakan learning rate kecil untuk meningkatkan generalisasi</li>
</ul>

<h3>⚖️ Class Weight</h3>
<p>Digunakan untuk mengatasi ketidakseimbangan jumlah data antar kelas.</p>

<h3>🔄 Data Augmentation</h3>
<ul>
  <li>Horizontal Flip</li>
  <li>Rotation</li>
  <li>Zoom</li>
  <li>Translasi</li>
  <li>Kontras</li>
  <li>Brightness</li>
</ul>

<hr>

<h2>📊 Hasil Evaluasi</h2>

<ul>
  <li><b>Train Accuracy:</b> 89.29%</li>
  <li><b>Test Accuracy:</b> 86.40%</li>
  <li>Classification Report (Precision, Recall, F1-Score per kelas)</li>
  <li>Visualisasi grafik Accuracy & Loss selama training</li>
</ul>

<p>
Model berhasil mencapai target submission Dicoding yaitu 
<b>akurasi ≥85%</b> pada train dan test set. 🎯
</p>

<hr>

<h2>📦 Export Model</h2>

<p>
Model disimpan dalam beberapa format untuk fleksibilitas deployment:
</p>

<pre>
submission/
│
├── model.keras
├── saved_model/
├── tflite/model.tflite
└── tfjs_model/
</pre>

<ul>
  <li>Native Keras (.keras)</li>
  <li>TensorFlow SavedModel</li>
  <li>TensorFlow Lite (.tflite)</li>
  <li>TensorFlow.js (Web Deployment)</li>
</ul>

<hr>

<h2>🔍 Inference</h2>

<ul>
  <li>Random sample dari test set → membandingkan prediksi dan label asli</li>
  <li>Upload gambar manual → menghasilkan prediksi kelas + skor probabilitas</li>
</ul>

<p>
Inference dilakukan menggunakan model SavedModel yang dimuat melalui TensorFlow layer.
</p>

<hr>

<h2>🛠 Tech Stack</h2>

<ul>
  <li>🐍 Python</li>
  <li>🤖 TensorFlow</li>
  <li>🧠 Keras</li>
  <li>📊 NumPy</li>
  <li>🐼 Pandas</li>
  <li>📈 Matplotlib</li>
  <li>🧮 Scikit-learn</li>
  <li>📱 TensorFlow Lite</li>
  <li>🌐 TensorFlow.js</li>
</ul>
