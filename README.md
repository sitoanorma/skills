<p align="center">
  <a href="https://sitoanorma.it/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=skills">
    <img src="https://raw.githubusercontent.com/sitoanorma/cookie-banner/main/.github/logo.svg" alt="SitoANorma" width="72" height="72">
  </a>
</p>

<h1 align="center">sitoanorma/skills</h1>

<p align="center">
  La skill per agenti AI di <a href="https://sitoanorma.it/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=skills"><strong>SitoANorma</strong></a>,<br>
  per creare e modificare siti italiani con banner cookie, consenso, embed, moduli e footer fatti bene.
</p>

English: [README.en.md](README.en.md)

La skill `sitoanorma` insegna agli agenti di programmazione (Claude Code, Codex, Cursor e altri) cosa serve a un sito
di un'attività italiana e come ottenerlo con i pacchetti SitoANorma, a codice visibile:

- checklist: banner con «Rifiuta» pari ad «Accetta», blocco preventivo, cookie e privacy policy, «Preferenze cookie»,
  P.IVA e dati societari nel footer, moduli con consenso, font locali, accessibilità di base;
- implementazione per [HTML](skills/sitoanorma/references/html.md), [Astro](skills/sitoanorma/references/astro.md),
  [Next.js](skills/sitoanorma/references/next.md), [WordPress](skills/sitoanorma/references/wordpress.md),
  [GA4 e Consent Mode v2](skills/sitoanorma/references/ga4-consent-mode.md) ed [embed](skills/sitoanorma/references/embed.md);
- lo [standard aperto `data-legal`](https://github.com/sitoanorma/data-legal) (bozza 0.1) per marcare banner, script bloccati, footer e moduli ([riferimento](skills/sitoanorma/references/data-legal.md));
- [norme da citare](skills/sitoanorma/references/normativa.md), errori frequenti e [verifica finale](skills/sitoanorma/references/verifica-e-link.md).

## Installazione

### Con `npx skills`

```sh
npx skills add sitoanorma/skills
```

### Claude Code

Come plugin:

```text
/plugin marketplace add sitoanorma/skills
/plugin install sitoanorma@sitoanorma
```

Oppure copia la cartella della skill:

```sh
git clone https://github.com/sitoanorma/skills.git
cp -r skills/skills/sitoanorma ~/.claude/skills/            # per tutti i progetti
cp -r skills/skills/sitoanorma .claude/skills/              # solo per il progetto corrente
```

### Codex e altri agenti

Copia [AGENTS.md](AGENTS.md) e la cartella `skills/sitoanorma/` nella radice del progetto, oppure aggiungi il
contenuto di `AGENTS.md` a quello che hai già.

## Struttura

```text
skills/sitoanorma/
  SKILL.md                 istruzioni principali
  references/              un file per stack, letto solo quando serve
```

## Nota legale

La skill è uno strumento tecnico, senza garanzie: non è una consulenza legale. La conformità del sito resta
responsabilità di chi lo gestisce; cookie policy, privacy policy e informative vanno fatte verificare da un
professionista.

## Licenza

[PolyForm Shield 1.0.0](LICENSE) © [Magazzini UFO](https://magazziniufo.it): codice visibile, uso libero nei propri siti e in quelli dei clienti, anche per
lavoro. Non si può usare per realizzare un prodotto concorrente, nemmeno gratuito.
