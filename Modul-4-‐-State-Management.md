## State Management

State Management adalah salah satu solusi dalam suatu aplikasi untuk menyimpan dan menjaga keadaan suatu state. State Management aplikasi adalah proses mempertahankan informasi tentang input aplikasi di berbagai komponen flow yang terhubung sehingga membentuk transaksi bisnis yang lengkap atau sesi untuk memahami kondisi aplikasi pada saat tertentu.


### Instalasi Pinia
```npm install @pinia/vue```\
```npm install pinia @pinia/nuxt```
### Konfigurasi
Dalam file nuxt.config.js, tambahkan line berikut:
```
export default defineNuxtConfig({
  modules: [
    '@pinia/nuxt'
  ],
  pinia: {
    autoImports: [
      // automatically imports `defineStore`
      'defineStore', // import { defineStore } from 'pinia'
      ['defineStore', 'definePiniaStore'], // import { defineStore as definePiniaStore } from 'pinia'
    ],
  }
})
```

Dalam file package.json, tambahkan line berikut:
```
"overrides": {
  "vue": "latest"
}
```

### Contoh Pemakaian

Buatlah file index.js pada folder store di dalam root folder project dengan isi nya sbb:
```
import { defineStore } from 'pinia';

export const useCounterStore = defineStore('counter', {
    state: () => ({
        count: 0,
    }),
    actions: {
        increment() {
            this.count++;
        },
        decrement() {
            this.count--;
        },
    },
});
```

Import ke komponen / page apapun dengan import module
```
<template>
  <div>
    <p>{{ counter.count }}</p>
    <button @click="counter.increment">Add</button>
    <button @click="counter.decrement">Subtract</button>
  </div>
</template>

<script setup>
  import { useCounterStore } from '~/store';
  const counter = useCounterStore()
</script>
```