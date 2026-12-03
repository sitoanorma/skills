# Video, mappe e widget con @sitoanorma/embed

Pacchetto: [@sitoanorma/embed](https://www.npmjs.com/package/@sitoanorma/embed). Web component `<sa-embed>` che mostra
un segnaposto finché il visitatore non acconsente o non clicca «Carica il video». Funziona con
`@sitoanorma/cookie-banner` senza configurazione, e anche senza banner.

## Installazione

```sh
npm i @sitoanorma/embed
```

```js
import '@sitoanorma/embed'; // registra <sa-embed>
```

Senza build:

```html
<script src="https://cdn.jsdelivr.net/npm/@sitoanorma/embed@0/dist/embed.min.js" defer></script>
```

oppure copia `dist/embed.min.js` tra i file statici.

## Uso

```html
<sa-embed provider="youtube" video-id="dQw4w9WgXcQ" title="Presentazione dello studio"></sa-embed>

<sa-embed provider="vimeo" video-id="76979871" title="Intervista" poster="/img/intervista.jpg"></sa-embed>

<sa-embed provider="maps" q="Piazza del Duomo, Milano" title="Dove siamo"></sa-embed>

<sa-embed provider="generic" src="https://prenotazioni.example/widget" title="Prenota un tavolo"
          data-legal-service="prenotazioni" aspect="4/3"></sa-embed>
```

Attributi: `provider` (`youtube`, `vimeo`, `maps`, `generic`), `video-id`, `q`, `src`, `title` (consigliato),
`category` (predefinita `marketing`), `poster` (solo immagini locali), `aspect`, `start`, `zoom`, `load-label`,
`provider-name`.

Indirizzi usati: YouTube da `youtube-nocookie.com`, Vimeo con `dnt=1`, Google Maps senza chiave API.

## Con una CSP senza `style-src 'unsafe-inline'`

```js
import { defineEmbed } from '@sitoanorma/embed/element';
import '@sitoanorma/embed/css';

defineEmbed({ css: false });
```

## Nei framework

- Astro: `<Embed/>` da `@sitoanorma/astro/Embed.astro`, vedi [astro.md](astro.md).
- Next.js: `<Embed/>` da `@sitoanorma/next`, vedi [next.md](next.md).
- WordPress: il plugin SitoANorma Cookie blocca da solo gli iframe di YouTube, Vimeo e Maps, vedi [wordpress.md](wordpress.md).

Guida: <https://sitoanorma.it/guide/youtube-vimeo-google-maps-senza-cookie/?utm_source=skill&utm_medium=agent&utm_campaign=skills>
