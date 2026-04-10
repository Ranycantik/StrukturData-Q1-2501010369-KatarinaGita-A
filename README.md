# StrukturData-Q1-2501010369-KatarinaGita-A
**Nama:** katarina gita candranurani
**NIm:** 2501010369
**Kelas:** A

## 1.Karateristik memori dan akses data
Array cepat (O(1)) karena elemen disimpan bersebelahan sehingga alamat elemen dapat dihitung langsung secara matematis.
Singly Linked List lebih lambat (O(n)) karena elemen tersebar di memori dan harus diakses secara berurutan melalui pointer.
## 2.Analisis Efisiensi Operasi Manipulasi
Linked List lebih diunggulkan ketika program sering melakukan penyisipan dan penghapusan data di tengah atau awal struktur data, terutama jika posisi node sudah diketahui.
## 3.Konsep Doubly Linked List
Node pada Doubly Linked List terdiri dari tiga bagian utama, yaitu pointer ke node sebelumnya (prev), data, dan pointer ke node berikutnya (next). Struktur ini berbeda dengan Singly Linked List yang hanya memiliki satu pointer next.
Adanya pointer tambahan prev membuat penggunaan memori pada Doubly Linked List menjadi lebih besar, karena setiap node harus menyimpan dua alamat memori sekaligus, yaitu alamat node sebelumnya dan node berikutnya. Secara kompleksitas ruang tetap O(n), tetapi kebutuhan memorinya lebih banyak dibandingkan Singly Linked List.
## 4.makanisme circukar linked listCircular Linked List
makanisme circukar linked listCircular Linked List berbeda dari Linked List biasa pada bagian node terakhir. Pada Linked List biasa, node terakhir memiliki pointer next = NULL, yang menandakan akhir dari list. Sedangkan pada Circular Linked List, pointer next pada node terakhir akan kembali menunjuk ke node pertama (head) sehingga membentuk struktur melingkar.
## 5. array dinamis
saat kapasitas Python list penuh, sistem akan mengalokasikan memori baru yang lebih besar, menyalin seluruh elemen lama, lalu menambahkan elemen baru. Mekanisme ini membuat list dapat bertambah ukuran secara otomatis tanpa perlu ditentukan sejak awal. Meskipun proses resize sesekali membutuhkan waktu O(n), secara rata-rata operasi append tetap efisien dengan kompleksitas O(1) amortized.
