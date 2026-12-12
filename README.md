# Projektfortschritt für die Projektstatus-Seiten

Kleines Widget, das auf jeder Projektstatus-Seite in Notion als Embed zeigt, wie weit das Projekt ist. Ein Segment pro Fahrplan-Schritt, kein Datum.

## Aufbau

- `index.html` ist das Widget. Es ändert sich normalerweise nie.
- `daten/<kennung>.json` ist der Stand einer Kundin. Diese Dateien werden jeden Freitag ersetzt.

## Datenschutz

Das Repo ist öffentlich. Deshalb gilt:

- keine Namen, auch keine Vornamen, weder im Dateinamen noch in der Datei
- jede Kundin bekommt eine zufällige Kennung (10 Zeichen, Kleinbuchstaben und Ziffern)
- in die Datei kommen nur Schrittnamen, erledigt ja/nein, optional die Phase und das Datum des Stands
- die Zuordnung Kennung → Kundin steht nur intern in Notion, nie hier

## Format einer Datei

```json
{
  "stand": "2026-12-04",
  "schritte": [
    { "name": "Kick-off Session", "status": "erledigt" },
    { "name": "Raumplanung", "status": "inArbeit" },
    { "name": "Vision / Moodboard", "status": "naechstes" },
    { "name": "3D Renderings", "status": "offen" }
  ]
}
```

Die Reihenfolge in der Datei ist die Reihenfolge im Balken (sortiert nach „Nr“ im Fahrplan). Status aus dem Notion-Fahrplan:

| Fahrplan | Datei | Im Balken |
|---|---|---|
| Erledigt | `erledigt` | grün gefüllt |
| In Arbeit | `inArbeit` | grün umrandet, hellgrün gefüllt, steht oben als „Gerade in Arbeit“ |
| Als Nächstes | `naechstes` | weiß mit grünem Rand, steht unten als „Danach“ |
| Geplant | `offen` | grau |

Optional `"pause": true` bei einer Pause wie der Winterpause. Ist sie in Arbeit, steht sie oben immer an erster Stelle.

Optional pro Schritt `"phase": "Phase 1: Konzept"`. Dann zeigt der Balken die Phasen getrennt an (z. B. bei Premium L).

## In Notion einbinden

Auf der Projektstatus-Seite `/embed` tippen und diese Adresse einfügen:

`https://<github-name>.github.io/fortschritt/?k=<kennung>`

Höhe des Embeds auf ca. 180 px ziehen.

## Wöchentliches Update

1. Fahrplan-Abgleich in Notion fertig machen.
2. Danach den Export ziehen und in „Wöchentliche Updates“ ablegen.
3. Claude erstellt daraus die neuen Dateien in `daten/`.
4. Dateien hochladen (Add file → Upload files) und speichern. Nach ein paar Minuten ist der neue Stand sichtbar.

## Projektende

Datei der Kundin löschen und das Embed von der Seite nehmen, wenn die Seite depubliziert wird.
