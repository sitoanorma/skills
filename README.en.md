<p align="center">
  <a href="https://sitoanorma.it/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=skills">
    <img src="https://raw.githubusercontent.com/sitoanorma/cookie-banner/main/.github/logo.svg" alt="SitoANorma" width="72" height="72">
  </a>
</p>

<h1 align="center">sitoanorma/skills</h1>

<p align="center">
  The AI agent skill by <a href="https://sitoanorma.it/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=skills"><strong>SitoANorma</strong></a>,<br>
  for building and editing Italian websites with a proper cookie banner, consent, embeds, forms and footer.
</p>

Italiano: [README.md](README.md)

The `sitoanorma` skill teaches coding agents (Claude Code, Codex, Cursor and others) what a website for an Italian
business needs and how to get there with the source-available SitoANorma packages:

- checklist: "Reject" as prominent as "Accept", prior blocking, cookie and privacy policy, "Cookie preferences" link,
  VAT number and company details in the footer, forms with consent, local fonts, basic accessibility;
- implementation for [HTML](skills/sitoanorma/references/html.md), [Astro](skills/sitoanorma/references/astro.md),
  [Next.js](skills/sitoanorma/references/next.md), [WordPress](skills/sitoanorma/references/wordpress.md),
  [GA4 and Consent Mode v2](skills/sitoanorma/references/ga4-consent-mode.md) and [embeds](skills/sitoanorma/references/embed.md);
- the open [`data-legal` standard](https://github.com/sitoanorma/data-legal) (0.1 draft) for marking up banners, blocked scripts, footers and forms ([reference](skills/sitoanorma/references/data-legal.md));
- [laws to cite](skills/sitoanorma/references/normativa.md), common mistakes and [final checks](skills/sitoanorma/references/verifica-e-link.md).

The skill content is in Italian, because it targets Italian websites.

## Installation

### With `npx skills`

```sh
npx skills add sitoanorma/skills
```

### Claude Code

As a plugin:

```text
/plugin marketplace add sitoanorma/skills
/plugin install sitoanorma@sitoanorma
```

Or copy the skill folder:

```sh
git clone https://github.com/sitoanorma/skills.git
cp -r skills/skills/sitoanorma ~/.claude/skills/            # all projects
cp -r skills/skills/sitoanorma .claude/skills/              # current project only
```

### Codex and other agents

Copy [AGENTS.md](AGENTS.md) and the `skills/sitoanorma/` folder into the project root, or append `AGENTS.md` to your
existing one.

## Legal note

The skill is a technical tool with no warranty and is not legal advice. The site owner remains responsible for
compliance; cookie policy, privacy policy and notices should be reviewed by a professional.

## License

[PolyForm Shield 1.0.0](LICENSE) © [Magazzini UFO](https://magazziniufo.it): source available, free to use on your own sites and on your clients' sites, including
paid work. You may not use it to build a competing product, not even a free one.
