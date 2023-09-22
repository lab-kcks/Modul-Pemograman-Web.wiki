# Vue Router
## Basic Router
Vue Router digunakan untuk mengelola rute atau navigasi dalam aplikasi web Vue.js. Pada _basic router_ terdapat dua dasar router yang digunakan yaitu _router link_ dan _router view_.

### Router Link
Router Link adalah komponen yang digunakan untuk membuat tautan (link) antara halaman-halaman dalam aplikasi Anda yang terkait dengan rute-rute Vue. Ini menggantikan penggunaan `<a>` tag dan memastikan bahwa perpindahan antarhalaman dalam aplikasi Vue adalah perpindahan yang mulus tanpa perlu memuat ulang halaman.

### Router View
Router view adalah sebuah komponen di Vue.js yang digunakan untuk menampilkan komponen atau template yang sesuai dengan `route` saat ini. Router view merupakan komponen bawaan di Vue Router, yang merupakan plugin untuk Vue.js yang menyediakan kemampuan routing ke aplikasi. Router view dapat ditempatkan di mana saja dalam aplikasi untuk menyesuaikan dengan tata letak.

Contoh :

src/App.vue

```html
<template>
    <nav>
        <RouterLink to="/">Home</RouterLink> // router link
        <RouterLink to="/product-list">Product List</RouterLink> //router link
    </nav>
    <RouterView /> // router view
</template>
```
src/router/index.js
```js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      name: 'home',
      component: HomeView
    },
    {
      path: '/product-list',
      name: 'product-list',
      component: ProductListView
    }
  ]
})

export default router
```
src/views/HomeView.vue
```html
<template>
 <h1>Home Page</h1>
 ...
</template>
```
src/views/ProductListView.vue
```html
<template>
 <h1>Product List Page</h1>
 ...
</template>
```

## Dynamic Route
Dynamic route adalah fitur di Vue Router yang memungkinkan kita untuk membuat rute dinamis dengan parameter yang dapat diubah-ubah. Dengan menggunakan fitur ini, kita dapat membuat rute yang sama untuk beberapa komponen dengan parameter yang berbeda-beda. Contohnya, kita dapat membuat rute `/product/:id` yang akan menampilkan komponen `Product` dengan parameter id yang berbeda-beda.


src/views/ProductListView.vue
```html
<template>
    <h1>Product List Page</h1>
    <ul>
        <li>
        <RouterLink to="/product/1">Computer</RouterLink>
        </li>
        <li>
        <RouterLink to="/product/2">Laptop</RouterLink>
        </li>
    </ul>
</template>
```

src/router/index.js
```js
import ProductView from '../views/ProductView.vue'
...
  {
     path: '/product/:id',
     name: 'product',
     component: ProductView
   }
..
```
Sebuah parameter (param) ditandai dengan titik dua ":".

src/views/ProductView
```html
<template>
    <h1> Product ID : {{ $route.params.id }}</h1>
</template>
```
Ketika sebuah rute cocok, nilai dari param tersebut akan diakses melalui this.$route.params dalam setiap komponen. Oleh karena itu, dapat ditampilkan ID produk dengan memperbarui tampilan ProductView yang ID nya diambil dari ProductListView.

### Catch all / 404 Not found Route
Catch all / 404 Not found Route pada Vue adalah sebuah route yang digunakan untuk menangani permintaan untuk halaman atau route yang tidak ada. Ketika pengguna mengakses halaman yang tidak ada, maka route catch all atau 404 not found akan dipicu, dan halaman 404 khusus atau komponen akan ditampilkan untuk menunjukkan bahwa konten yang diminta tidak dapat ditemukan. 

src/router/index.js
```js
...
{
   path: '/:catchAll(.*)', // atau `:pathMatch(.*)*`
   name: 'NotFound',
   component : NotFound
},
...
```
src/views/NotFound.vue
```html
<template>
  <div>
    <h2>404</h2>
    <h3>Page Not Found </h3>
  </div>
</template>
```
## Nested Route
Nested Route adalah fitur di Vue Router yang memungkinkan kita untuk menentukan rute yang bersarang di dalam _route_ lainnya. Dengan menggunakan Nested Route, kita dapat membuat tata letak yang kompleks dengan komponen yang terkait secara hierarkis. 

Dalam Vue Router, kita dapat menentukan _route_ yang bersarang di dalam rute lainnya dengan menggunakan properti `children` pada objek _route_. Nested Route dapat memiliki komponen atau template sendiri, dan mereka akan ditampilkan di dalam `RouterView` yang sesuai dengan _route_ yang sedang aktif.

Contoh _structure of nested components_ :
```
/user/johnny/profile                     /user/johnny/posts
+------------------+                  +-----------------+
| User             |                  | User            |
| +--------------+ |                  | +-------------+ |
| | Profile      | |  +------------>  | | Posts       | |
| |              | |                  | |             | |
| +--------------+ |                  | +-------------+ |
+------------------+                  +-----------------+
```
Contoh implementasi Nested Route :

