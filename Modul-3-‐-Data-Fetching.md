# Data Fetching

Dalam proses *data fetching*, nuxt js telah memberikan *library* bawaan, yaitu **useFetch**, **useAsyncData**, dan **$fetch**.

## useFetch

useFetch merupakan cara paling mudah untuk melakukan data fetching. Selain itu juga, useFetch merupakan *composable* gabungan antara useAsyncData dan $fetch.

```javascript
const { data, pending, error, refresh } = await useFetch('/api/auth/login', {
  onRequest({ request, options }) {
    // Set the request headers
    options.headers = options.headers || {}
    options.headers.authorization = '...'
  },
  onRequestError({ request, options, error }) {
    // Handle the request errors
  },
  onResponse({ request, response, options }) {
    // Process the response data
    localStorage.setItem('token', response._data.token)
  },
  onResponseError({ request, response, options }) {
    // Handle the response errors
  }
});
```

Penggunaan useFetch dapat dibaca lebih lengkap pada [link berikut](https://nuxt.com/docs/api/composables/use-fetch).

## useAsyncData

Penggunaan useAsyncData merupakan gabungan antara *logic async* serta me-return response. 

Ada beberapa kasus dimana penggunaan useFetch tidak tepat / kurang cocok digunakan, misalnya ketika sebuah CMS atau pihak ketiga menyediakan lapisan kueri mereka sendiri. Dalam hal ini penggunaan useAsyncData akan lebih baik digunakan daripada useFetch.

```javascript
// benar
const { data, error } = useAsyncData(async () => {
    try {
      // Panggil lapisan kueri dari CMS atau pihak ketiga
        const response = await fetch('https://example-cms.com/api/data');
        const responseData = await response.json();
        return responseData;
    } catch (err) {
        console.error(err);
        throw err;
    }
});

return {
  data,
  error,
};

// salah
const { data, error } = useFetch(async () => {
    try {
        // Panggil lapisan kueri dari CMS atau pihak ketiga
        const response = await fetch('https://example-cms.com/api/data');
        const responseData = await response.json();
        return responseData;
    } catch (err) {
        console.error(err);
        throw err;
    }
});

return {
  data,
  error,
};
```

Selain itu juga, penggunaan useAsyncData adalah cara terbaik untuk menggabungkan dan menunggu beberapa useFetch selesai, lalu mengambil hasilnya masing-masing.

```javascript
const { data: discounts, pending } = await useAsyncData('cart-discount', async () => {
  const [coupons, offers] = await Promise.all([$fetch('/cart/coupons'), $fetch('/cart/offers')])

  return {
    coupons,
    offers
  }
})

```

Penggunaan useAsyncData dapat dibaca lebih lengkap pada [link berikut](https://nuxt.com/docs/api/composables/use-async-data).

## $fetch

Nuxt js telah menyertakan *library* bawaan, yaitu [ofetch](https://github.com/unjs/ofetch) yang diimport secara otomatis dengan alias $fetch. Dimana dengan penggunaan ofetch ini, telah tersedia fitur praktis, seperti

    1. Automatic response parsing
    2. Error handling
    3. Auto-retry
    4. Interceptors


```javascript
const users = await $fetch('/api/users').catch((error) => error.data)'
```

Penggunaan $fetch dapat dibaca lebih lengkap pada [link berikut](https://nuxt.com/docs/api/utils/dollarfetch).

## Other

Contoh penggunaan *data fetching* lainnya dapat diakses pada [link berikut](https://nuxt.com/docs/examples/advanced/use-custom-fetch-composable).