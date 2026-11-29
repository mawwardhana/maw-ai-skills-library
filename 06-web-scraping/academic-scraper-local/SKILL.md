---
name: academic-scraper-local
description: Standar pembuatan skrip Python dan Google Colab untuk ekstraksi metadata jurnal ilmiah dengan perlindungan anti-blokir.
---
# Standar Perancangan Web Scraper Akademik
1. Selalu rancang skrip modular dalam Python (`requests`, `BeautifulSoup`, atau `playwright`) yang siap dijalankan di lingkungan lokal Windows maupun Google Colab.
2. Wajib menyertakan rotasi `User-Agent`, penanganan HTTP error (`try-except` dengan exponential backoff), dan jeda acak (`time.sleep(random.uniform(2, 5))`) agar tidak membebani server repositori tujuan.
3. Simpan hasil ekstraksi secara bertahap (checkpointing) ke CSV/Excel agar data tidak hilang jika koneksi terputus di tengah jalan.
