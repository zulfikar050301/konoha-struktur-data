# Konoha — Akademi Struktur Data

Simulator interaktif berbahasa Indonesia berdasarkan Materi 9 MCS101: array, singly linked list, stack, queue, binary search tree, dan graph.

## Website publik

https://konoha-struktur-data.pages.dev/

Diterbitkan di Cloudflare Pages dengan Direct Upload. File website berada di direktori `dist/`; tidak ada proses build. Pembaruan repository GitHub tidak otomatis men-deploy: unggah isi `dist/` sebagai deployment produksi baru melalui dashboard Cloudflare Pages.

## Video animasi dengan narasi

[Tonton atau unduh video MP4](Konoha-Struktur-Data-Narasi-Indonesia.mp4)

Video berdurasi sekitar 2 menit 10 detik, resolusi 720p, dengan narasi sintetis Bahasa Indonesia yang menjelaskan keenam struktur data.

## Jalankan

Buka `dist/index.html` langsung di browser, atau jalankan dari direktori proyek:

```powershell
python -m http.server 4173 --bind 127.0.0.1 --directory dist
```

Kemudian buka http://127.0.0.1:4173.

Tidak memerlukan instalasi dependensi atau proses build. Font Google bersifat opsional; tersedia font sistem cadangan. Semua simulasi berlangsung di browser. Progres percobaan arena disimpan melalui localStorage jika tersedia. Tombol reset mengembalikan data arena aktif.

## Cakupan

- Array 8 slot: sisip, hapus, akses indeks, pencarian linear.
- Singly linked list: tambah head/tail, hapus nilai/head, cari.
- Stack: push/pop/peek dengan LIFO.
- Queue: enqueue/dequeue/peek dengan FIFO.
- BST tidak seimbang: sisip dan traversal preorder/inorder/postorder.
- Graph tanpa bobot: ubah edge, directed/undirected, BFS/DFS, termasuk siklus dan self-loop.
- Tabel kompleksitas, contoh Python, dan 5 kuis studi kasus.
- Animasi dapat dijeda, dilanjutkan, atau dijalankan satu langkah.

Batas visual list/stack/queue 7 elemen dan tree 13 node untuk menjaga keterbacaan. Angka 0–999, tree memakai nilai unik. Urutan tetangga graph berdasarkan abjad. Ilustrasi SVG dibuat khusus untuk simulator penggemar Naruto. Materi dosen merupakan sumber konten, bukan instruksi pengoperasian aplikasi.
