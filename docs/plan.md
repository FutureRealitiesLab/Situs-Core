# Situs Core: Plan und TODO

Stand 2026-12-02. Version im Repo: 1.1.0 (noch nicht getaggt). Phase 1 (Interface, Sketching, Serversuche) ist umgesetzt, lokal committet und noch nicht gepusht.

**Meilenstein 2026-10-30:** In Spatial_Insights läuft Situs Core auf den Brillen im Netzwerk. Ein Server verteilt MATLAB-Daten, die Brille verbindet sich über die konfigurierte Server-IP und sieht die zweite Brille.

## Stand

- Repo extrahiert aus Hyper-Irrealismus III (gefilterte Historie), Godot 4.7, nur GL Compatibility.
- Plugin `addons/situs_core/` über Branch `dist` per git subtree einbindbar.
- Optionales Modul `modul_scene_loop`. Ohne Module läuft eine Szene (`situs_core/default_scene`).
- Einstellungen in den Project Settings: Server-IP, Raumbreite und -länge, Rotation (am XR-Ursprung).
- Setup-Skript und Anleitung: `tools/setup_android.ps1`, `docs/INSTALL.md`.
- Erster echter Einsatz: Spatial Insights (Repo `Spatial_Insights`, ehemals MatLab_CommTest, `main`). Dort ist ein Datenkanal-Modul entstanden, das später hierher wandert.

**Auf Hardware bestätigt:** Verbindung Brille ↔ Server über die Server-IP aus den Project Settings, Avatare, Datenverteilung (in Spatial Insights), Controller als Quader in Spielerfarbe, lineare Schleppe, Körpersprung (Hocke, Hochspringen).

**Noch nicht geprüft:** Rotationsvorzeichen, Android-Override der Server-IP, Betrieb mit 4 und 8 Brillen, das Setup-Skript im Situs-Repo (nur Syntax geprüft, das Original aus Spatial Insights lief), Sprungtaste B (Tastenname), Gefühl des überarbeiteten Boost-Sprungs.

## TODO-Liste

### Nach den Tests in Spatial_Insights

Siehe `Spatial_Insights/docs/plan.md`. Davon hängen hier ab:

- [x] Test mit 2 Brillen im Netzwerk bestanden (2026-10-30).
- [ ] Multiplayer-Test mit 4 und 8 Brillen bestanden.
- [ ] Rotationsvorzeichen und Android-Override bestätigt, Texte in `README.md` angepasst.
- [ ] Tags `v1.0.0` und `v1.1.0` setzen, `dist` neu bauen (`git subtree split --prefix=addons/situs_core -b dist`, danach pushen).
- [ ] Uncommittete Änderung an `project.godot` klären (committen oder verwerfen).

### Setup und Dokumentation

- [ ] `tools/setup_android.ps1` auf einem frischen Rechner komplett durchlaufen lassen.
- [ ] Das Skript nur an einer Stelle pflegen. Die Fassung in Spatial_Insights ist neuer (gemeinsamer Debug-Keystore `tools/debug.keystore`), die Situs-Fassung erzeugt noch einen eigenen Schlüssel. Aktuell gibt es Kopien in Situs und in Spatial_Insights. Idee: Kopie im Plugin, Projekte rufen sie auf.
- [x] Kurze Architekturbeschreibung für Situs: `docs/ARCHITECTURE.md` (2026-12-02).

### Neue Module und Funktionen

- [ ] `modul_data_channel` aus Spatial_Insights übernehmen: Ordner nach `addons/situs_core/modules/`, Eintrag in `MODULE_AUTOLOADS` in `plugin.gd`, README ergänzen.
- [ ] Jitter-Puffer im Datenkanal (Serverzeit liegt im Frame).
- [ ] Einstellungen anderer Module im Editor registrieren (z. B. `sim/udp_port`, `sim/udp_on_clients`).
- [ ] Weitere Module (Liste im README ergänzen).

### Hardware

