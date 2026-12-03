# Next.js con @sitoanorma/next

Pacchetto: [@sitoanorma/next](https://www.npmjs.com/package/@sitoanorma/next). Richiede Next.js 15 o 16 con App Router,
React 19 e Node 22.18 o successivo.

## Installazione

```sh
npm i @sitoanorma/next @sitoanorma/cookie-banner
# solo per <Embed/>:
npm i @sitoanorma/embed
```

## Layout radice

```tsx
// app/layout.tsx
import type { ReactNode } from 'react';
import { SitoanormaConsent, CookiePreferencesLink } from '@sitoanorma/next';

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="it">
      <head>
        <SitoanormaConsent
          consentMode
          config={{ policyVersion: '2026-12-01', cookiePolicyUrl: '/cookie-policy', theme: 'class' }}
        />
      </head>
      <body>
        {children}
        <footer>
          <CookiePreferencesLink />
        </footer>
      </body>
    </html>
  );
}
```

`<SitoanormaConsent/>` è un componente server: scrive inline config e default di Consent Mode, poi carica il banner dal
bundle. Con una CSP a nonce passa `nonce={nonce}` (anche a `<ConsentScript/>`). Non usare `next/script` per i tracker.

## Script di terze parti: `<ConsentScript/>`

```tsx
// app/analytics.tsx
import { ConsentScript } from '@sitoanorma/next';

export function Analytics({ id, nonce }: { id: string; nonce?: string }) {
  return (
    <>
      <ConsentScript category="analytics" service="google-analytics" nonce={nonce}
                     src={`https://www.googletagmanager.com/gtag/js?id=${id}`} />
      <ConsentScript category="analytics" service="google-analytics" id="ga4-config" nonce={nonce}>
        {`gtag('js', new Date()); gtag('config', '${id}');`}
      </ConsentScript>
    </>
  );
}
```

Elenca i servizi in `config.services` di `<SitoanormaConsent/>`, così compaiono nelle preferenze:

```tsx
services: [{
  id: 'google-analytics', name: 'Google Analytics 4', category: 'analytics', provider: 'Google Ireland Ltd',
  cookies: [{ name: '_ga', duration: '2 anni' }, { name: '_ga_*', duration: '2 anni' }],
}]
```

## `useConsent()` nei componenti client

```tsx
'use client';
import { useConsent } from '@sitoanorma/next';

export function MappaOLink() {
  const { ready, has, open, set } = useConsent();
  if (!ready) return null;
  if (has('preferences')) return <Mappa />;
  return (
    <p>
      La mappa usa Google Maps. <button onClick={() => set({ preferences: true })}>Mostra la mappa</button>{' '}
      <button onClick={open}>Preferenze</button>
    </p>
  );
}
```

## Footer ed embed

```tsx
import { CompanyInfo, CookiePreferencesLink, Embed } from '@sitoanorma/next';
import '@sitoanorma/embed/css'; // una volta, nel layout

<CompanyInfo name="Rossi" legalForm="S.r.l." vat="01234567890" address="Via Roma 1, 20100 Milano (MI)"
             rea="MI-1234567" capital="10.000 € i.v." pec="rossi@pec.it" as="address" />

<Embed provider="youtube" videoId="dQw4w9WgXcQ" title="Presentazione" />
```

## Font

Usa `next/font/google` o `next/font/local`: i file vengono serviti dal sito, non da Google.

Guida: <https://sitoanorma.it/guide/cookie-banner-nextjs/?utm_source=skill&utm_medium=agent&utm_campaign=skills>
