# Instalasi dan Konfigurasi

## Instalasi Nuxt.js

Untuk memulai proyek, kita akan menggunakan Yarn sebagai pengganti npm untuk mengelola dependensi dan membangun aplikasi. Jalankan perintah berikut di dalam lingkungan Node Anda:

With NPM:

```bash
npm create vite@latest
```
With Yarn:


```bash
yarn create vite
```

With PNPM


```bash
pnpm create vite
```

Setelah itu, Anda akan diminta untuk memasukkan beberapa informasi tentang proyek Anda:

```
PS D:\ITS\Modul-Pweb> yarn create vite
yarn create v1.22.19
[1/4] Resolving packages...
[2/4] Fetching packages...
[3/4] Linking dependencies...
[4/4] Building fresh packages...

success Installed "create-vite@4.4.1" with binaries:
      - create-vite
      - cva
√ Project name: ... 2023-pweb
√ Select a framework: » Vue
√ Select a variant: » Nuxt ↗

✔ Which package manager would you like to use?
yarn
◐ Installing dependencies...                                                                                               20:50:24
yarn install v1.22.19
info No lockfile found.
[1/4] Resolving packages...
[2/4] Fetching packages...
warning vscode-languageclient@7.0.0: The engine "vscode" appears to be invalid.
[3/4] Linking dependencies...
warning " > @nuxt/devtools@1.0.0-beta.0" has unmet peer dependency "vite@*".
warning "@nuxt/devtools > vite-plugin-vue-inspector@3.7.2" has unmet peer dependency "vite@^3.0.0-0 || ^4.0.0-0".
warning "@nuxt/devtools > vite-plugin-inspect@0.7.40" has unmet peer dependency "vite@^3.1.0 || ^4.0.0".
warning "@nuxt/devtools > @nuxt/devtools-kit@1.0.0-beta.0" has unmet peer dependency "vite@*".
[4/4] Building fresh packages...
success Saved lockfile.
$ nuxt prepare
✔ Types generated in .nuxt                                                                                                20:51:12
Done in 47.01s.
✔ Installation completed.                                                                                                 20:51:12

✔ Initialize git repository?
No
                                                                                                                           20:53:26
✨ Nuxt project has been created with the v3 template. Next steps:
 › cd 2023-pweb                                                                                                            20:53:26
 › Start development server with yarn run dev                                                                              20:53:26
Done in 207.93s.
PS D:\ITS\Modul-Pweb>
```

Pilih Vue lalu pillih variant Nuxt, setelah itu kalian akan diminta memilih package manager yang akan digunakan, pada modul ini kita menggunakan *yarn*.

[![fplder.png](https://i.postimg.cc/3N5gpxYv/fplder.png)](https://postimg.cc/KkfkhFKG)

Diatas adalah hasil dari instalasi Nuxt.js dengan vite.
