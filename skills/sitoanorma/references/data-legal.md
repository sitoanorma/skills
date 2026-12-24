# Standard `data-legal` 0.1

Bozza pubblica. Attributi HTML per marcare le parti legali del sito, così banner, scanner e agenti le riconoscono.
Specifica completa: <https://github.com/sitoanorma/data-legal/blob/main/SPEC.md>. Usali sempre, anche con un banner diverso da SitoANorma.
Lo standard dichiara, non certifica: non dire all'utente che gli attributi rendono il sito conforme.

## Nell'`<head>`

```html
<meta name="legal-standard" content="0.1">
```

## Script ed embed bloccati fino al consenso

```html
<script type="text/plain" data-legal-category="analytics" data-legal-service="google-analytics"
        data-legal-src="https://www.googletagmanager.com/gtag/js?id=G-XXXX"></script>
<script type="text/plain" data-legal-category="analytics" data-legal-service="google-analytics">
  window.dataLayer = window.dataLayer || []; function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date()); gtag('config', 'G-XXXX');
</script>

<iframe data-legal-category="marketing" data-legal-service="youtube" title="Video di presentazione"
        data-legal-src="https://www.youtube-nocookie.com/embed/VIDEO_ID"></iframe>
```

- `type="text/plain"` sugli script, **mai `src` sugli iframe**: usa `data-legal-src`.
- `data-legal-src`: solo indirizzi `http:`, `https:` o relativi; mai `javascript:` o `data:`.
- Quello che è `necessary` non si blocca.
- Script ES module: aggiungi `data-legal-type="module"`.
- Categorie: `necessary`, `preferences`, `analytics`, `marketing` (più valori separati da spazi = servono tutti).
- `data-legal-service`: id in minuscolo con trattini. Id comuni: `google-analytics`, `google-tag-manager`, `google-ads`,
  `meta-pixel`, `hotjar`, `microsoft-clarity`, `linkedin-insight`, `tiktok-pixel`, `matomo`, `plausible`, `hubspot`,
  `youtube`, `vimeo`, `google-maps`. Registro completo:
  <https://github.com/sitoanorma/data-legal/blob/main/services.json>.

## Comandi

Su `<button>` (mai `<div>`); solo `reopen` può essere un link.

```html
<button type="button" data-legal-action="reject">Rifiuta</button>
<button type="button" data-legal-action="accept">Accetta</button>
<a href="#" data-legal-action="reopen">Preferenze cookie</a>
```

Valori: `accept`, `reject`, `settings`, `save`, `close` (= rifiuta), `reopen`. Con un banner già pronto basta il
`reopen` nel footer: gli altri li scrive il banner.

## Link legali e dati dell'azienda

```html
<footer>
  <address data-legal="company-info">
    <span data-legal-field="name">Rossi</span> <span data-legal-field="legal-form">S.r.l.</span>
    · P.IVA <span data-legal-field="vat">01234567890</span>
    · Sede legale <span data-legal-field="address">Via Roma 1, 20121 Milano (MI)</span>
  </address>
  <a href="/privacy/" data-legal="privacy-policy">Privacy policy</a>
  <a href="/cookie/" data-legal="cookie-policy">Cookie policy</a>
</footer>
```

Campi: `name`, `legal-form`, `vat`, `tax-code`, `address`, `rea`, `capital`, `pec`, `email`, `phone`. Ruoli dei link:
`privacy-policy`, `cookie-policy`, `accessibility-statement`, `terms`, `legal-notes`, `whistleblowing`. Sulle pagine
stesse, metti il ruolo sul `<main>`. Un valore tuo, fuori dalla specifica, inizia con `x-`.

## Moduli

```html
<form data-legal-form="contact" method="post" action="/contatti">
  <label><input type="checkbox" name="privacy" required data-legal-consent="privacy">
    Ho letto l'<a href="/privacy/" data-legal="privacy-policy">informativa privacy</a></label>
  <label><input type="checkbox" name="newsletter" data-legal-consent="newsletter">
    Voglio ricevere la newsletter (facoltativo)</label>
</form>
```

Tipi di modulo: `contact`, `newsletter`, `order`, `booking`, `quote`, `signup`, `other`. Consensi: `privacy`,
`newsletter`, `marketing`, `profiling`, `third-parties`; mai spuntati, e solo `privacy` può essere obbligatorio.

## Dichiarazione dei servizi (facoltativa)

Lo stesso elenco della cookie policy, leggibile dai programmi:

```html
<script type="application/json" data-legal="cookie-declaration">
{ "v": "0.1", "updated": "2026-12-01",
  "services": [{ "id": "google-analytics", "name": "Google Analytics 4", "category": "analytics",
    "provider": "Google Ireland Ltd", "cookies": [{ "name": "_ga", "duration": "2 anni" }],
    "policy": "https://policies.google.com/privacy" }] }
</script>
```

## Leggere il consenso da JavaScript

```js
if (window.legalConsent?.has('analytics')) avviaStatistiche();
document.addEventListener('legal:consent', (e) => { if (e.detail.categories.analytics) avviaStatistiche(); });
```

API: `legalConsent.get()`, `.has(categoria)`, `.set({ … })`, `.reset()`, `.open()`. Eventi `legal:ready` (una volta) e
`legal:consent` (a ogni scelta). Non inventare altri metodi.

## Verifica

Incolla <https://github.com/sitoanorma/data-legal/blob/main/tools/inspect.js> nella console della pagina: elenca quello
che la pagina dichiara e i problemi di markup (pulsanti non `<button>`, caselle spuntate, iframe con `src`, servizi non
dichiarati, `reopen` mancante).
