
# Basic Components
Component memungkinkan kita untuk membagi UI menjadi beberapa bagian yang independen dan dapat digunakan ulang (_reusable_). Aplikasi biasanya diorganisir menjadi pohon komponen bersarang (_tree of nested components_), berikut merupakan ilustrasinya :

<img width="688" alt="components 7fbb3771" src="https://github.com/lab-kcks/Modul-Pemograman-Web/assets/100693456/948ee243-ea68-4400-83db-b7a7cfd19b01">


Vue memiliki model komponen yang memungkinkan kita untuk menjaga konten dan logika agar terisolasi di dalam setiap komponen.

## Defining a Component
Dalam Vue, kita dapat mendefinisikan komponen dalam file terpisah dengan ekstensi `.vue`, yang dikenal sebagai _Single-File Component_ (SFC). Contoh :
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
  <button @click="count++">clicked {{ count }} times.</button>
</template>
```

## Naming a Component
Dalam SFC, disarankan untuk menggunakan nama tag dalam format `PascalCase` untuk komponen anak (_child component_) agar bisa membedakannya dari elemen-elemen HTML bawaan dan mempermudah untuk _import_ dan _register_ komponen tersebut :
```html
<ButtonCounter />
```

Ini penting karena komponen SFC Vue dijalankan dalam format yang memperhatikan huruf besar-kecil. Selain itu, kita juga dapat menggunakan tanda `/>` untuk menutup tag dalam format SFC Vue.

## Using a Component
Untuk menggunakan _child component_, kita perlu mengimpornya ke komponen induk (_parent component_). Contoh :
```html
<script>
import ButtonCounter from './ButtonCounter.vue'
export default {
  components: {
    ButtonCounter
  }
}
</script>
<template>
  <h1>Child component</h1>
  <ButtonCounter />
</template>
```
Komponen juga dapat digunakan berulang kali dalam aplikasi karena setiap komponen mengelola komponen itu sendiri. 

# Component Props
`Props` adalah atribut khusus yang dapat didaftaran pada suatu komponen.

## Declaring & Passing Props
Misalkan, untuk _passing_ title ke _child component_, kita harus mendeklarasikannya didalam daftar props yang diterima komponen tersebut dengan menggunakan `props` _option_. contoh :
```html
<script>
export default {
  props: ['title']
}
</script>
<template>
  <h1>{{ title }}</h1>
</template>
```
Mendeklarasikan `props` juga bisa menggunakan **object syntax**, yang dimana setiap properti dari object mempunyai _expected type_ seperti :
```html
<script>
export default {
  props: {
    title: String,
    likes: Number
  }
}
</script>
```
Setelah sebuah prop data diregister, kita dapat _pass_ datanya sebagai _custom attribute_, seperti :
```html
<HeaderTitle title="tutorial menjadi sepuh vue js"/>
```	

## Dynamic Props
Props juga bisa di-_assign dynamically_ dengan `v-bind` atau `:`, seperti :
```html
<HeaderTitle title="header.title">
```
Hal ini berguna ketika ingin melakukan passing props ke component yang teriterasi (`v-for`) :
```html
<script>
export default {
  data() {
    return {
      headers: [
        { id: 1, title: 'tutorial menjadi sepuh vue js' },
        { id: 2, title: 'menjadi sepuh vue js dalam semalam' },
      ]
    }
  }
}
</script>
  // ...
<HeaderTitle 
  v-for="header in headers"
  :key="header.id"
  :title="header.title"
 />
