# Collection

Collection adalah suatu schema dari data yang ingin kita buat. Schema tersebut akan auto terbuat kedalam mongodb berdasarkan field yang kita buat

## Membuat collection baru
- Buat file dengan nama collection yang diinginkan dalam folder `src/collections`

```javascript
// src/collections/blog.js

/** @type {import('payload/types').CollectionConfig} */
const Blog = {
  slug : "blog",
  fields : [
    {
      name: "title",
      type: "text",
      required: true,
    },
  ]
}

export default Blog


```

- Import collection ke dalam payload config
```javascript
// /src/payload.config.ts
export default buildConfig({
  admin: {
    user: Users.slug,
    bundler: webpackBundler(),
  },
  editor: slateEditor({}),
  collections: [Users, Blog],
  typescript: {
    outputFile: path.resolve(__dirname, 'payload-types.ts'),
  },
  db: mongooseAdapter({
    url: process.env.DATABASE_URI,
  }),
})

```

- Collection baru akan pada website payload
![payload new collections](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/87769109/641ec123-e15f-494a-af6b-7b1c64c9b093)



More about collections : 
https://payloadcms.com/docs/configuration/collections#options

# Field
Field adalah jenis attribute pada masing masing collection. Berikut beberap contoh field type yang sering dipakai

- Text
![image](https://payloadcms.com/images/docs/fields/text-dark.png)
```javascript
{
    name: 'title', // required
    type: 'text', // required
    required: true, // jika field ini harus diisi
},
```

- Email
![image](https://payloadcms.com/images/docs/fields/email-dark.png)
```javascript
{
    name: 'contact', // required
    type: 'email', // required
    label: 'Contact Email Address',
    required: true,
},
```

- Radio Button
![image](https://payloadcms.com/images/docs/fields/radio-dark.png)
```javascript
{
    name: 'color', // required
    type: 'radio', // required
    options: [
        // required
        {
            label: 'Mint',
            value: 'mint',
        },
        {
            label: 'Dark Gray',
            value: 'dark_gray',
        },
    ],
    defaultValue: 'mint', // The first value in options.
    admin: {
        layout: 'horizontal',
    },
},
```

- Relationship
![image](https://payloadcms.com/images/docs/fields/relationship-dark.png)
```javascript
{
    name: 'purchase',
    type: 'relationship',
    relationTo: ['products', 'services'],
    filterOptions: ({ relationTo, siblingData }) => {
    // returns a Where query dynamically by the type of relationship
    if (relationTo === 'products') {
        return {
        stock: { greater_than: siblingData.quantity },
        }
    }

    if (relationTo === 'services') {
        return {
        isAvailable: { equals: true },
        }
    }
    },
},
```

- Date
![image](https://payloadcms.com/images/docs/fields/date-dark.png)
```javascript
{
    name: 'dateOnly',
    type: 'date',
    admin: {
    date: {
        pickerAppearance: 'dayOnly',
        displayFormat: 'd MMM yyy',
    },
    },
},
```

More about field type  :
https://payloadcms.com/docs/fields/overview

# Implementasi
Study case :
Membuat simple blog dengan menampilkan data author

- Collection `author`

```javascript
// src/collections/Author.js

/** @type {import('payload/types').CollectionConfig} */
const Author = {
  slug : "author",
  admin : {
    useAsTitle : "nama"
  },
  fields : [
    {
      name: "nama",
      type: "text",
      required: true,
    },
    {
      name: "email",
      type: "email",
      required: true,
      unique : true
    },
    {
      name: 'division',
      type: 'radio',
      options: [
          {
              label: 'Content Writer',
              value: 'content writer',
          },
          {
              label: 'Social Media',
              value: 'social media',
          },
      ],
      defaultValue: 'content writer',
    },
  ]
}

export default Author

```

- Collection `blog`
```javascript
// src/collections/Blog.js

/** @type {import('payload/types').CollectionConfig} */
const Blog = {
  slug : "blog",
  fields : [
    {
      name: "title",
      type: "text",
      required: true,
    },
    {
      name: 'dateOnly',
      type: 'date',
      admin: {
        date: {
            pickerAppearance: 'dayOnly',
            displayFormat: 'd MMM yyy',
        },
      },
    },
    {
      name: 'purchase',
      type: 'relationship',
      relationTo: ['author'],
      filterOptions: ({ relationTo, siblingData }) => {
        return {
          division : { equals : 'content writer' }
        }
      }
    },
    {
      name: "content",
      type: "textarea",
      required: true,
    },
  ]
}

export default Blog

```

Notes : jangan lupa masukkan collection pada payload config