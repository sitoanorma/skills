# HTML statico con @sitoanorma/cookie-banner

Pacchetto: [@sitoanorma/cookie-banner](https://www.npmjs.com/package/@sitoanorma/cookie-banner) (0.20).
Nessuna dipendenza, nessuna richiesta esterna.

## Installazione

```sh
npm i @sitoanorma/cookie-banner
```

Copia `dist/cookie-banner.min.js` tra i file statici del sito (consigliato, nessun CDN), oppure:

```html
<script src="https://cdn.jsdelivr.net/npm/@sitoanorma/cookie-banner@0/dist/cookie-banner.min.js"></script>
```

Build disponibili: `cookie-banner.min.js` (logo e credito SitoANorma), `cookie-banner.neutral.min.js` (aspetto neutro,
senza logo), `cookie-banner.esm.js` (`import { init } from '@sitoanorma/cookie-banner'`), `cookie-banner.css`.

## Configurazione

Nell'`<head>`, prima di ogni script di terze parti:

```html
<script>
  window.legalConsentConfig = {
    policyVersion: '2026-12-01',   // cambiala quando cambi la cookie policy
    cookiePolicyUrl: '/cookie-policy',
    privacyPolicyUrl: '/privacy',
    services: [
      { id: 'google-analytics', name: 'Google Analytics 4', category: 'analytics',
        provider: 'Google Ireland Ltd', policy: 'https://policies.google.com/privacy',
        cookies: [{ name: '_ga', duration: '2 anni' }] }
    ]
  };
</script>
<script src="/js/cookie-banner.min.js"></script>
```

Opzioni utili: `look` (`'sitoanorma'` o `'neutral'`), `theme` (`'auto'`, `'light'`, `'dark'`, `'class'` con
`darkSelector`, predefinito `'html.dark'`), `brand` (`'sitoanorma'` o `'none'`), `reopenButton`
(`'bottom-left'`, `'bottom-right'`, `{ position, label: false }`, `false`), `lang` (`'it'`/`'en'`), `texts`,
`googleConsentMode`, `maxAgeMonths` (predefinito 6), `categories`, `record` (URL per salvare la prova del consenso).
Elenco completo: [README](https://github.com/sitoanorma/cookie-banner#opzioni).

## Blocco di script ed embed

Marca gli elementi con la categoria; restano inerti finché la categoria non è accettata:

```html
<script type="text/plain" data-legal-category="analytics" data-legal-service="google-analytics"
        data-legal-src="https://www.googletagmanager.com/gtag/js?id=G-XXXX"></script>

<iframe data-legal-category="marketing" data-legal-service="youtube" title="Video"
        data-legal-src="https://www.youtube-nocookie.com/embed/VIDEO"></iframe>
```

Categorie: `preferences`, `analytics`, `marketing`. I cookie tecnici (`necessary`) non chiedono consenso. Se non trova
categorie (né in `categories`, né in `services`, né negli elementi marcati) il banner non compare.

Per video e mappe con segnaposto curato vedi [embed.md](embed.md).

## Preferenze cookie nel footer

Con `reopenButton: false` aggiungi un link, perché il visitatore deve poter cambiare idea:

```html
<a href="#" data-legal-action="reopen">Preferenze cookie</a>
```

## Dati societari nel footer

Usa il markup dello standard `data-legal` (lo stesso generato dai componenti Astro e Next):

```html
<address data-legal="company-info">
  <span data-legal-field="name">Rossi</span> <span data-legal-field="legal-form">S.r.l.</span>
  · P.IVA <span data-legal-field="vat">01234567890</span>
  · Sede legale <span data-legal-field="address">Via Roma 1, 20100 Milano (MI)</span>
</address>
```

## API ed eventi

```js
legalConsent.get();                    // scelta valida attuale o null
legalConsent.has('analytics');         // true solo con scelta valida e categoria consentita
legalConsent.set({ analytics: true });
legalConsent.open();                   // apre le preferenze
legalConsent.reset();                  // cancella la scelta

document.addEventListener('legal:consent', (e) => console.log(e.detail.categories));
```

## Colori

```css
.lc { --lc-accent: #0b6e4f; --lc-accent-hover: #095c42; --lc-radius: 0; --lc-font: inherit; }
```
