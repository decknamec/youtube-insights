# Output-Format: YouTube Insight-Card

Rendere das Ergebnis als kompakte Card. **Felder ohne Beleg weglassen** — kein Platzhalter,
keine geratene Zahl. Fehlende Best-effort-Felder sind normal.

Legende: `[R]` required (wenn Link gültig), `[O]` optional/nur bei Beleg.

```
📺 YouTube Insights — <Kanalname> (@<handle>)        [R: Kanalname]

🎬 Video (nur bei Video-Link)
   Titel        <Titel>                              [R]
   Views        <Views, gerundet wie YouTube>        [R]
   Likes        <Likes>                              [O]
   Länge        <mm:ss> · veröffentlicht <Datum>     [R: Datum]

📊 Kanal
   Abonnenten   <gerundet, z. B. 1,2 Mio.>           [R]
   Videos       <Anzahl>                             [O]
   Gesamt-Views <ausgewiesener Kanalwert>            [O]
   Seit         <Beitrittsdatum laut „Über"-Tab>     [O]
   ⌀ Views      <Näherung> (rechnerisch, kein YouTube-Wert)   [O]

🏆 Bestes Video    <Titel> — <Views>                 [O]
🥚 Erstes Video    <Titel> — <Datum>                 [O, nur eindeutig belegt]
🆕 Neuestes Video  <Titel> — <Datum>                 [O]

Stand: <Datum des Abrufs>
Quellen: <Links zu den genutzten Seiten>
```

## Regeln
- Sprache des Nutzers (Default: Deutsch).
- Gerundete Zahlen wie auf YouTube — keine erfundene Präzision.
- `[O]`-Felder nur mit Beleg; sonst Zeile komplett weglassen.
- Drittquellen (z. B. Social Blade) als solche kennzeichnen.
- `Stand:` und `Quellen:` sind Pflicht, sobald Zahlen ausgegeben werden.
- Bei nicht zugänglichem Video: statt der Video-Sektion klar „Video nicht zugänglich" +
  was stattdessen ermittelbar war.
