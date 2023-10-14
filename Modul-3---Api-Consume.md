# Rest API


## Menambahkan acces
Untuk mengakses data melalui REST API, kita harus memberikan akses untuk setiap action. Jika tidak maka akan 403 Forbiden Access

Misalnya, menambah access untuk membaca data blog
```javascript
// src/collections/blog.js
...
const Blog = {
  slug : "blog",
  access : {
    read : () => true
  },
...
```


Selain itu, kita juga harus menambahkan cors config pada payload config
```javascript
// src/payload.config.ts

...
export default buildConfig({
  cors : "*",
....
```


## Contoh api consume 

Api consume bisa dilakukan melalui service lain misalnya pada vuejs atau nuxtjs