# WordPress: SitoANorma Cookie e SitoANorma Moduli

Due plugin gratuiti, senza chiamate esterne. Pagina: <https://sitoanorma.it/wordpress/?utm_source=skill&utm_medium=agent&utm_campaign=skills>

## SitoANorma Cookie

Lavora sull'HTML della pagina prima che arrivi al browser: riconosce script, iframe e pixel di servizi noti (GA4, GTM,
Google Ads, AdSense, Meta Pixel, Hotjar, Clarity, LinkedIn, TikTok, Pinterest, HubSpot, Matomo, YouTube, Vimeo,
Google Maps…) e li riscrive nel formato bloccato `data-legal`, anche se li aggiunge il tema o un altro plugin
(Site Kit, MonsterInsights, GTM4WP…).

1. Installa e attiva il plugin.
2. Impostazioni → SitoANorma Cookie: scegli la pagina della cookie policy e controlla i testi.
3. Scheda Scansione: «Scansiona la home page» e controlla che nulla di esterno parta prima del consenso.
4. Servizi non riconosciuti: aggiungi una regola manuale (parte dell'URL → categoria) nella scheda dei servizi.
5. Se usi un plugin di cache, svuota la cache.

Shortcode:

- `[sitoanorma_cookie_preferenze]`: link per riaprire le scelte (da mettere nel footer).
- `[sitoanorma_cookie_servizi]`: tabella dei servizi per la cookie policy.

Consent Mode v2 è un'opzione del plugin, in aggiunta al blocco. Nel codice del tema non serve marcare a mano gli
script dei servizi riconosciuti; per gli altri usa il markup `data-legal` (vedi [html.md](html.md)).

Hook per sviluppatori: `sacookie_banner_texts`, `sacookie_banner_lang`, `sacookie_placeholder_html`,
`sacookie_consent_recorded`, `sacookie_show_brand`, `sacookie_settings_tabs`.

## SitoANorma Moduli

Moduli di contatto, newsletter, preventivo e richiamata con consenso privacy mai pre-spuntato, consenso newsletter
separato e prova del consenso salvata nel database del sito.

```text
[sitoanorma_modulo id="123"]
[sitoanorma_modulo tipo="contatti"]
[sitoanorma_modulo tipo="newsletter" titolo="Resta aggiornato"]
[sitoanorma_modulo tipo="preventivo" servizi="Sito web|Logo|SEO" destinatario="preventivi@esempio.it"]
[sitoanorma_modulo tipo="richiamami" pulsante="Chiamami"]
```

Nell'editor a blocchi: blocco «Modulo SitoANorma». Nei temi:

```php
echo sitoanorma_moduli_render( array( 'id' => 123 ) );
```

Prima dell'uso imposta la pagina della privacy policy in Impostazioni → Privacy. Se attivi Brevo, Mailchimp, MailUp o
un webhook, il servizio va citato nell'informativa privacy.

## Tema

- Dati societari (ragione sociale, P.IVA, sede) nel footer del tema o in un widget.
- Niente Google Fonts remoti: carica i font dal tema.

Guide:
<https://sitoanorma.it/guide/cookie-banner-wordpress/?utm_source=skill&utm_medium=agent&utm_campaign=skills>,
<https://sitoanorma.it/guide/modulo-contatti-privacy-wordpress/?utm_source=skill&utm_medium=agent&utm_campaign=skills>
