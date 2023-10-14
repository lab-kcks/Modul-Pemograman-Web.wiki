# Directory Structure

Penempatan file sesuai dengan struktur folder akan memudahkan developer untuk melakukan import file secara otomatis di Nuxt.js.

## app.vue

Secara default, file ini akan dijadikan _entrypoint_ dan merender konten didalamnya. Ketika pertama kali membuat _project_ dengan nuxt, maka tampilan **app.vue** kurang lebih sebagai berikut :

```vue
<template>
  <div>
    <NuxtWelcome />
  </div>
</template>
```

Dengan tampilan awal seperti dibawah

![app.vue](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/88996914/09b86fae-c66d-4d33-aeb0-38bc2a17dd30)

## Components

Dalam folder ini, diletakkan file - file *reusable components* atau *components* yang akan digunakan lebih dari 1 kali. Biasanya seperti *components card, modal, button*, dan lain - lain. Berikut adalah struktur folder-nya

```
├── components
│   └── ButtonComponent.vue
└── app.vue
```

Sebagai contoh, ketika ingin menggunakan *reusable component* berupa *button*.

**ButtonComponent.vue**

```vue
<template>
  <button
    @click="clickHandler"
    :disabled="disabledHandler"
    class="flex items-center justify-center px-4 h-10 text-base font-medium text-gray-500 bg-white border border-gray-300 rounded-lg hover:bg-gray-100 hover:text-gray-700 dark:bg-gray-800 dark:border-gray-700 dark:text-gray-400 dark:hover:bg-gray-700 dark:hover:text-white cursor-pointer"
  >
    {{ title }}
  </button>
</template>

<script>
export default {
  props: {
    title: {
      type: String,
      required: true,
    },
    clickHandler: {
      type: Function,
      required: true,
    },
    disabledHandler: {
      type: Boolean,
      required: true,
    },
  },
};
</script>
```

Dimana file tersebut dipanggil di dalam file index.vue dalam folder pages (akan dipelajari pada point berikut-nya).

**index.vue**

```vue
<template>
    <!-- Previous Button -->
    <ButtonComponent
      title="Previous"
      :disabledHandler="currentPage === 1"
      :clickHandler="previousPage"
    />

    <!-- Next Button -->
    <ButtonComponent
      title="Next"
      :disabledHandler="currentPage * postsPerPage >= store.posts.length"
      :clickHandler="nextPage"
    />
</template>
```

Sehingga hasilnya kurang lebih akan sebagai berikut :

![components](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/88996914/b6656a3b-6a51-495d-a50b-5b3bf1d9f2fc)

## Pages

Pages merepresentasikan tampilan untuk tiap *route* tertentu. Setiap file dalam direktori **pages/** akan mewakili rute yang berbeda dalam menampikan konten-nya.

```
├── pages
│   └── index.vue
└── app.vue
```

Sebagai contoh, ketika mempunyai file index.vue sebagai _entrypoint_ awal.

**index.vue**

```vue
<template>
  <div class="m-5 flex flex-col gap-5">
    <div class="relative overflow-x-auto shadow-md sm:rounded-lg">
      <!-- table start -->
      <table class="w-full text-sm text-left text-gray-500 dark:text-gray-400">
        <thead
          class="text-xs text-gray-700 uppercase bg-gray-50 dark:bg-gray-700 dark:text-gray-400"
        >
          <tr>
            <th scope="col" class="pl-6 py-3">No</th>
            <th scope="col" class="px-6 py-3">Title</th>
            <th scope="col" class="px-6 py-3">User Id</th>
            <th scope="col" class="px-6 py-3">Action</th>
          </tr>
        </thead>
        <tbody>
          <tr
            class="bg-white border-b dark:bg-gray-800 hover:bg-slate-100 dark:border-gray-700 cursor-pointer"
            v-for="(item, index) in paginatedPosts"
            :key="index"
          >
            <td class="pl-6 py-4">{{ item.id }}</td>
            <th
              scope="row"
              @click="() => $router.push(`/posts/${item.id}`)"
              class="px-6 py-4 font-medium text-gray-900 whitespace-nowrap dark:text-white"
            >
              {{ item.title }}
            </th>
            <td class="px-6 py-4">{{ item.userId }}</td>
            <td class="px-6 py-4">
              <div class="flex flex-row justify-start gap-5">
                <div
                  class="font-medium text-green-500 dark:text-green-400 hover:underline cursor-pointer"
                  @click="store.editAlert(item.id, index)"
                >
                  Edit
                </div>
                <div
                  class="font-medium text-red-500 dark:text-red-600 hover:underline cursor-pointer"
                  @click="store.deleteAlert"
                >
                  Delete
                </div>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
      <!-- table end -->
    </div>

    <!-- ButtonComponent pada code sebelumnya -->
    
  </div>
</template>
```

**app.vue**

```vue
<template>
  <NuxtPage />
</template>
```

Sehingga hasilnya kurang lebih akan sebagai berikut. Dimana dengan penamaan index.vue, akan mengarahkan ke endpoint **/** atau lebih lengkap-nya adalah **localhost:3000** :

![components](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/88996914/b6656a3b-6a51-495d-a50b-5b3bf1d9f2fc)

## Layouts

_Layouts_ dimanfaatkan sebagai pembungkus pada tiap tampilan(_pages_), dimana *layouts* sendiri biasanya terdiri dari navbar, footer, ataupun sidebar.

```
├── layouts
│   └── default.vue
└── app.vue
```

Sebagai contoh, ketika mempunyai file default.vue yang berisikan footer. Dimana kita dapat memanfaatkan **<slot />** untuk menampilkan konten didalam-nya

**default.vue**

```vue
<template>
  <div class="container flex flex-col justify-between items-center min-h-screen">
    <div class="w-full flex-1">
      <slot />
    </div>

    <footer class="bottom-0 w-full bg-white rounded-lg shadow dark:bg-gray-900">
      <div class="w-full max-w-screen-xl px-4 pb-6 mx-auto">
        <hr class="py-3 border-gray-300 sm:mx-auto dark:border-gray-700" />
        <span class="block text-sm text-center text-gray-500 dark:text-gray-400"
          >© 2023 <NuxtLink to="/" class="hover:underline">Pemrograman Web</NuxtLink>.
          Teknologi Informasi ITS.</span
        >
      </div>
    </footer>
  </div>
</template>
```

**app.vue**

Dengan menambahkan **<NuxtLayout>**, maka file default.vue pada folder _layouts_ akan langsung dapat digunakan pada seluruh halaman website.

```vue
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```

![layout](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/88996914/40a54706-23f5-4c7c-b1df-5c306af6a1c3)

## Other Directory

Terdapat penjelasan yang lebih mendetail mengenai struktur folder pada nuxt js yang dapat diakses pada [link berikut](https://nuxt.com/docs/guide/directory-structure/nuxt).