## Pages / Views
Nuxt menyediakan routing berbasis file untuk membuat route dalam aplikasi web menggunakan Vue Router di balik layar. Nuxt akan dengan otomatis membuat route dari tiap file yang berada di direktori ~/pages/*.{js,jsx,ts,tsx,vue}.

Jika ada file /pages/index.vue, maka akan secara otomatis akan dilakukan mapping ke /.

Jika menggunakan app.vue

```
<template> 
  <div>
    <!-- Markup dibagikan ke semua page, contoh: NavBar --> 
    <NuxtPage />  
  </div> 
</template>
```

### Dynamic route
Contoh:
```
-| pages/ 
---| index.vue 
---| products/
-----| index.vue 
-----| [id].vue
```

Melihat contoh diatas, parameter id dapat diakses melalui object $route, seperti contoh berikut:

```
<template> 
  <p>Product id: {{ $route.params.id }}</p> 
</template>
```

Melakukan navigasi menuju ke /product/123 akan merender:
```
<template> 
    <p>Product id: 123</p> 
</template>
```

Atau jika ingin mengakses route params menggunakan Composition API, dapat menggunakan useRoute() untuk mengakses route, seperti this.$route di Options API
```
<script> 
export default {
  data() {
	  return {
	  	id: this.$route.params.id
    }
  }
}
</script>
```
atau menggunakan global function useRoute() seperti:

```
<script setup> 
  const route = useRoute()
  const id = route.params.id
</script>
```

### Nested Route
```
-| pages/ 
---| parent/ <!--Perhatikan nama folder dan nama file yang sama-->
------| child.vue 
---| parent.vue
```

Nuxt memungkinkan untuk membuat nested routes seperti diatas, dan secara bersamaan akan me-generate path seperti berikut
```
[ 
  { 
    path: '/parent', 
    component: '~/pages/parent.vue', 
    name: 'parent', 
    children: [ 
    { 
      path: 'child', 
      component: '~/pages/parent/child.vue', 
      name: 'parent-child' } 
    ] 	
  } 
]
```

### Catch-all route
Jika dibutuhkan page untuk menangkap kesalahan dalam routing, dapat dibuat file bernama [...slug].vue, dengan isi sebagai berikut:

```
<template> 
  <p>
    {{ $route.params.slug }}
  </p> 
</template>
```

Saat melakukan routing menuju ke /route123/route456, akan ditampilkan:
```
<template> 
  <p>
    [“route123”, “route456”]
  </p> 
</template>
```

## Components
Nuxt menjalankan scanning dan auto-import setiap kali ada komponen yang dibuat dalam folder components, menggugurkan kebutuhan untuk melakukan import dan define component di tiap page.

### Penamaan Komponen
Sama seperti Vue (menggunakan PascalCase) dan mengimplementasikan penamaan berdasarkan folder yang memengaruhi nama import komponen yang dibawahi folder yang bersangkutan. Contoh:
```
| components/
--| base/
----| foo/
------| Button.vue
```

Saat akan menggunakan komponen Button dalam suatu page/komponen lain, maka nama tag komponen akan menjadi ```<BaseFooButton />```. Penamaan komponen seperti ini dapat berguna untuk mencegah nama import duplikat yang berada di direktori yang berbeda.\
Atau bisa juga dinonaktifkan untuk penamaan berbasis folder dengan mengubah nuxt.config.js menjadi seperti berikut:

```
export default defineNuxtConfig({
  components: [
    {
      path: '~/components',
+     pathPrefix: false,
    },
  ],
});
```

### Dynamic Component

Dalam engine Vue, terdapat suatu sintaks helper seperti ```<component :is="someComputedComponent">```. :is dalam contoh tadi dapat dimasukkan suatu ternary operator sehingga dapat menampilkan komponen sesuai dengan kondisional yang harus dipenuhi. Contoh:

```components/Foo.vue```

```
<script setup>
  import { SomeComponent, WarningComponent, HelperComponent } from '#components'
</script>

<script>
  export default {
    props: {
      verified: boolean
    }
  }
<script />

<template>
  <component :is="verified ? HelperComponent : WarningComponent" />
  <component :is="SomeComponent" />
</template>
```

### Extras: <DevOnly> Component
Nuxt menyediakan DevOnly untuk merender komponen hanya pada saat fase development, dan tidak akan di-include saat melakukan proses build versi distribusi. Berikut adalah contoh penggunaan:

```
<template>
  <div>
    <Sidebar />
    <DevOnly>
      <!-- this component will only be rendered during development -->
      <LazyDebugBar />

      <!-- if you ever require to have a replacement during production -->
      <!-- be sure to test these using `nuxt preview` -->
      <template #fallback>
        <div><!-- empty div for flex.justify-between --></div>
      </template>
    </DevOnly>
  </div>
</template>
```


## Layouts
Secara default, walaupun file layout awal tidak present/tidak ada, layout yang digunakan sebagai template halaman awal bernama ```default.vue```. Untuk menjaga implementasi best practice, sebaiknya dibuat terlebih dahulu jika akan menggunakan beberapa layout yang berbeda.

```
<template>
  <div>
    Some default layout shared across all pages
    <slot />
  </div>
</template>
```

Dalam layout, konten yang menggunakan layout yang terkait akan di load pada posisi <slot /> berada. 

### Membuat Layout Baru
```
-| layouts/
---| default.vue
---| custom.vue
```

Dalam sebuah page, konfigurasi yang perlu dilakukan jika ingin menggunakan layout yang berbeda (menggunakan layout selain default.vue), dapat dilakukan dua hal seperti berikut:

- Opsi 1
```
<script setup>
  const layout = "custom";
</script>

<template>
  <NuxtLayout :name="layout">
    <NuxtPage />
  </NuxtLayout>
</template>
```

- Opsi 2
```
<template>
  <div>
    <!--Some content-->
  </div>
</template>

<script>
  definePageMeta({
    layout: "custom",
  });
</script>
```