```


## One-Way Data Flow
Semua props membentuk **one-way-down binding** dari parent ke child. Artinya komponen child tidak bisa melakukan mutasi pada props atau _parent's state_, karena ini akan membuat _data flow_ aplikasi menjadi sulit untuk dimengerti.
```html
<script>
export default {
  props: ['foo'],
  created() {
    // ❌ warning, props are readonly!
    this.foo = 'bar'
  }
}
</script>
```

# Component Events

## Emitting & Listening to Events
Komponen bisa mengirimkan (_emit_) suatu  _event_ secara langsung ke `v-on` atau `@` menggunakan metode `$emit` : 
```html
<button @click="$emit('someEvent')">click</button>
```
Metode `$emit()` juga tersedia pada _instance_ komponen sebagai `this.$emit()` :
```html
<script>
export default {
  methods: {
    submit() {
      this.$emit('someEvent')
    }
  }
}
</script>
```
Komponent _parent_ bisa melakukan _listen_ dengan menggunakan `@` :
```html
<MyComponent @some-event="callback" />
```
Saat mengirimkan (`emit`) event yang `camelCase`, kita dapat mendengarkannya (_listening_) menggunakan `kebab-case` diparent.
Hal ini karena, saat listening dengan `v-on` / `@` berada didalam tag html yang membutuhkan format penamaan `kebab-case`

## Declaring Emitted Events
Komponen dapat secara eksplisit mendeklarasikan kejadian yang akan dipancarkan menggunakan `emits` _option_ :
```html
<script>
export default {
  emits: ['submit']
}
</script>
```
`emits` option juga bisa dideklarasikan menggunakan **object syntax**, yang memungkinkan kita untuk melakukan validasi runtime pada _payload_ (data yang dikirimkan bersama dengan event) dari event-event tersebut :
```html
<script>
export default {
  emits: {
    submit(payload) {
      if (payload) return true
      else return false
    }
  }
}
</script>
```
Meskipun bersifat opsional, sangat disarankan untuk mendefinisikan semua event yang di-`emit` untuk mendokumentasikan lebih baik bagaimana sebuah komponen bekerja

## Event Arguments
Terkadang kita perlu mengirimkan nilai tertentu bersama dengan suatu event. Hal ini dapat dilakukan dengan mengirimkan argumen tambahan ke `$emit` untuk memberikn nilai tersebut :
```html
<button @click="$emit('increaseBy', 1)">
  Increase by 1
</button>
```
Setelah itu, saat listen ke event di parent, kita bisa menggunakan _inline arrow function_ atau method sebagai listener, yang memungkinkan kita untuk mengakses argumen event :
```html
<MyButton @increase-by="(n) => count += n" />
```
atau
```html
<script>
export default {
  methods: {
    increaseCount(n) {
      this.count += n
    }
  }
}
</script>
  // ...
<MyButton @increase-by="increaseCount" />
```

# Component Slots
## Slot Content & Outlet
Slot memungkinkan kita untuk mendaur ulang (_re-use_) suatu komponen. Ini juga memungkinkan komponen _parent_ untuk mengontrol konten didalam _child_, seperti text hingga elemen HTML. Berikut adalah contoh _reusable_ button `<BigButton>` :
```html
<FancyButton>
  Click me! <!-- slot content -->
</FancyButton>
```
Template dari `<BigButton>` terlihat seperti ini:
```html
<template>
  <button class="fancy-btn">
    <slot></slot>
  </button>
</template>
```
Elemen `<slot>` adalah outlet slot yang mengindikasikan dimana **konten slot** yang disediakan parent harus dirender. 
![image](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/100693456/31b3471a-7651-4c55-acaa-7eef62688440)
Hasil akhir render dari contoh diatas yaitu :
```html
<button class="fancy-btn">Click me!</button>
```
Selain text, konten slot juga menerima konten template. Contoh, kita bisa _pass_ banyak elemen, atau bahkan komponen lain :
```html
<BigButton>
  <button class="fancy-btn">Click me!</button>
  <BigIcon />
</BigButton>
```
## Named Slots
Ada kalanya berguna untuk memiliki beberapa outlet slot dalam satu komponen. Misalnya, dalam komponen `<BaseLayout>` dengan template sebagai berikut :
```html
<div class="container">
  <header>
    <!-- Kita ingin konten header disini -->
  </header>
  <main>
    <!-- Kita ingin konten main disini -->
  </main>
  <footer>
    <!-- Kita ingin konten footer disini -->
  </footer>
</div>
```
Untuk kasus diatas, elemen `<slot>` memiliki atribut khusus yaitu `name`, yang dapat digunakan untuk menetapkan ID yang _unique_ ke slot yang berbeda sehingga dapat menentukan dimana konten harus dirender :
```html
<div class="container">
  <header>
    <slot name="header"></slot>
  </header>
  <main>
    <slot></slot>
  </main>
  <footer>
    <slot name="footer"></slot>
  </footer>
</div>
```
`<slot>` tanpa mendeklarasikan `name` secara implisit memiliki nama "default". Jadi **named slot** merupakan cara untuk _pass_ beberapa fragmen konten, yang dimana masing-masing menargetkan outlet slot yang berbeda.

Untuk melakukan _passing_ ke _named slot_, kita perlu menggunakan elemen `<template>` dengan `v-slot` lalu _pass_ nama slot sebagai argumen ke `v-slot` :
```html
<BaseLayout>
  <template v-slot:header>
    <!-- Konten untuk slot header -->
  </template>
</BaseLayout>
```
`v-slot::` memiliki shorthand atau singkatan yaitu `#`, jadi `<template v-slot:header>` bisa disingkat menjadi `<template #header>`. 
