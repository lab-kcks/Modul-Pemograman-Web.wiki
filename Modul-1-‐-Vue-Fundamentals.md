# Attribute Binding
Untuk membuat ikatan antara antara atribut HTML dan nilai dari Vue App, maka digunakan Vue directive yang disebut `v-bind`.`v-bind` digunakan untuk mengikat atribut secara dinamis ke expression. Penggunaan `v-bind` dalam vue sangatlah umum, sehingga ada cara pintas (_shorthand_) yaitu dengan hanya menggunakan titik dua (:)

Contohnya, atributnya adalah `src` dan ekspressionnya adalah apa pun yang ada dalam tanda kutip atribut tersebut: `"image"`.
```html
<script>
export default {
 data() {
   return {
     image: './assets/images/socks_green.jpg'
   }
 }
}
</script>
<img :src="image">
```

# Reactivity Fundamentals
## Declaring Reactive State
Dengan _Options API_, kita menggunakan opsi `data()` untuk mendeklarasikan status reaktif dari sebuah komponen. Nilai opsi harus berupa fungsi yang mengembalikan sebuah _object_. Vue akan memanggil fungsi tersebut saat membuat _instance_ komponen baru. Semua properti dari objek ini bisa digunakan pada _lifecycle hook_ dan _method_ dengan `this`. Contoh :
```html
<script>
export default {
  data() {
    return {
      count: 0
    }
  },
  mounted() {
    console.log(this.count)
    this.count += 1  // data juga bisa dimutasi
  }
</script>
```
Properti _instance_ ini hanya ditambahkan ketika _instance_ pertama kali dibuat, jadi perlu dipastikan bahwa semua properti ada dalam objek yang dikembalikan oleh fungsi `data`. Mungkin juga untuk menambahkan properti baru langsung ke `this` tanpa harus mencantumkannya kedalam `data`, tetapi properti yang ditambahkan dengan cara ini tidak dapat memicu pembaruan reaktif.

## Declaring Methods
Untuk menambahkan metode ke dalam sebuah instance komponen, kita menggunakan opsi `methods`. Ini harus berupa object yang berisi metode-metode yang diinginkan. Vue secara otomatis mengikat nilai `this` untuk metode-metode ini agar sellau merujuk pada instance komponen. 

Ini memastikan bahwa metode tersebut tetap memiliki nilai `this` yang benar jika digunakan sebagai _event listener_ atau fungsi _callback_. **Sebaiknya hindari penggunaan _arrow function_ saat mendefinisikan metode, karena itu akan mencegah vue mengikat nilai `this` dengan benar.** Contoh, jika ingin menambahkan metode increment :
```html
<script>
export default {
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  mounted() {
    // Metode dapat dipanggil dalam hook siklus hidup atau metode lainnya 
    this.increment()
  }
</script>
```
Metode-metode ini dapat diakses dari dalam template komponen. Dalam template, mereka biasanya digunnakan sebagai _event listeners_. Misalnya, dalam tombol `<button>`, kita memanggil metode `increment` saat tombol tersebut diklik :
```html
<template>
  <button @click="increment">{{ count }}</button>
</template>
```

# Class Binding
Dalam Vue, seringkali dibutuhkan untuk mengubah _class_ dan _inline style_. Vue menyediakan fitur khusus saat v-bind digunakan dengan atribut _class_ dan _style_. Selain menggunakan string, ekspresi dalam v-bind juga dapat menghasilkan objek atau array. Hal ini mempermudah pengaturan _class_ dan _style_ elemen HTML secara dinamis.

Contoh penggunaannya yaitu dengan memberikan suatu object ke `:class` (kependekan dari `v-bind:class`) :
```html
<script>
export default {
  data() {
    return {
      isError: true,
    };
  },
};
</script>
<div :class="{ text-danger: isError }">Error</div>
```
Class `text-danger` ditentukan oleh nilai boolean dari properti data `isError`. Apabila `hasError` bernilai `true`, maka akan merender :
```html
<div :class="text-danger">Error</div>
```


# Conditional Rendering

## The v-if directive
Directive `v-if` digunakan untuk menrender berdasarkan suatu kondisi. `v-if` dapat digabungkan dengan  kembarannya `v-else` untuk menampilkan elemen lain sebagai _fallback_ jika kondisi pertama ternyata salah.

```html
<button @click="awesome = !awesome">Toggle</button>

<h1 v-if="awesome">Vue is awesome!</h1>
<h1 v-else>Oh no 😢</h1>
```

## Show and Hide
`v-show` digunakan untuk mengubah visibilitas elemen artinya `v-show` akan selalu dirender dan tetap berada di dalam DOM, bukan untuk menambah dan menghapus elemen dari DOM secara keseluruhan, seperti yang dilakukan oleh `v-if`.
```html
<p v-show="isVisible">Visible text</p>
```
`v-show` adalah pilihan yang lebih baik dari segi kinerja jika anda memiliki elemen yang sering berubah visibilitasnya.

# List Rendering
`v-for` digunakan untuk membuat daftar berdasarkan array.

```html
<script>
export default {
  data() {
    return {
      items : [
        { id: 1, message: 'Foo' },
        { id: 2, message: 'Bar' },     
      ]
    }
  }
}
</script>
<template>
    <li v-for="item in items" :key="item.id">
    {{ item.message}}
    </li>
</template>
```
Pada `v-for` expression, terdapat list: `item in items`. `items` merujuk pada array `items`, dan `item` adalah array elemen saat ini dari array tesebut, sehingga akan dilakukan looping untuk mencetak `li` array dari seluruh array di `items`.

