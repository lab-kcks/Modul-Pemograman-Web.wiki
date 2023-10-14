# REST API
REST API adalah salah satu protocol atau rules dalam menggunakan API 

## Monolith vs Microservice

![image](https://miro.medium.com/v2/resize:fit:6996/1*xu1Ge_Cew0DHdSU6ETcpLQ.png)

### Monolith 
Arsitektur monolitik/monolith adalah cara pembuatan sistem yang menempatkan semua fungsi dan fitur dalam satu aplikasi tunggal yang besar. Aplikasi ini biasanya ditulis dalam satu bahasa pemrograman, dijalankan di satu server, dan diakses melalui satu endpoint.

### Microservice
Arsitektur microservices adalah model arsitektur aplikasi yang memisahkan aplikasi menjadi beberapa komponen yang independen yang dapat di-deploy dan diubah tanpa mempengaruhi komponen lainnya. 

Jadi perbedaannya adalah :
Monolith hanya satu service yang menghandle semua program mulai dari database, bisnis logic, hingga tampilan/ui. Sedangkan Microservice terdiri banyak service dimana bisnis logic dan tampilan dijalankan dalam service berbeda dan saling berkomunikasi.

## REST

## Client service model
![image](https://global-uploads.webflow.com/6100d0111a4ed76bc1b9fd54/63540b9e33e6581b570eaa9e_client%20server%202.png)


REST memanfaatkan client-server model

- Client akan mengirim suatu request kepada server. Misalnya browser sebagai client melakukan request untuk membuka sebuah website
- Server akan bertugas untuk memproses request dari client. Misalnya mengirim website yang diminta oleh client

## Metode
Rest menggunakan http metode untuk melakukan request. Berikut adalah metode yang sering digunakan

| Metode      | Description |
| ----------- | ----------- |
| GET         | Mengambil data       |
| POST        | Menambahkan data        |
| PUT        | Merubah data        |
| DELETE        | Manghapus data        |