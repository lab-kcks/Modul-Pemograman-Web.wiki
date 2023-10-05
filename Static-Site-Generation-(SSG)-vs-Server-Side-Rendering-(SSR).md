# Static Site Generation (SSG) vs Server Side Rendering (SSR)

Selain dari pengaturan Aplikasi Satu Halaman (Single Page App atau SPA) yang dasar, terdapat pendekatan-pendekatan utama lainnya untuk memulai proyek web modern. Mereka memberikan manfaat seperti SEO dan kecepatan situs web.

Dalam artikel ini, kita akan membahas pro dan kontra dari Server Side Rendering (SSR), Static Site Generation (SSG), dan mode hibrida yang disebut Incremental Static Generation (ISG).

![ssgVSssr](https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F1.1653598181191.jpg?alt=media&token=00533dd5-1bfc-4fb4-9bae-ea1aefce13d9)

## Server Side Rendering (SSR)
Pertama kita perhatikan dulu SSR
Saat client membuat request ke server:

![ssr](https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F2.1653598181192.jpg?alt=media&token=2292624f-73ae-4b65-bf33-e8e16f86e30c)

SSR akan me-render page yang di request secara real time di server:

![ssr2](https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F3.1653598187015.jpg?alt=media&token=1ab6a06a-7810-4658-b7b5-d1236561b89f)

Setelah di render di server, pages akan di kirim balik ke client:

![ssr3](https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F4.1653598189481.jpg?alt=media&token=328e2432-8aea-4561-b959-218db18cfd09)

Because the page is rendered in real time, it will always be up to date.

## Static Site Generation (SSG)

Berbeda dengan SSR, SSG merender semua halaman situs web Anda pada saat pembangunan (yaitu saat sebelum situs web Anda diterbitkan).

![ssg1](https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F5.1653598191999.jpg?alt=media&token=34f0aa3e-82e9-47e5-93bb-5b3c683ea064)

Ketika client request:

![ssg2](https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F6.1653598194397.jpg?alt=media&token=bd4394cb-c62c-4d44-b017-cf5543049ff4)

Tidak ada rendering yang dibutuhkan secara real-time, jadi hanya perlu mengirimkan halaman yang tepat:

![ssg3](https://firebasestorage.googleapis.com/v0/b/vue-mastery.appspot.com/o/flamelink%2Fmedia%2F7.1653598197348.jpg?alt=media&token=73a556e1-57f0-42c6-b473-5f4744cca697)

Semua proses rendering sudah ditangani pada saat pembangunan, sehingga lebih cepat dalam responsnya.

# SSR or SSG, which one to choose?


Kita dapat melihat bahwa SSR berkaitan dengan menjaga agar informasi tetap terkini, sedangkan SSG berkaitan dengan meningkatkan kecepatan respons (dan lebih fleksibel dalam mencari layanan hosting karena hanya berupa kumpulan file statis).

Jadi, tergantung pada kasus penggunaan Anda, jika data situs web Anda selalu berubah, dan Anda memerlukan konten yang selalu terkini, sebaiknya Anda menggunakan SSR. Tetapi jika kecepatan respons dan fleksibilitas hosting lebih penting bagi Anda, pertimbangkan untuk menggunakan SSG.

Selain itu, kecepatan pembangunan juga menjadi faktor penting jika Anda memiliki situs web dengan ribuan halaman. SSG lebih lambat dalam melakukan pembangunan karena semua halaman harus dirender pada saat pembangunan.

Seperti yang dapat Anda lihat, kedua pendekatan ini memiliki kelemahan masing-masing. Bagaimana jika Anda hanya membutuhkan situs web Anda selalu terkini dengan kecepatan respons dan kecepatan pembangunan yang cepat?

Itulah yang dihadirkan oleh Incremental Static Generation.