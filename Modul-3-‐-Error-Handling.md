# Error Handling

## useError

Composable useError mengembalikan error Nuxt global yang sedang ditangani dan tersedia di klien dan server.

```javascript
const error = useError();
```

Penggunaan createError lebih lengkap dapat dilihat pada [link berikut](https://nuxt.com/docs/api/composables/use-error).

## createError

createError dimanfaatkan untuk membuat error dengan metadata tambahan.

```vue
<script setup lang="ts">
const route = useRoute()
const { data } = await useFetch(`/api/movies/${route.params.slug}`)
if (!data.value) {
  throw createError({ statusCode: 404, statusMessage: 'Page Not Found' })
}
</script>

```

Penggunaan createError lebih lengkap dapat dilihat pada [link berikut](https://nuxt.com/docs/api/utils/create-error).

## showError

showError dapat dipanggil pada sisi client maupun server dimana dapat dihapus dengan menggunakan clearError.

```javascript
showError("😱 Oh no, an error has been thrown.")
showError({ statusCode: 404, statusMessage: "Page Not Found" })
```

Penggunaan createError lebih lengkap dapat dilihat pada [link berikut](https://nuxt.com/docs/api/utils/show-error).

## clearError

clearError digunakan untuk menghapus error pada Nuxt.

```javascript
// Without redirect
clearError()

// With redirect
clearError({ redirect: '/homepage' })
```

Penggunaan createError lebih lengkap dapat dilihat pada [link berikut](https://nuxt.com/docs/api/utils/clear-error).


## Rendering Error

Nuxt juga menyediakan komponen **<NuxtErrorBoundary />** untuk menangani error pada sisi client.

```vue
<template>
  <!-- some content -->
  <NuxtErrorBoundary @error="someErrorLogger">
    <!-- You use the default slot to render your content -->
    <template #error="{ error, clearError }">
      You can display the error locally here: {{ error }}
      <button @click="clearError">
        This will clear the error.
      </button>
    </template>
  </NuxtErrorBoundary>
</template>
```

Contoh penggunaan error handling lainnya dapat dilihat pada [link berikut](https://nuxt.com/docs/examples/advanced/error-handling).

## Other

Penjelasan tentang error handling lebih lengkap dapat diakses pada [link berikut](https://nuxt.com/docs/getting-started/error-handling).