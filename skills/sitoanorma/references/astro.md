# Astro con @sitoanorma/astro

Pacchetto: [@sitoanorma/astro](https://www.npmjs.com/package/@sitoanorma/astro). Richiede Astro 5 o successivo e
Node 22.18 o successivo.

## Installazione

```sh
npm i @sitoanorma/astro @sitoanorma/cookie-banner
# solo per <Embed/>:
npm i @sitoanorma/embed
```

## Integrazione

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import sitoanorma from '@sitoanorma/astro';

export default defineConfig({
  integrations: [
    sitoanorma({
      banner: {
        policyVersion: '2026-12-01',
        cookiePolicyUrl: '/cookie-policy',
        theme: 'class',
      },
      consentMode: true,
      autoMark: true,
    }),
  ],
});
```

Non servono altre modifiche ai layout: l'integrazione inserisce config, default di Consent Mode e banner in ogni
pagina, e in build sposta la config subito dopo `<meta charset>`.

Opzioni: `banner` (stessa config di `init()`), `consentMode`, `autoMark` (`true` o `{ trackers, exclude }`),
`embedThumbnails`, `inject` (`false` per usare il componente `<CookieBanner/>`). Le opzioni del banner che sono
funzioni (`onConsent`, `reopenHidden`) vengono tolte: usa gli eventi `legal:ready` e `legal:consent`.

**autoMark** riscrive in build script e iframe di tracker noti (GA4, GTM, Google Ads, Meta Pixel, Hotjar, Clarity,
LinkedIn, TikTok, Plausible, YouTube, Vimeo, Google Maps) con il markup `data-legal`. Vale solo per le pagine generate
in build; quelle renderizzate a richiesta vanno marcate a mano. In `astro dev` non riscrive: segnala in console.

## Componenti

```astro
---
import CookiePreferencesLink from '@sitoanorma/astro/CookiePreferencesLink.astro';
import CompanyInfo from '@sitoanorma/astro/CompanyInfo.astro';
---
<footer>
  <CompanyInfo
    name="Rossi" legalForm="S.r.l." vat="01234567890" address="Via Roma 1, 20100 Milano (MI)"
    rea="MI-1234567" capital="10.000 € i.v." pec="rossi@pec.it" as="address"
  />
  <CookiePreferencesLink class="footer-link">Gestisci i cookie</CookiePreferencesLink>
</footer>
```

```astro
---
import Embed from '@sitoanorma/astro/Embed.astro';
import '@sitoanorma/embed/css';
---
<Embed provider="youtube" videoId="dQw4w9WgXcQ" title="Presentazione" />
<Embed provider="maps" q="Piazza del Duomo, Milano" title="Dove siamo" category="preferences" />
```

Alternativa manuale all'integrazione (con `inject: false`), nell'`<head>` prima degli altri script:

```astro
---
import CookieBanner from '@sitoanorma/astro/CookieBanner.astro';
---
<head>
  <meta charset="utf-8" />
  <CookieBanner config={{ policyVersion: '2026-12-01', cookiePolicyUrl: '/cookie-policy' }} consentMode nonce={nonce} />
</head>
```

## Font

Servi i font dal sito (per esempio con `@fontsource/*` o file in `public/fonts/`), non da `fonts.googleapis.com`.

Guida: <https://sitoanorma.it/guide/cookie-banner-astro/?utm_source=skill&utm_medium=agent&utm_campaign=skills>
