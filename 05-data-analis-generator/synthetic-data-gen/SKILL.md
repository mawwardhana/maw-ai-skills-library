---
name: synthetic-data-gen
description: Membangun dataset simulasi terstruktur (kuesioner skala Likert, demografi responden, dan time-series) dengan parameter statistik terkontrol menggunakan Python.
---
# Standar Pembuatan Data Sintetis
1. Selalu gunakan Python (numpy/pandas/scipy) dengan `np.random.seed()` agar hasil simulasi dapat direproduksi.
2. Untuk data kuesioner (skala Likert 1-5 atau 1-7), bangkitkan skor item dari variabel laten menggunakan matriks korelasi atau factor loading target agar uji validitas (AVE/outer loading) dan reliabilitas (Cronbach Alpha/CR) realistis.
3. Sertakan variabel demografi yang proporsional dengan konteks populasi penelitian, lalu ekspor hasil ke format `.csv` atau `.xlsx`.
