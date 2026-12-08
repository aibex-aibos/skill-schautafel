# skill-schautafel

Paket von AIbex AIBOS mit dem Skill `schautafel`, Version 0.2.1.

Der Skill macht aus einem oder mehreren Themen eine **Schautafel**: eine erklärende Übersichtsgrafik mit Banner-Headline, Kacheln und einer Fußformel aus drei Wörtern. Er plant die Tafel mit dir als Gliederung, schreibt ein Prompt-Memo nach `@Prompt/` und übergibt es an den Skill `image-generation` (Paket `skill-image-generation`). Dieser lässt das Bild von Codex erzeugen, legt es mit derselben Nummer in `@Image/` ab, prüft es und zeigt es im Chat.

## Voraussetzungen

- ein Projekt in einem an AIbex AIBOS v0.7 gebundenen Vault (ein Ordner mit `@/`);
- `skill-image-generation` 0.1.x; es wird beim Holen als Abhängigkeit mitgeholt;
- für das automatische Erzeugen: die **ChatGPT-App** für macOS mit Codex (oder `codex` im `PATH`), angemeldet, mit eingeschalteter Bildgenerierung. Ohne Codex gilt die **Übergabe von Hand**: Du bekommst den Prompt in einer Kopierbox, erzeugst das Bild in ChatGPT und legst es in `@Image/` ab.

Jedes Bild verbraucht Kontingent des ChatGPT-Plans.

## Holen

```bash
aibos --fetch skill-schautafel
```

Der Skill ist ab dem nächsten Chat verfügbar.

## Aufruf

```
/schautafel Obst, Technik, Gesundheit
/schautafel Der Achtfache Pfad style=lotus, 1. Zeile: 1 Feld, 2. Zeile: 2 Felder, 3. Zeile: 3 Felder
/schautafel Wie ein Workspace synchronisiert im Messing-Stil, 2x3 Kacheln
/schautafel Onboarding in 3 Spalten, style=coach, 3:2
Welche Stile werden unterstützt?
```

- **Stil:** `style=<stil>`, „im <Stil>-Stil“ oder „als <Stil>-Tafel“. Ohne Angabe wählt der Skill den passenden Stil und begründet die Wahl in der Gliederung.
- **Kachelmatrix:** Zeilen × Spalten, z. B. „2x3 Kacheln“; „3 Spalten“ ist 1×3, „2 Zeilen“ ist 2×1; „Felder“, „Zellen“ und „Elemente“ bedeuten dasselbe wie „Kacheln“; auch „1. Zeile: 3 Felder, 2. Zeile: 2 Felder“. Ohne Angabe wählt der Skill die Anordnung.
- **Weitere Angaben:** ein Format („16:9“, „3:2“), „direkt“ (ohne Rückfrage zur Gliederung, wenn Stil und Kacheln genannt sind), „von Hand“ (ohne Codex).

## Stile

`neo`, `classic`, `sepia`, `atlas`, `photo`, `sketch`, `toy`, `coach`, `glass`, `origami`, `lotus`, `messing`. Jeder Stil bringt eine Stilvorlage mit (`skills/schautafel/stile/<stil>.jpg`), die beim Erzeugen angehängt wird. Einen unbekannten Stil kann der Skill nach Rückfrage improvisieren.

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.
