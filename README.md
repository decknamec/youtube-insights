# YouTube Insights — Corporate-LLM Skill

Ein **Agent-Skill** im Claude/Codex-`SKILL.md`-Format. Gib einen YouTube-Video- oder
Kanal-Link, und der Skill erstellt per Websuche eine kompakte **Insight-Card**:
Video-Stats, Kanal-Stats (Abonnenten, Gesamt-Views, Video-Anzahl, Beitrittsdatum)
sowie bestes (meistgesehenes), erstes (ältestes) und neuestes Video.

- **Kein API-Key, kein Script** — reine Web-Recherche.
- Portables Format: `SKILL.md` (YAML-Frontmatter + Markdown-Body) + `references/`.
- Importierbar in Corporate-LLM über den externen Skill-Import (GitHub-URL).

## Struktur

```
youtube-insights/
├── SKILL.md                 # Frontmatter (name, description, triggers) + Instruktionen
└── references/
    └── output-format.md     # Vorlage für die Insight-Card
```

## Nutzung

In Corporate-LLM den Skill importieren (GitHub-URL dieses Repos), dann im Chat den
Skill auslösen und einen YouTube-Link mitgeben.

## Limits

Abonnenten sind YouTube-gerundet; exakte Zahlen lägen nur über die YouTube Data API
vor (bewusst nicht in v1). „Erstes Video" ist per Websuche der unzuverlässigste
Datenpunkt — der Skill benennt das offen, statt zu raten.

## Lizenz

MIT — siehe [LICENSE](./LICENSE).
