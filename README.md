##  Anggota  Kelompok
1. Muhammad Fadil Ataullah Rifqi - 122140205
2. Muhammad Ihsan Nur Tsaqib - 122140176
3. Albi R. Suseno - 120140095

## Metrik Performa Plain34

![Train loss dll](<Screenshot 2025-09-29 081148.png>)
![alt text](<Screenshot 2025-09-29 081111.png>)
![alt text](<Screenshot 2025-09-29 081124.png>)

## Metrik Performa Plain34 + Residu (ResNet34)

![alt text](<Screenshot 2025-09-29 083101.png>)
![alt text](<Screenshot 2025-09-29 083119.png>)
![alt text](<Screenshot 2025-09-29 083139.png>)

## Analisis

Jaringan PlainNet (tanpa residual connection) biasanya menunjukkan performa yang menurun ketika kedalamannya bertambah. Hal ini terjadi karena gradien sulit diteruskan ke lapisan awal, sehingga muncul masalah vanishing maupun exploding gradient. Akibatnya, meskipun jumlah lapisan lebih banyak, hasilnya tidak selalu lebih baik dari model dangkal, bahkan bisa lebih buruk, serta proses pelatihan menjadi lebih lambat.

Sebaliknya, ResNet dengan residual connection mampu menjaga aliran informasi dan gradien melalui jalur skip connection. Fitur awal tetap terpelihara, sementara lapisan tambahan hanya perlu mempelajari perbedaan (residual). Dampaknya, ResNet dapat dilatih hingga ratusan lapisan tanpa kehilangan stabilitas, lebih cepat mencapai konvergensi, dan biasanya memberikan akurasi yang lebih tinggi dibandingkan PlainNet dengan ukuran serupa.

Pada percobaan val accuracy dengan model Plain34 tanpa residu memiliki val accuracy lebih kecil dibanding dengan yang menggunakan model Plain34 yang memiliki residu

## Konfigurasi Hyperparameter Untuk Kedua Training

### Untuk Plain34

| Parameter      | Nilai                                                   |
| -------------- | ------------------------------------------------------- |
| Epoch          | 50                                                      |
| Batch Size     | 32                                                      |
| Device         | cuda (fallback cpu)                                     |
| Optimizer      | Adam                                                    |
| Initial LR     | 1e-3                                                    |
| Weight Decay   | 1e-4                                                    |
| Loss           | CrossEntropy (label smoothing 0.1)                      |
| Scheduler      | ReduceLROnPlateau (factor 0.5, patience 5, min_lr 1e-7) |
| Early Stopping | patience 10                                             |
| Checkpointing  | tiap 5 epoch + best model                               |

### Untuk Plain34 dengan residu connection

| Parameter      | Nilai                                                   |
| -------------- | ------------------------------------------------------- |
| Epoch          | 20                                                      |
| Batch Size     | 32                                                      |
| Device         | cuda (fallback cpu)                                     |
| Optimizer      | Adam                                                    |
| Initial LR     | 1e-3                                                    |
| Weight Decay   | 1e-4                                                    |
| Loss           | CrossEntropy (label smoothing 0.1)                      |
| Scheduler      | ReduceLROnPlateau (factor 0.5, patience 5, min_lr 1e-7) |
| Early Stopping | patience 10                                             |
| Checkpointing  | tiap 5 epoch + best model                               |

## Lampiran

https://colab.research.google.com/drive/1H5G7CKtfHBtm2kpiJRCjADw7mDNirFxG?usp=sharing
