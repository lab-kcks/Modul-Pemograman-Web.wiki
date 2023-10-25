# Hooks
Hooks adalah suatu program yang akan dieksekusi pada lifecycle tertentu

### Collection Hooks
```javascript
import { CollectionConfig } from 'payload/types';

export const ExampleHooks = {
  slug: 'example-hooks',
  fields: [
    { name: 'name', type: 'text'},
  ],
  hooks: {
    beforeOperation: [(args) => {...}],
    beforeValidate: [(args) => {...}],
    beforeDelete: [(args) => {...}],
    beforeChange: [(args) => {...}],
    beforeRead: [(args) => {...}],
    afterChange: [(args) => {...}],
    afterRead: [(args) => {...}],
    afterDelete: [(args) => {...}],
    afterOperation: [(args) => {...}],

    // Auth-enabled hooks
    beforeLogin: [(args) => {...}],
    afterLogin: [(args) => {...}],
    afterLogout: [(args) => {...}],
    afterRefresh: [(args) => {...}],
    afterMe: [(args) => {...}],
    afterForgotPassword: [(args) => {...}],
  },
}
```

### Field Hooks
```javascript
import { Field } from 'payload/types';

const ExampleField = {
  name: 'name',
  type: 'text',
  hooks: {
    beforeValidate: [(args) => {...}],
    beforeChange: [(args) => {...}],
    afterChange: [(args) => {...}],
    afterRead: [(args) => {...}],
  }
}
```

# Local Api
Payload telah menyediakan api untuk kita dapat beriteraksi dengan data pada mongoDB. Fitur ini dapat digunakan misalnya untuk melakukan perubahan pada suatu collection ketika collection lain diubah

Example :
```javascript
const afterChangeHook = async ({ req: { payload } }) => {
  const posts = await payload.find({
    collection: 'posts',
  })
}
```


# Hooks and Local API example
```javascript
//src/collections/blog.js
...
  hooks: {
    afterOperation: [
      async (args) => {
        if (args.operation == "findByID") {
          // crate click artivity
          payload.create({
            collection: "activity",
            data: {
              blog: args.result.id,
              timestamp: new Date(),
            },
          });
        }
      },
    ],
  },
...
```