- [x] **Server automatisch im LAN finden** (2026-11-25): `networking/server_discovery.gd`, Client sendet Broadcast auf UDP 7778, Server antwortet. Setting *Network → Discovery*, feste IP als Vorzug und Rückfall. Am PC getestet, auf der Brille noch zu prüfen.
- [x] **Serverauswahl in VR** (umgesetzt 2026-12-09, ungetestet; Aufgabe vom 2026-12-02): gefundene Server (`NetworkManager.found_servers()`) als Liste anzeigen und per Controller auswählen, **letzten Server merken** und beim nächsten Start bevorzugen (z. B. in `user://`).
- [ ] **Interface überarbeiten** (nächste Aufgabe 2026-12-09): Controller-HUD (`xr_player.tscn`, `hand_hud.gd`) und PC-Startmenü einheitlich und übersichtlich gestalten. Zeilen: FPS, Farbe, Server, Passthrough, Super Jump, Strichstärke, Warnung. **Controller-HUD umgesetzt (2026-12-11):** [plan_controller_hud.md](plan_controller_hud.md) (Layout mit Rahmen, feste Felder, Display als Konsole, Aufklappen per Handgelenk, Standalone vorerst aus). Offen: Brillentest (Lesbarkeit, Größe, Winkel), OFL-Schrift mitliefern, Spatial Insights setzt `magic` und `frozen`. Server-Menüs folgen später.
- [ ] **Serverauswahl und Passthrough auf der Brille testen** (APK 1.261209.7): Serverliste mit zwei Servern, Wechsel per Y/B lang, gemerkter Server; Passthrough per Grip lang (`XR_HTC_passthrough`, Einstellung im Projekt). Beides umgesetzt, nicht getestet.
- [ ] **Deckkraft auf Flächen:** Das Alpha des Farbverlaufs wirkt nur in Volumen und Schnitten, Höhen- und 2D-Flächen haben Sortierfehler (Versuche und Ideen in `Spatial_Insights/docs/ARCHITECTURE.md`, Abschnitt Alpha und Transparenz). Liegt im Projekt, nicht im Core.
- [ ] **Physischen Raum neu einmessen** (rein physische Aufgabe, kein Code). Marker-Ausrichtung: `docs/plan_marker_ausrichtung.md`, später.
- [ ] **Elevator** (nächste Aufgabe): Alternative oder Variante zum Super Jump (`player/jump_boost.gd`, Settings `jump/*`). Bedienung und Verhalten noch festzulegen.
- [x] **Sprung freischaltbar** (Long-Press auf X/A, HUD am Controller als Szene). Auf der Brille bestätigt. Y/B ist die Spielerfarbe. `touch` reagiert schon auf einen aufliegenden Daumen.
- [ ] Pico 4 Ultimate: Export-Preset und Plugin-Support (Vendors-Plugin).
- [ ] Marker-Ausrichtung der Brillen (`docs/plan_marker_ausrichtung.md`).

### Migration

- [ ] Hyper-Irrealismus III auf Situs umstellen (Plan: `docs/HI3_MIGRATION_PLAN.md`). Bewusst zurückgestellt, HI-III bleibt bis dahin unverändert.


### Avatar (Cone-Avatar, Paket für sich)

Stand 2026-10-30: Kopfkugel mit Brillen-Würfel, Controller als Quader in Spielerfarbe (nur sichtbar, wenn aktiv getrackt, blitzen bei Tastendruck weiß auf), lineare Schleppe mit trägem Bodenpunkt, flache unbeleuchtete Ringe mit Farbverlauf, Boost-Sprung. Controller-Farbe und Schleppe auf der Brille bestätigt. Der gedämpfte Schleppen-Modus ist entfernt.

