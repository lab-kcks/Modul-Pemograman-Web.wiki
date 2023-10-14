# Introduction Payload CMS
Payload CMS adalah salah satu jenis Headless CMS. Sedangkan Headless CMS adalah jenis CMS yang digunakan untuk mengatur suatu konten secara efektif tanpa memperhatikan penggunaan konten tersebut

## Prerequisite
Pastikan telah menginstall modul-modul berikut

- NPM or YARN
- Nodejs (v16+)
- Mongodb or Docker

## Quickstart installation

Jalankan command dibawah pada shell
```bash
npx create-payload-app
```

```bash
  Welcome to Payload. Let's create a project!

✔ Project name? … project-name
✔ Choose project template › blank
✔ Select a database › MongoDB
✔ Enter MongoDB connection string … mongodb://127.0.0.1/project-name

  Creating project in /home/reynoldputra/linuxcode/website/pemweb/project-name

⠴ Installing dependencies...
```

## Folder Structure

Payload CMS dibuat menggunakan typescript sehingga ketika init project maka akan menggunakan typescript. Namun kita tetap bisa menggunakan javascript dengan mengubah file extension serta menghapus type yang ada pada `/src/collections/Users.js`

```bash
.
├── Dockerfile # Image untuk production deployment
├── README.md
├── docker-compose.yml
├── nodemon.json
├── package.json
├── src
│   ├── collections
│   │   └── Users.js # Collection untuk user admin
│   ├── payload.config.js # Konfigurasi dari payload CMS
│   └── server.js # Express server
├── tsconfig.json
└── yarn.lock

```

## Configuration

```javascript
import path from 'path'

import { mongooseAdapter } from '@payloadcms/db-mongodb'
import { webpackBundler } from '@payloadcms/bundler-webpack'
import { slateEditor } from '@payloadcms/richtext-slate'
import { buildConfig } from 'payload/config'

import Users from './collections/Users'
import Blog from './collections/Blog'

export default buildConfig({
  admin: {
    user: Users.slug,
    bundler: webpackBundler(),
  },
  editor: slateEditor({}),
  collections: [Users],
  typescript: {
    outputFile: path.resolve(__dirname, 'payload-types.ts'),
  },
  db: mongooseAdapter({
    url: process.env.DATABASE_URI,
  }),
})
```


## Menjalankan aplikasi

Jalankan command dibawah pada shell

### Tanpa menggunakan docker
- Nyalakan mongodb server
- Ganti `DATABASE_URI` di file .env sesuai dengan database uri mongo server
- Jalankan server
```bash
npm run dev
```
atau
```bash
yarn dev
```

### Menggunakan docker

- Ganti host pada `DATABASE_URI` di .env dengan nama container
```yaml
...
DATABASE_URI=mongodb://mongo:27017/seslab-payloadcms
...

```

- Jalankan Server
```bash
docker compose up
```

### Buka website
Jika server sudah dicompile, maka website dapat dijalankan
```
payload_1  | yarn install v1.22.19
payload_1  | [1/4] Resolving packages...
payload_1  | success Already up-to-date.
payload_1  | Done in 0.88s.
payload_1  | yarn run v1.22.19
payload_1  | $ cross-env PAYLOAD_CONFIG_PATH=src/payload.config.ts nodemon
payload_1  | [nodemon] 2.0.22
payload_1  | [nodemon] to restart at any time, enter `rs`
payload_1  | [nodemon] watching path(s): *.*
payload_1  | [nodemon] watching extensions: ts
payload_1  | [nodemon] starting `ts-node src/server.ts -- -I`
payload_1  | [03:34:05] INFO (payload): Connected to MongoDB server successfully!
payload_1  | [03:34:05] INFO (payload): Starting Payload...
payload_1  | [03:34:05] INFO (payload): Payload Admin URL: /admin
payload_1  | webpack built 4ed31af89a59cc45b70e in 2907ms
payload_1  | webpack compiled successfully

```


Pada saat pertama kali payload dibuka, maka akan ada form register account untuk admin. Isi dan catat credential admin.
![ss payload awal](https://github.com/lab-kcks/Modul-Pemograman-Web/assets/87769109/3c903e4e-b998-49f6-90ed-dbbd3b09cbc5)

