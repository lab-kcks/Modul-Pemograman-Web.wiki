## What is State Management ?
State management atau Manajemen state adalah konsep penting dalam pengembangan aplikasi web. Ini berfokus pada cara menyimpan, mengelola, dan berbagi data antara kommponen dalam suatu aplikasi.

Secara teknis, setiap instance komponen Vue sudah "mengelola" state reaktifnya sendiri. Misalkan ambil contoh komponen simple counter :
```html
<script>
export default {
  // state
  data() {
    return {
      count: 0
    }
  },
  // actions
  methods: {
    increment() {
      this.count++
    }
  }
}
</script>
<!-- view -->
<template>{{ count }}</template>
```
Ini adalah _self-contained_ unit dengan bagian-bagian berikut :
- **State**, adalah suatu kondisi / informasi yang digunakan oleh aplikasi.
- **View**, ini menampilkan state ke pengguna (apa yang user lihat).
- **Actions**, adalah tindakan atau perubahan yang dapat mengubah **state** dan mengupdate **view**

Ini adalah representasi sederhana dari konsep "_one-way data flow_" (Aliran data satu arah).


![image](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/100693456/18e7a93c-0c56-4656-aa88-680acb8ca3e5)

## Simple State Management with Reactivity
Apabila kita memiliki bagian dari state yang harus digunakan bersama oleh beberapa instance, kita bisa menggunakan `reactive()` untuk membuat objek reaktif, lalu mengimpornya kedalam beberapa komponen :

```html
<!-- store.js -->
<script>
import { reactive } from 'vue'
export const store = reactive({
  count: 0
})
</script>
```
```html
<!-- ComponentA.vue -->
<script>
import { store } from './store.js'
export default {
  data() {
    return {
      store
    }
  }
}
</script>
<template>From A: {{ store.count }}</template>
```
```html
<!-- ComponentB.vue -->
<script>
import { store } from './store.js'
export default {
  data() {
    return {
      store
    }
  }
}
</script>
<template>From A: {{ store.count }}</template>
```

Setiap kali objek store dimutasi, `<ComponentA>` dan `<ComponentB>` akan memperbarui tampilannya secara otomatis.

Ini berarti semua komponen yang meng-import `store` bisa melakukan mutasi :
```html
<template>
  <button @click="store.count++">
    {{ store.count }}
  </button>
</template>
```
Untuk memastikan logika mutasi state terpusat seperti state itu sendiri, disarankan untuk mendefinisikan `method` pada store dengan nama yang mengekspresikan maksud dari _action_ :
```html
<script>
import { reactive } from 'vue'
export const store = reactive({
  count: 0,
  increment() {
    this.count++
  }
})
</script>
```
```html
<template>
  <button @click="store.increment()">
    From B: {{ store.count }}
  </button>
</template>
```