- [x] Kopf bleibt eine Kugel (abstrahierter Kopf), davor sitzt ein Würfel als Brille (HMD), damit man die Blickrichtung sieht (`avatar_dynamic_cone.gd`).
- [x] Controller als Quader (15 × 4 × 4 cm) in Spielerfarbe, übertragen über `send_player_state` (zwei Posen plus Tracking-Maske), nur sichtbar wenn aktiv getrackt. Auf der Brille bestätigt. Die RPC-Signatur hat sich geändert, alle Geräte brauchen denselben Stand.
- [x] Schleppe nach dem Vorbild von Spatial Encounters (`lazy_follow_rate` 1.0), flache Bänder (`flat_rings`), Farbverlauf (`color_gradient`). Auf der Brille bestätigt, gedämpfter Modus entfernt.
- [x] Controller-Quader blitzt bei Tastendruck weiß auf (Kontrolle, nur lokal).
- [x] **Boost-Sprung umgesetzt** (`xr_player.gd`, `start_boost()`): Auslöser Sprungtaste (Standard B, nur rechter Controller, einstellbar) oder Hocke und Hochspringen. Eigene Sicht: Aufstieg wie ein Wurf (1,2 s, Energie läuft nach oben aus) auf 4 m, danach langsames Herabsinken (6,8 s, zusammen rund 8 s Flug), in der Luft gesperrt. Andere sehen die Person hochspringen: der unterste Ring bleibt am echten Boden (Kollisionsschutz), die Ringe sind bis zum Kopf gestaffelt, mit der Höhe kommen Ringe dazu. Gilt auch für den eigenen Körper beim Hinunterschauen. Einstellungen: Project Settings *Situs Core → Jump* (Ein/Aus, Höhe, Aufstieg, Gleiten, Taste, Tastennamen anzeigen).
- [ ] **Test nächste Session (Boost-Sprung):**
  - Körpersprung (Hocke, Hochspringen) löst aus (bestätigt, Gefühl der Bewegung wurde überarbeitet: prüfen, ob Aufstieg und Sinken jetzt realistisch wirken, ggf. Höhe, Aufstieg und Gleiten in den Settings nachstellen).
  - Sprungtaste: `by_button` kommt auf der Focus Vision nicht an (Profil `touch_controller`, nur `ax_touch`, `by_touch`, `trigger_click`, `grip_click`, `primary_click`). Standard ist jetzt `by_touch` (im Test bestätigt). Hinweistext ist standardmäßig aus.
  - Die Flugzeit „… sek" in der Anforderung war abgeschnitten, 8 s sind angenommen: Gefühl prüfen.
  - Andere Brille: Stauchung der Ringsäule bei 4 m Höhe und der Ringanzahl (`max_ring_spacing`, `max_rings`) beurteilen.
  - Fallbacks für die Körpererkennung: `docs/JUMP_FALLBACKS.md`.
- [ ] Explodierender Ring als Effekt (aus Spatial Encounters, `explodingRing.js`): ein Ring dehnt sich aus und verblasst, z. B. beim Beitritt oder Sprung.
- Quelle und Lizenz der Vorlage: `docs/THIRD_PARTY.md`.

### PC-Versionen (Situs-Seite)

Plan und Logik: `Spatial_Insights/docs/plan_pc_versionen.md`.

- [x] Boost-Sprung auf Leertaste für den FPS-Spieler (gemeinsame Komponente `player/jump_boost.gd`). Ungetestet.
- [x] Startmenü am PC: CLIENT, SERVER, SERVER + CLIENT (immer LAN), Servername-Feld, Titel Spatial Insights. Ungetestet.
- [x] Startparameter `--server [--local] [--name=<Name>]`, `--client=<IP>`, `--solo`. Ungetestet.
- [x] Server lokal gebunden (`GameState.local_only`). Ungetestet.
- [ ] Test PC: Einzelspieler startet Server minimiert und verbindet, Sprung auf Leertaste, Beenden schließt den Server-Prozess, PC-Client und Brille sehen sich.
- [ ] Automatische Server-Suche im LAN (siehe Hardware).

### Neue Module (werden in Spatial_Insights integriert)

Beide sind eigene Module unter `addons/situs_core/modules/` und brauchen Controller-Posen aus dem Avatar-Paket. Ansätze existieren in anderen Projekten.

- [ ] **Objekte greifen, skalieren, rotieren, repositionieren** (zuerst die Simulationskörper aus Spatial_Insights). Zustand muss für alle Brillen synchron sein.
- [x] **Kollaboratives Sketching** (2026-12-02, `modul_sketch`): Zeichnen, Verteilen, Late Join, Löschen. Mit einer Brille getestet. Offen: Test mit mehreren Brillen, Framerate bei vielen Strichen, Speichern (mit dem Buffer-File).

### Branches

- `main`: Entwicklung.
- `dist`: wird aus `addons/situs_core/` mit `git subtree split` erzeugt und kann nicht in `main` gemergt werden. Projekte ziehen daraus per subtree.