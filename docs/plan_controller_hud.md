# Plan: Controller-HUD neu

Stand 2026-12-11. Abgestimmt im Chat, **umgesetzt** (Schritte 1 bis 5, am PC gerendert und getestet), Brillentest offen. Betrifft nur das HUD an den Controllern, die Server-Menüs (Spatial Insights, `M`, `T`, `G`) kommen später.

## Inhalt

- [Ziel](#ziel)
- [Layout](#layout)
- [Felder](#felder)
- [Display (Konsole)](#display-konsole)
- [Lage und Aufklappen](#lage-und-aufklappen)
- [Technik](#technik)
- [API](#api)
- [Dateien](#dateien)
- [Weitere Änderungen](#weitere-änderungen)
- [Schritte](#schritte)
- [Später](#später)

## Ziel

- Reiner Text, monospaced, Rahmen aus Box-Drawing-Zeichen.
- **Feste Felder:** Jede Information hat ihren Platz (Zeile, Spalte). Nichts springt. Ein leerer Wert lässt das Feld leer.
- Beide Hände zeigen dasselbe (by design: Die Vive-Controller haben keine Wechselakkus, einer kann gerade laden).
- Toggles haben einen Indikator: blau = an, grau = aus.
- Sprache Englisch.
- Die Szene lässt sich in `xr_player.tscn` im Editor ansehen (aufgeklappt, mit Beispieldaten).

## Layout

41 Zeichen breit (Innenbreite 39), 15 Zeilen. Mitteltrenner auf Spalte 20 (gezählt ab 0).

```
┌─ INFO ────────────────────── FPS  72 ─┐
│ > ⚠ Super Jump: risk of dizziness!    │
│ >   crouch and jump for super jump    │
├───────────────────┬───────────────────┤
│ Status: connected │ magic: S3v0       │
├───────────────────┼───────────────────┤
│ COLOR ██   [Y/B]  │ BRUSH 10mm [Stick]│
├───────────────────┴───────────────────┤
│ SUPER JUMP hold [X/A]   ● active      │
│ PASSTHRU   hold [Grip]  ○ inactive    │
├───────────────────────────────────────┤
│ SERVER     hold [Y/B]  to change      │
│ ▸ HTW-Lab         │   192.168.100.120 │
│   ·               │   ·               │
└───────────────────┴───────────────────┘
```

Die genauen Spalten stehen in `FIELDS` und `_frame_rows()` in `player/hand_hud.gd`.

Farben: Rahmen und Text hellgrau/weiß, Warnungen rot, Indikator `●` blau (an), `○` grau (aus), aktueller Server fett und blau, `██` in Spielerfarbe.

## Felder

| Feld | Inhalt | Anmerkung |
|---|---|---|
| FPS | `FPS 72` im oberen Rahmen | immer sichtbar |
| Display | 2 Zeilen, siehe unten | Meldungen und Warnungen |
| Status | `connected`, `searching`, `offline`, `frozen` | Core setzt die Verbindung, Projekt kann `frozen` setzen |
| magic | `S3v0`, bei mehreren `S3v0 +1` | vom Projekt gesetzt, leer ohne Projekt |
| COLOR | `██` in Spielerfarbe, Hinweis `[Y/B]` (antippen) | |
| BRUSH | Strichstärke, Hinweis `[Stick]` | nur mit `modul_sketch`, sonst bleibt das Feld leer |
| SUPER JUMP | Hinweis `hold [X/A]`, Indikator | `● active`, `○ inactive`, `○ blocked` (grau, solange Passthrough an ist) |
| PASSTHRU | Hinweis `hold [Grip]`, Indikator | `● active`, `○ inactive` |
| SERVER | Kopfzeile `hold [Y/B]  to change` | eigene Zeile, die Liste folgt direkt ohne Trennlinie |
| Server-Slots | 4 Slots (2 × 2) | Name, ohne Name die IP. Zu lang: mit `…` gekürzt. Aktueller Server: `▸`, fett, blau. Mehr als 4: letzter Slot `+2 more`, der aktuelle bleibt immer sichtbar. Keine Server: `searching …` im ersten Slot. Freie Slots: `·` |

**Haltebalken:** Keine eigene Zeile. Solange eine Taste gehalten wird, wird ihr Hinweis zum Balken: `hold [X/A]` → `▕████░░░░▏` (beide 10 Zeichen). Gilt ebenso für `hold [Grip]` und für `hold [Y/B]` in der Server-Kopfzeile.

## Display (Konsole)

- 2 Zeilen mit `> `, verhält sich wie eine Konsole: Eine neue Meldung schiebt die älteste hinaus.
- **Meldungen** (weiß) verschwinden nach 4 s.
- **Warnungen** (rot) bleiben, solange ihr Zustand gilt (z. B. Super Jump an), und haben Vorrang vor Meldungen.
- Eine Meldung ist eine Zeile (bis 37 Zeichen), längere werden gekürzt.
- **Hinweise** (weiß) bleiben wie Warnungen stehen und kommen direkt nach den Warnungen. Solange der Super Jump an ist: Zeile 1 `⚠ Super Jump: risk of dizziness!`, Zeile 2 `crouch and jump for super jump`. Dann ist für normale Meldungen kein Platz, sie erscheinen erst wieder danach (sofern sie noch nicht abgelaufen sind).
- Beispiele für Meldungen: `connected: HTW-Lab`, `connection lost`, `switching server …`, `passthrough on (alpha)`, `passthrough not supported [...]`.
- Projekte schreiben ebenfalls hinein.

## Lage und Aufklappen

- Der Stab liegt links und läuft von oben nach unten, die Zeilen laufen quer zum Stab.
- Eine **hellgraue Linie** liegt entlang des Stabs am Rand des Panels und ist immer sichtbar.
- Beim Drehen des Handgelenks (Panel zeigt zum Kopf) klappt das Panel **seitlich vom Stab weg** auf, in 0,5 s mit Ease-Out, zurück genauso.
- Linke Hand: Panel klappt nach rechts auf. Rechte Hand: gespiegelt nach links (zur Körpermitte). Inhalt gleich.
- **Auslöser:** Winkel zwischen der Vorderseite des Panels und der Richtung zum Kopf. Auf unter etwa 35°, zu über etwa 55° (Hysterese gegen Flackern). Jede Hand für sich. Winkel und Dauer als `@export`.
- **Größe:** Höhe etwa wie der Stab (15 cm), dafür `pixel_size` kleiner als heute (Zeichenhöhe etwa 7 mm statt 11 mm). Einstellen im Editor, prüfen auf der Brille.

## Technik

- **Label3D auf einem Zeichenraster.** Label3D kann (auch in Godot 4.8) kein BBCode, also eine Farbe und eine Schrift je Label. Ein Label trägt Rahmen und festen Text (hellgrau), darüber liegen eigene Label3D für Werte, Blau, Rot, Fett und die Farbfläche. Position = Spalte × Zeichenbreite, Zeile × Zeilenhöhe.
  - Vorteil gegenüber SubViewport mit RichTextLabel: scharfe Schrift (MSDF), kein zusätzlicher Renderpass je Hand, passt zum GL-Compatibility-Renderer.
  - Ein Zeichen mit abweichender Breite verschiebt nur sein eigenes Label, nicht die Zeile.
- **Schrift (Stand jetzt):** `SystemFont` mit der Liste Cascadia Mono, JetBrains Mono, DejaVu Sans Mono, Consolas, Droid Sans Mono, Noto Sans Mono, monospace. Unter Windows (Editor) greift Cascadia Mono, dort sind alle Zeichen außer `⚠` enthalten (`⚠` kommt aus einer Systemschrift, steht deshalb in einem eigenen Feld). Fett: `FontVariation` mit `variation_embolden`. **Offen:** eine OFL-Schrift (Cascadia Mono oder JetBrains Mono) in `player/fonts/` mitliefern und in `font` eintragen, damit die Brille dieselbe Schrift hat. Die Windows-Kopie von Cascadia darf dafür nicht genommen werden (Microsoft-Lizenztext), nur die OFL-Version aus dem Release.
- **Leerzeichen:** Godot rundet die Breite von Leerzeichen auf ganze Pixel (Cascadia bei 32 px: 19 statt 18,75). Der Rahmen wird deshalb in Stücken ohne Leerzeichen gesetzt, jedes an seiner Spalte. Die Zeichenbreite wird über 100 Zeichen gemittelt.
- **Aufklappen:** `Panel` (Node3D) mit Pivot an der Linie, Skalierung quer zum Stab von 0 auf 1 per Tween.
- **Editor:** Das HUD-Skript ist `@tool` und baut das Raster auch im Editor. Exports: `preview_open` (aufgeklappt zeigen), `preview_sample` (Beispieldaten: 3 Server, Jump an, Warnung, halber Balken).

## API

| Aufruf | Wirkung |
|---|---|
| `set_field(key, text)` | Wert in ein festes Feld (`fps`, `status`, `magic`, `brush`, ...) |
| `set_toggle(key, state)` | Indikator: an, aus, gesperrt |
| `set_servers(list, current)` | Server-Slots mit Hervorhebung |
| `set_progress(key, t)` | Hinweis wird zum Haltebalken, `t` von 0 bis 1, negativ = Hinweis zurück |
| `set_hint(key, text)` | Tastenhinweis (`jump`, `passthrough`, `server`) |
| `set_color(color)` | Farbfläche COLOR |
| `log_message(text)` | Meldung ins Display (4 s) |
| `set_warning(key, text)` | Warnung ins Display, bleibt bis leerer Text |
| `set_note(key, text)` | Hinweis ins Display nach den Warnungen, bleibt bis leerer Text |

**Für Projekte und Module** (am `XRPlayer`, gehen an beide Hände): `set_hud_field(key, text)` (z. B. `magic`, `brush`), `hud_log(text)`, `set_hud_warning(key, text)`, `set_hud_note(key, text)`, `set_hud_status(text)` (z. B. `frozen`, leer = Verbindungsstatus). `set_hud_entry()` bleibt als Brücke: bekannte Felder gehen ins Feld, alles andere als Meldung ins Display.

## Dateien

Alles in situs-core, danach `dist` bauen und in Spatial Insights `git subtree pull`.

| Datei | Änderung |
|---|---|
| `player/hand_hud.gd` | neu: Raster, Felder, Display, Aufklappen, `@tool` |
| `player/xr_player.tscn` | je Hand `Hud` → `Line`, `Panel` (Lage im Editor einstellbar) |
| `player/fonts/` | offen: OFL-Schrift mitliefern (siehe Technik) |
| `player/xr_player.gd` | Felder statt Textbau, Winkel-Logik fürs Aufklappen, Meldungen ins Display |
| `modules/modul_sketch/sketch_tool.gd` | `brush` über `set_field` |
| `docs/THIRD_PARTY.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/plan.md` | nachziehen |

## Weitere Änderungen

- **Standalone vorerst deaktiviert (umgesetzt):** neues Setting `situs_core/standalone/enabled` (Standard `false`). Aus: Trigger (Brille) und Q/E (PC) starten keinen Standalone-Modus, die Verbindungstafel zeigt keinen Hinweis mehr. **Folge für Spatial Insights:** Der Direktmodus hängt dort am Standalone (`simulation_relay.gd`, `standalone_changed`). Wer ihn braucht, setzt im Projekt `situs_core/standalone/enabled=true`.
- Die alte Hinweisanzeige `_show_button_info` (Tastenname und Profil im Blickfeld) prüfen, ob sie noch gebraucht wird.

## Schritte

Stand: 1 bis 5 umgesetzt (Schrift als Systemschrift), 6 am PC (gerenderte Testbilder, Kopfloser Test von `xr_player.tscn`), Brillentest offen, 7 Doku in situs-core.

1. Schrift einbinden, Zeichen prüfen.
2. `hand_hud.gd` mit Raster und Vorschau im Editor, Szene `xr_player.tscn` umbauen. **Prüfpunkt:** Layout im Editor ansehen.
3. Aufklappen per Winkel, Linie.
4. `xr_player.gd` und `sketch_tool.gd` auf die API umstellen, Display-Meldungen, Haltebalken.
5. Standalone-Setting.
6. Am PC testen (zweite Instanz, Editor), dann APK und Brillentest: Lesbarkeit, Größe, Winkel, beide Hände.
7. Doku, `dist`, Subtree in Spatial Insights. Spatial Insights setzt `magic` und `frozen`.

## Später

- Grafik der Tastenbelegung als **SVG** (skaliert, Text bleibt editierbar, GitHub zeigt sie an, Godot importiert SVG als Textur). PNG nur als Export für Folien.
- Server-Menüs (Spatial Insights) im selben Stil.
