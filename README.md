# TUGAS-PRAKTIKUM-2
NAMA  :REZKI ABIMA KAMESWARA
KELAS :TI 24 A6
NIM   :312410567

PERTANYAAN DAN TUGAS

1. Lakukan eksperimen dengan mengubah dan menambah properti dan nilai pada kode CSS dengan mengacu pada CSS Cheat Sheet yang diberikan pada file terpisah dari modul ini.
JAWABAN:
1.MEMBUAT DOKUMEN HTML
<img width="1920" height="1080" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/051054cc-3ef0-4339-a7ac-a68e2d47850a" />
penjelasan : Pada tahap ini saya membuat file lab2_css_dasar.html sesuai instruksi modul. Di dalamnya saya menambahkan elemen header, nav, dan div id="intro". Selanjutnya saya menambahkan CSS Internal di bagian head untuk mengatur font, warna, dan posisi teks. Setelah disimpan dan dibuka di browser, hasilnya sesuai: judul utama tampil biru dan rata tengah, link navigasi muncul di atas, dan paragraf ditampilkan di bawah judul “Hello World”. Ini menunjukkan CSS Internal berhasil diterapkan pada HTML.
2.MENDEKLARASIKAN CSS INTERNAL
<img width="1920" height="1080" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/4bc1298a-ac02-4ae0-b996-8990b8aed9f4" />
penjelasan : Pada tahap ini saya menambahkan CSS Internal di dalam tag style pada bagian head dokumen HTML. Saya mendeklarasikan selector h1 dengan properti color: #0f189f;. Hasilnya terlihat di browser, semua teks h1 berubah warna menjadi biru tua. Ini membuktikan CSS Internal berhasil diterapkan pada elemen HTML
3.MENAMBAHKAM LINE CSS
<img width="1920" height="1080" alt="Screenshot (13)" src="https://github.com/user-attachments/assets/436e34ac-445f-4d88-b53e-d2eea7b93332" />
penjelasan : Pada tahap ini saya menambahkan Inline CSS langsung pada tag p dengan atribut style="text-align: center; color: #ccd8e4;". Tujuannya agar paragraf berwarna abu-abu muda dan teksnya rata tengah. Hasilnya di browser sesuai: teks paragraf rata tengah dan berubah warna. Hal ini menunjukkan bahwa Inline CSS memiliki prioritas paling tinggi dibanding Internal dan Eksternal CSS
4.MEMBUAT CSS EKSTERNAL DAN MENAMBAHKAN CSS SELECTOR
<img width="1920" height="1080" alt="Screenshot 2025-09-29 140548" src="https://github.com/user-attachments/assets/fdba6b42-7cb7-4b7e-a132-9633fca8c107" />
penjelasan : Pada tahap ini saya melengkapi CSS Internal dengan menambahkan pengaturan pada body, header, h1, #intro, .button, dan .btn-primary. Saya juga menambahkan Inline CSS pada tag p untuk mengatur warna teks dan perataan. Hasilnya terlihat di browser: halaman tampil lebih menarik dengan background abu muda, judul rata tengah, kotak intro dengan border melengkung, dan tombol merah “Informasi selengkapnya”. Ini menunjukkan bahwa saya berhasil menerapkan berbagai selector (Elemen, ID, Class) dan prioritas CSS (Internal dan Inline CSS).
2.APA PERBEDAAN PENDEKLARASIAN CSS ELEMENHI{...}DENGAN #INTRO H1{..}BERIKAN PENJELASANNYA!
Pendeklarasian h1 { ... } artinya aturan CSS tersebut berlaku untuk semua elemen <h1> di seluruh halaman web tanpa kecuali. Jadi setiap ada tag <h1> di mana saja, otomatis akan mengikuti style itu.
Sedangkan #intro h1 { ... } artinya aturan CSS tersebut hanya berlaku untuk elemen <h1> yang berada di dalam elemen yang punya id="intro" saja. Jadi lebih spesifik: <h1> yang di luar #intro tidak terpengaruh, hanya yang ada di dalam #intro saja yang kena style.
3. Apabila ada deklarasi CSS secara internal, lalu ditambahkan CSS eksternal dan inline CSS pada elemen yang sama. Deklarasi manakah yang akan ditampilkan pada browser? Berikan penjelasan dan contohnya!
JAWABAN:
Kalau ada deklarasi CSS internal, kemudian ditambahkan CSS eksternal, lalu juga ada inline CSS pada elemen yang sama, yang ditampilkan di browser adalah inline CSS. Kenapa? Karena inline CSS punya prioritas paling tinggi dibanding internal dan eksternal. Urutannya begini:

Eksternal CSS (paling rendah)c
Internal CSS
Inline CSS (paling tinggi) Jadi walaupun kita sudah atur warna di file eksternal atau internal, kalau di elemen HTML yang sama kita kasih atribut style="", maka style inline inilah yang akan dipakai. contoh :
<img width="1920" height="1008" alt="Screenshot 2025-09-30 011411" src="https://github.com/user-attachments/assets/d9161401-3402-4530-90d3-6d95fd0dab29" />
4. Pada sebuah elemen HTML terdapat ID dan Class, apabila masing-masing selector tersebut terdapat deklarasi CSS, maka deklarasi manakah yang akan ditampilkan pada browser? Berikan penjelasan dan contohnya! p id="paragraf-1" class="text-paragraf"

Jawaban :

Kalau satu elemen HTML punya ID dan Class sekaligus, lalu keduanya punya aturan CSS masing-masing, maka yang ditampilkan browser adalah aturan CSS dari ID. Kenapa? Karena selector ID lebih spesifik dan lebih tinggi prioritasnya dibanding Class. Urutan spesifisitasnya:

Inline CSS (paling tinggi)
ID Selector (#id)
Class Selector (.class)
Elemen Selector (paling rendah) contoh :
<img width="1920" height="1080" alt="Screenshot 2025-09-30 012222" src="https://github.com/user-attachments/assets/74ef9fc1-bc51-4b43-b76b-d233c2961589" />