`:key` digunakan untuk mengikat `id` objek ke atribut `key` sehingga setiap elemen memiliki tanda pengenal unik. setiap objek dari array memiliki `id` dan `message`.

# Event Handling
Dengan menggunakan `v-on`, yang biasanya disingkat menjadi simbol @ untuk listen DOM events dan menjalankan beberapa javascript saat di-trigger. Penggunaannya biasanya `v-on:click="functionName"` atau `@click="functionName"`.

## Inline handlers
Inline JavaScript yang akan dieksekusi saat event di-trigger, biasanya digunakan di case simple, seperti :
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
  <button @click="count++">Add 1</button>
  <p>Count is: {{ count }}</p>
</template>
```

## Method handlers
Biasanya logika pada suatu event handler panjang atau komplex, sehingga tidak dapat dilakukan dengan inline handler. Itulah mengapa `v-on` juga dapat menerima nama atau jalur metode komponen yang ingin dipanggil. Contoh :
```html
<script>
export default {
  data() {
    return {
      name: 'vue jaya'
    }
  },
  methods: {
    greet() {
      alert(`Hello ${this.name}!`)
    }
  }
}
</script>
<template>
  <button @click="greet">Greet</button>
</template>
```

# Input Bindings
Input bindings dalam Vue adalah cara untuk membuat data binding dua arah pada elemen form input, textarea, dan select. Cara ini dapat dilakukan dengan menggunakan directive `v-model`.

Directive `v-model` secara otomatis mengikat nilai input ke variabel data Vue dan mengubah nilai variabel data saat input diubah.

Dengan demikian, ketika pengguna memasukkan nilai pada input, nilai variabel data Vue akan berubah secara otomatis dan sebaliknya.

```html
<script>
export default {
  data() {
    return {
      message: ''
    }
  }
}
</script>

<template>
  <p>Message is: {{ message }}</p>
  <input v-model="message" placeholder="edit me" />
</template>
```

# Computed Properties
Computed properties adalah properti yang dapat diikat ke template seperti properti data, namun memiliki logika seperti metode. Kita menggunakannya untuk menyusun data dari sumber yang ada.

Manfaat  :
- Computed properties di-cache, Vue hanya akaan mengeksekusi ulang _computed property_ ketika salah satu dependensinya berubah
- Karena computed property adalah sebuah fungsi, kita dapat menambahkan fungsionalitas kompleks yang tidak dapat kita lakukan hanya dengan interpolasi string.

```html
<template>
  <p>Full Name: {{ fullName }}</p>
  <p>
    <label for="firstName">First Name: </label>
    <input id="firstName" type="text" v-model="firstName">
  </p>
  <p>
    <label for="lastName">Last Name: </label>
    <input id="lastName" type="text" v-model="lastName">
  </p>
</template>
<script>
export default {
  data() {
    return {
      firstName: '',
      lastName: ''
    }
  },
  computed: {
    fullName() {
      return this.firstName + ' ' + this.lastName
    }
  }
}
</script>

```
_Computed property_ secara otomatis melacak ketergantungan reaktifnya. Pada contoh, dapat dilihat jika **fullName** bergantung pada **firstaName** dan **lastName**, sehingga akan memperbaruhi setiap ikatan _(binding)_ yang bergantung pada **fullName** ketika **firstName** dan **lastName** berubah.

# Lifecycle Hooks
Ketika Vue instance diinisiasi pertama kali, pada saat yang sama Vue juga menyediakan beberapa function yang di eksekusi step-by-step mulai dari sebelum dan sesudah observasi data, sebelum dan sesudah template di-render, juga sebelum dan sesudah instance di-mounting ke dalam DOM (Data Object Modeling). Pada saat proses tersebut, Vue juga menjalankan fungsi yang disebut lifecycle hook, yang memberikan kesempatan kepada pengguna untuk menambahkan kode mereka sendiri pada tahap tertentu.

## Registering Lifecycle Hooks
Sebagai contoh, `onMounted` dapat digunakan untuk menjalankan kode setekah komponen telah menyelesaikan rendering awal dan membuat node DOM :
```html
<script setup>
import { onMounted } from 'vue'

onMounted(() => {
  console.log(`the component is now mounted.`)
})
</script>
```
Terdapat hook lain yang dapat dipanggil di berbagai tahap _instance's lifecycle_ , yang paling digunakan adalah `onMounted`, `onUpdated`, dan `Unmounted`.

## Lifecycle Diagram
Di bawah ini adalah diagaram _instance lifecycle_ . 

![image](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/100351038/5b2c32d2-94e2-4b25-a5e6-b549f0c7d8ec)

# Refs
Ketika menggunakan vue untuk merender tampilan secara deklaratif, mungkin diperlukan untuk mengakses elemen DOM secara langsung dalam beberapa kasus. Untuk ini, kita dapat menggunakan atribut khsusus bernama `ref`.

`ref` adalah atribut khusus, ini memungkinkan kita untuk mendapatkan referensi langsung ke elemen DOM tertentu atau instance komponen turunan setelah elemen tersebut di-_mounted_. Berikut contoh ref :
```html
<input ref="input">
```
`ref` dapat diakses melalui `this.$refs`. Dapat diingat kalau ref hanya dapat diakses setelah komponen di-_mounted_.

## `v-for` refs
Ketika `ref` digunakan didalam `v-for`, nilai ref yang dihasilkan akan berupa array yang berisi elemen terkait. Contoh :
```html
<script>
export default {
  data() {
    return {
      list: [1, 2, 3]
    }
  }
}
</script>
<template>
  <ul>
    <li v-for="item in list" ref="items">
      {{ item }}
    </li>
  </ul>
</template>
```