Di bawah ini contoh dari `js` dari router, untuk membuat route menjadi _nested_ digunakan properti `children`.
src/router/index.js
```js
...
   {
      path: '/product/:id',
      name: 'product',
      component: ProductView,
      children: [
        {
          path: 'reviews',
          component: ProductReviews
        },
        {
          path: 'variations',
          component: ProductVariations
        }
      ]
    }
...
```
Selanjutnya, untuk implementasi dari Nested Routed pada template dapat dilihat di `ProductView.vue`

src/views/ProductView.vue
```html
<template>
  <div>
    <h1>{{ product.name }}</h1>
    <router-link :to="`/product/${product.id}/reviews`">Lihat Ulasan</router-link>
    <br>
    <router-link :to="`/product/${product.id}/variations`">Lihat variasi</router-link>
    <router-view></router-view>
  </div>
</template>

<script>
export default {
  data() {
    return {
      product: {},
       products: [
        { id: 1, name: "Computer" },
        { id: 2, name: "Laptop" },
      ]
    };
  },
  created() {
    const id = parseInt(this.$route.params.id)
    this.product = this.products.find(product => product.id === id)
  }
};
</script>
```
Dapat dilihat pada template, untuk menampilkan template pada Nested Routed perlu digunakan `RouterView`.

Dan dibawah ini adalah `RouterLink` yang mengimplementasi Nested Route dari ProductView : 

src/components/ProductReviews
```html
<template>
  <div>
    <h2>Ulasan Produk</h2>
  </div>
</template>
```

src/components/ProductVariations
```html
<template>
  <div>
    <h2>Variasi</h2>
  </div>
</template>
```
## Programmatic Navigation
### Navigate
Untuk melakukan navigasi menuju URL yang berbeda, maka digunakan `router-push`. Metode ini melakukan _push_  ke entri baru menuju _history stack_, sehingga ketika user melakukan klik  _button_ itu akan diarahkan kembali ke URL sebelumnya.  

Ini adalah metode yang dipanggil secara internal ketika mengklik `<router-link>`, jadi ketika mengklik `<router-link :to="..">` itu sama dengan menggunakan `router.push(..)`.

Contoh : 
`router.push('/users/eduardo')`

### Replace
Metode ini seperti `router.push`, yang berbeda adalah metode ini menavigasi tanpa melakukan _push_ ke entri baru. Seperti nama `replace`, mengganti entri saat ini`router.replace(...)`.

Contoh :
`@click="$router.replace('/')`

### Traverse history
Metode ini menggunakan _single integer_ sebagai parameter yang mengindikasikan seberapa banyak _steps_ untuk ke halaman selanjutnya atau kembali ke halaman sebelumnya.

Contoh : 

` router.go(1) // satu langkah ke halaman selanjutnya`

` router.go(-1) // satu langkah ke halaman sebelumnya`

## Named Routes
Named routes pada Vue adalah cara untuk memberi nama pada route yang telah didefinisikan. Dengan menggunakan named routes, kita dapat menghindari penggunaan URL yang terhardcode dan membuat pengkodean lebih aman dengan mencegah kesalahan pengetikan pada URL. 

src/router/index.js
```js
...
{
   path: '/',
   name: 'home',
   component: HomeView
},
...
```
src/App.vue
```html
<template>
    <nav>
        <RouterLink :to="{ name: 'home' }">Home</RouterLink> 
        <RouterLink to="/product-list">Product List</RouterLink> 
    </nav>
    <RouterView />
</template>
```

## Named Views 
Named view pada Vue Router digunakan untuk menampilkan beberapa tampilan secara bersamaan, bukan dengan cara meletakkan satu tampilan di dalam tampilan lainnya (nesting). Misalnya, kita ingin membuat tata letak dengan tampilan sidebar dan tampilan utama yang berbeda, namun tetap ditampilkan dalam satu halaman. Dalam konteks ini, kita dapat menggunakan named view untuk mencapai tujuan tersebut.

Sebuah _view_ dirender dengan menggunakan _component_, oleh karena itu beberapa _view_ memerlukan beberapa _component_ untuk rute yang sama. Pastikan untuk menggunakan opsi _components_ (dengan s):
src/router/index.js
```js
...
{
   path: '/',
   name: 'home',
   components: {
     default: HomeView, 
      a: ComponentA,
      b: ComponentB 
   }
},
...
```
src/views/App.js
```html
<template>
    <nav>
        <RouterLink to="/">Home</RouterLink> 
        <RouterLink to="/product-list">Product List</RouterLink> 
    </nav>
    <RouterView />
    <router-view name="a"></router-view>
    <router-view name="b"></router-view>
</template>
```

## Lazy Loading Routes
Lazy loading routes pada Vue adalah teknik untuk memuat komponen-komponen pada route secara dinamis hanya ketika dibutuhkan. Teknik ini berguna untuk mengurangi ukuran bundle JavaScript dan mempercepat waktu muat halaman. Vue Router mendukung dynamic imports untuk memuat komponen-komponen secara dinamis ketika route diakses.

```js
...
{
   path: '/about',
   name: 'about',
   component: () => import('../views/AboutView.vue')
}
...
```
```js
import { createRouter, createWebHistory } from 'vue-router'
const About = () => import('./views/About.vue')

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/about',
      name: 'about',
      component: About
    }
  ]
})

export default router
```


