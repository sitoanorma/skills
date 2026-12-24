# GA4 e Google Tag Manager con Consent Mode v2

Regole:

1. Il default di Consent Mode (tutto negato) deve arrivare **prima** di ogni tag Google, inline nell'`<head>`, mai con
   `defer` o da un bundle.
2. Consent Mode non sostituisce il blocco: gtag.js e GTM vanno comunque marcati con `data-legal-category`.
3. Con `googleConsentMode: true` il banner invia `consent update` a ogni scelta; se trova già il default nel
   `dataLayer` non lo invia una seconda volta.

## HTML

```html
<head>
  <!-- 1. default negato, subito -->
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('consent', 'default', {
      ad_storage: 'denied', ad_user_data: 'denied', ad_personalization: 'denied',
      analytics_storage: 'denied', functionality_storage: 'denied', personalization_storage: 'denied',
      security_storage: 'granted', wait_for_update: 500
    });
  </script>
  <!-- 2. il banner -->
  <script>
    window.legalConsentConfig = {
      policyVersion: '2026-12-01',
      cookiePolicyUrl: '/cookie-policy',
      googleConsentMode: true,
      services: [{ id: 'google-analytics', name: 'Google Analytics 4', category: 'analytics',
                   provider: 'Google Ireland Ltd',
                   cookies: [{ name: '_ga', duration: '2 anni' }, { name: '_ga_*', duration: '2 anni' }] }]
    };
  </script>
  <script src="/js/cookie-banner.min.js"></script>
  <!-- 3. GA4, bloccato fino al consenso -->
  <script type="text/plain" data-legal-category="analytics" data-legal-service="google-analytics"
          data-legal-src="https://www.googletagmanager.com/gtag/js?id=G-XXXX"></script>
  <script type="text/plain" data-legal-category="analytics" data-legal-service="google-analytics">
    gtag('js', new Date());
    gtag('config', 'G-XXXX');
  </script>
</head>
```

## Generare il default lato server

```js
import { consentDefaultSnippet } from '@sitoanorma/cookie-banner';
const js = consentDefaultSnippet({ waitForUpdate: 500 }); // stringa JavaScript, da mettere in <script nonce="…">
```

## Corrispondenza delle categorie

- `analytics` → `analytics_storage`
- `marketing` → `ad_storage`, `ad_user_data`, `ad_personalization`
- `preferences` → `functionality_storage`, `personalization_storage`

## Google Tag Manager

GTM carica a sua volta altri tag: trattalo come `marketing` (così lo classifica l'autoMark di `@sitoanorma/astro`) e
blocca lo snippet `gtm.js` allo stesso modo. Il `<noscript>` con l'iframe `ns.html` di GTM va tolto: non passa dal
consenso. Nei framework:

- Astro: `consentMode: true` nell'integrazione, vedi [astro.md](astro.md).
- Next.js: `<SitoanormaConsent consentMode/>` e `<ConsentScript/>`, vedi [next.md](next.md).
- WordPress: opzione Consent Mode del plugin SitoANorma Cookie, vedi [wordpress.md](wordpress.md).

Guida: <https://sitoanorma.it/guide/google-analytics-4-consent-mode-v2/?utm_source=skill&utm_medium=agent&utm_campaign=skills>
