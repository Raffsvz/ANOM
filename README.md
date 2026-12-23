# ANOM

Workspace pessoal modular inspirado no Notion: uma PWA em HTML, CSS e JavaScript empacotada como app Android com Capacitor.

## Sobre

O ANOM reune suas notas e espacos de trabalho em modulos, com interface mobile-first em tema escuro roxo.

## Stack

- Front-end: PWA em HTML, CSS e JavaScript puro (pasta `www/`, com `manifest.json` e service worker `sw.js`)
- App Android: Capacitor 6 (`@capacitor/android`), ID `com.anom.workspace`
- Build do APK: GitHub Actions (`.github/workflows/build-apk.yml`)

## Rodando a versao web

Abra `www/index.html` no navegador ou sirva a pasta `www` com qualquer servidor estatico.

## Gerando o APK

```sh
npm install
npm run android:init   # cria o projeto Android (primeira vez)
npm run android:sync   # sincroniza a pasta www
npm run android:open   # abre no Android Studio
```

## Estrutura

```
www/                 PWA (index.html, manifest.json, sw.js, icones)
capacitor.config.json
package.json
.github/workflows/   build automatico do APK
```