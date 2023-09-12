# Introduction

Vue merupakan framework javascript untuk membangun user interfaces yang mencakup sebagian besar fitur umum yang dibutuhkan dalam frontend development. 

Ini dibangun diatas HTML, CSS, Javascript standar dan menyediakan model pemrograman deklaratif dan berbasis komponen _(component-based)_ yang dapat membantu kita mengembangkan user interface secara efisien. Vue dirancang agar fleksibel dan dapat diadopsi secara bertahap.

Berikut merupakan 2 fitur inti pada vue :
- Perenderan Deklaratif
Vue memungkinkan Anda mendefinisikan tampilan (UI) Anda secara deklaratif menggunakan sintaks template yang mirip dengan HTML. Dengan pendekatan ini, Anda hanya perlu mendeskripsikan bagaimana tampilan harus terlihat berdasarkan status atau data yang diberikan, dan Vue akan mengurus renderingnya secara otomatis saat data berubah.
- Reaktivitas
Vue secara otomatis memantau perubahan dalam data dan secara cerdas memperbarui tampilan hanya saat diperlukan. Jadi, kita tidak perlu memanipulasi DOM secara langsung.

## Single File Component
Single-File Component (SFC) merupakan format berkas dalam project vue yang memungkinkan kita untuk menulis komponen vue dalam satu berkas. SFC menggabungkan logika komponen (JavaScript), template (HTML), dan _styling_ (CSS) dalam satu berkas.
Contoh SFC :
```html
<script>
export default {
  data() {
    return {
      count: 0
    }
  }
}
</script>

<template>
  <button @click="count++">Hitung: {{ count }}</button>
</template>

<style scoped>
button {
  font-weight: bold;
}
</style>
```
Jadi, SFC adalah cara yang sangat dianjurkan untuk menulis komponen vue. Ini membantu adlam mengorganisasi kode kopmonen dengan rapi dalam satu file.


## API Styles
Komponen Vue dapat ditulis dalam dua gaya API yang berbeda : Options API dan Composition API.

### Options API
Dengan Options API, logika komponen dapat didefinisikan menggunakan _object of options_ seperti `data`, `methods`, dan `mounted`. _Properties_ yang didefinisikan oleh _options_ ditampilkan/diekspos pada `this` di dalam fungsi.
```html
<script>
export default {
  // Properties returned dari data() menjadi reactive state
  // dan akan ditampilkan dengan `this`.
  data() {
    return {
      count: 0
    }
  },

  // Methods adalah fungsi yang mengubah status dan trigger updates
  // They can be bound as event handlers in templates.
  methods: {
    increment() {
      this.count++
    }
  },

  // Lifecycle hooks dipanggil pada tahap yang berbeda
  // dari component's lifecycle.
  // This function will be called when the component is mounted.
  mounted() {
    console.log(`The initial count is ${this.count}.`)
  }
}
</script>

<template>
  <button @click="increment">Count is: {{ count }}</button>
</template>
```

## Composition API
Compostions API mendefinisikan ogika komponen menggunakan fungsi API yang diimpor. Dalam SFC, Composition PI biasanya menggunakan `<script setup>`. Atribut _setup_ adalah petunjuk yang membuat Vue melakukan transformasi waktu kompilasi yang memunngkinkan penggunaan Composition API dengan lebih sedikit _boilerplate_  (kode yang diulang di banyak tempat dengan sedikit atau tanpa variasi). 

Contohnya, _imports_ dan fungsi yang dideklarasikan dalam `<script setup>` dapat langsung digunakan di dalam **template**.
```html
<script setup>
import { ref, onMounted } from 'vue'

// reactive state
const count = ref(0)

// Fungsi yang mengubah status dan trigger updates
function increment() {
  count.value++
}

// lifecycle hooks
onMounted(() => {
  console.log(`The initial count is ${count.value}.`)
})
</script>

<template>
  <button @click="increment">Count is: {{ count }}</button>
</template>
```