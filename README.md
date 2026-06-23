<div align="center">

# 📺 YouTube Insights

### Ein YouTube-Link rein, eine faktenbelegte Insight-Card raus.

Video- und Kanal-Statistiken, recherchiert per Websuche.<br>
Kein API-Key, kein Script, keine Geheimnisse.

<p>
  <img alt="Skill youtube-insights" src="https://img.shields.io/badge/skill-youtube--insights-155DFC?style=flat-square&logo=youtube&logoColor=white">
  <img alt="Format SKILL.md" src="https://img.shields.io/badge/format-SKILL.md-155DFC?style=flat-square&logo=markdown&logoColor=white">
  <img alt="Kein API-Key noetig" src="https://img.shields.io/badge/API%20key-keiner-2EA043?style=flat-square">
  <img alt="Lizenz MIT" src="https://img.shields.io/badge/lizenz-MIT-155DFC?style=flat-square">
  <a href="https://corporatellm.de"><img alt="Gebaut fuer Corporate-LLM" src="https://img.shields.io/badge/gebaut%20f%C3%BCr-Corporate--LLM-155DFC?style=flat-square"></a>
</p>

<a href="#-import-in-corporate-llm">Import</a> &nbsp;·&nbsp; <a href="#-was-du-bekommst">Funktionen</a> &nbsp;·&nbsp; <a href="#-format--corporate-llm">Format</a> &nbsp;·&nbsp; <a href="https://corporatellm.de">Corporate-LLM ↗</a>

</div>

---

Du gibst dem Skill einen YouTube-Video- oder Kanal-Link. Er recherchiert per Websuche und antwortet mit einer kompakten Card: Kennzahlen zum Video, zum Kanal und zu dessen meistgesehenem, ältestem und neuestem Upload. Jede Zahl ist belegt, nichts wird geraten. Fehlt ein Wert sauber belegbar, lässt der Skill ihn weg statt ihn zu erfinden.

## ✨ So sieht das Ergebnis aus

```text
📺 YouTube Insights — Kurzgesagt – In a Nutshell (@kurzgesagt)

🎬 Video
   Titel        The Egg – A Short Story
   Views        38 Mio. · 👍 1,9 Mio.
   Länge        08:34 · veröffentlicht 06.11.2019

📊 Kanal
   Abonnenten   24,1 Mio.
   Videos       210
   Gesamt-Views 3,1 Mrd.
   Seit         09.07.2013

🏆 Bestes Video    The Egg – A Short Story · 38 Mio.
🥚 Erstes Video    How The Stock Exchange Works · 09.07.2013
🆕 Neuestes Video  What Happens If You Never Sleep · 03.06.2026

Stand: 23.06.2026 · Quelle: youtube.com/@kurzgesagt
```

<sub>Beispielhafte Card mit illustrativen Werten. Die echten Zahlen kommen zum Abrufzeitpunkt aus der Recherche.</sub>

## 🎯 Was du bekommst

| Feld | Was die Card zeigt |
| :-- | :-- |
| 🎬 **Video** | Titel, Views, Likes, Länge, Veröffentlichungsdatum |
| 📊 **Kanal** | Abonnenten, Video-Anzahl, Gesamt-Views, Beitrittsdatum |
| 🏆 **Bestes Video** | meistgesehener öffentlicher Upload |
| 🥚 **Erstes Video** | ältester Upload, nur wenn eindeutig belegt |
| 🆕 **Neuestes Video** | jüngster sichtbarer Upload |
| 🧭 **Quellen & Stand** | jede Kernzahl mit Quelle und Snapshot-Datum |

Akzeptierte Links: `youtube.com/watch`, `youtu.be`, `/shorts/`, `/live/`, `/@handle`, `/channel/UC…`, `/c/`, `/user/`. Reine Playlists und Nicht-YouTube-Links werden mit einem klaren Hinweis abgelehnt.

## 📥 Import in Corporate-LLM

**Variante A · per GitHub-URL**

1. In Corporate-LLM den Skill-Import öffnen.
2. Diese Repo-URL einfügen: `https://github.com/decknamec/youtube-insights`
3. Importieren. Der Skill erscheint in deiner Bibliothek.

**Variante B · als lokales Bundle**

1. Repo als ZIP laden (**Code → Download ZIP**) oder klonen.
2. In Corporate-LLM über den lokalen Skill-Import hochladen.

**Danach im Chat nutzen**

> youtube analyse https://youtu.be/…

Skill auslösen, Link mitgeben, Card erhalten.

## 🗂 Repo-Struktur

```text
youtube-insights/
├── SKILL.md                 # Frontmatter (name, description, triggers) + Anleitung
├── references/
│   └── output-format.md     # Vorlage und Feldregeln für die Insight-Card
├── README.md
└── LICENSE                  # MIT
```

## 🧩 Format & Corporate-LLM

`SKILL.md` ist das portable Agent-Skill-Format von Claude und Codex: ein YAML-Frontmatter (`name`, `description`, `triggers`), ein Markdown-Body mit der Anleitung und ein optionaler `references/`-Ordner für Vorlagen. Genau dieses Format liest der externe Skill-Import von **[Corporate-LLM](https://corporatellm.de)** ein, der tenant-isolierten KI-Plattform für Teams.

Dieses Repo ist bewusst eine **reine Instruktionsdatei**: kein ausführbares Script, kein API-Key, kein Secret. Damit eignet es sich als sauberer Referenz- und Importfall, sowohl per GitHub-URL als auch per lokalem Upload.

→ Mehr zur Plattform: **[corporatellm.de](https://corporatellm.de)**

## ⚠️ Grenzen, ehrlich benannt

- **Abonnenten** sind von YouTube gerundet. Exakte Zahlen lägen nur über die YouTube Data API vor, die diese Version bewusst nicht nutzt.
- **„Erstes Video"** ist per Websuche der unzuverlässigste Datenpunkt. Lässt es sich nicht eindeutig belegen, bleibt das Feld leer statt geraten zu werden.
- **Private, altersbeschränkte oder gelöschte** Videos können fehlen oder veraltete Werte zeigen.
- Alle Zahlen sind ein Snapshot zum Abrufzeitpunkt, deshalb steht `Stand:` auf jeder Card.

## 📄 Lizenz

MIT, siehe [LICENSE](./LICENSE).

<div align="center">
<sub>Teil des Corporate-LLM Skill-Ökosystems · <a href="https://corporatellm.de">corporatellm.de</a></sub>
</div>
