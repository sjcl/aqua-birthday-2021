# aqua-birthday-2021

Vue 3 + Vuetify 4 + Vite で構成されています。Node.js 20.19 以上 / 22.12 以上が必要です(`.nvmrc` で 24 を指定しています)。

## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run dev
```

### Compiles and minifies for production
```
npm run build
```

### Preview the production build
```
npm run preview
```

### Lints files
```
npm run lint
```

### Customize configuration
See [Vite Configuration Reference](https://vite.dev/config/).

### Deploy
Cloudflare Workers(静的アセット)で配信します。設定は `wrangler.jsonc` にあります。
GitHub 連携(Workers Builds)では、ビルドコマンド `npm run build`、デプロイコマンド `npx wrangler deploy` を指定します。
手元からデプロイする場合:
```
npm run deploy
```
