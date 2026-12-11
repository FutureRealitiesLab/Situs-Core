# Changelog

Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/). Versionen von `addons/situs_core/plugin.cfg`. Die Tags `v1.0.0` und `v1.1.0` sind noch nicht gesetzt.

## [Unreleased]

### Controller-Interface neu (2026-12-11)
- `player/hand_hud.gd` neu (`@tool`): reiner Text auf festem Zeichenraster (41 × 15, monospaced) mit Rahmen aus Box-Drawing-Zeichen. Felder: FPS, Display (2 Zeilen wie eine Konsole: Warnungen rot, Hinweise, Meldungen 4 s), Status, magic, COLOR (Farbfläche), BRUSH (nur mit `modul_sketch`), SUPER JUMP und PASSTHRU (Indikator blau/grau), 4 Server-Slots (aktueller fett und blau). Tastenhinweise werden beim Halten zum Haltebalken. Plan und Layout: `docs/plan_controller_hud.md`.
- Hellgraue Linie entlang des Stabs, das Panel klappt in 0,5 s seitlich auf, sobald es zum Kopf zeigt (Winkel 35°/55°, rechte Hand gespiegelt). Im Editor aufgeklappt mit Beispieldaten (`preview_open`, `preview_sample`).
- `xr_player.tscn`: `Hud` je Hand ist jetzt ein `Node3D` mit `hand_hud.gd`, `Warning` entfällt.
- `xr_player.gd`: neue API `set_hud_field()`, `hud_log()`, `set_hud_warning()`, `set_hud_note()`, `set_hud_status()`. `set_hud_entry()` bleibt als Brücke. `modul_sketch` setzt `brush` über `set_hud_field()`.
- Setting `situs_core/standalone/enabled` (Standard aus): Trigger (Brille) und Q/E (PC) starten den Standalone-Modus nur noch damit.

### Passthrough sperrt Super Jump (2026-12-09)
- Bei aktivem Passthrough erkennt `xr_player.gd` keinen Sprung (Hocke, Hochspringen), das HUD zeigt "SUPER JUMP blocked" und die rote Warnung entfällt.

### Serverauswahl (2026-12-09)
- `NetworkManager`: `server_list()`, `select_server()`, `switch_to_next_server()`, Signal `servers_changed`, `server_name`, gemerkter Server in `user://situs_servers.cfg`. `ServerDiscovery` sucht dauerhaft (langsam nach dem Verbinden), Server ohne Antwort fallen nach 7 s aus der Liste, Antwort enthält `own_name`.
- `xr_player`: HUD-Zeile "Server (hold Y/B to select)" an beiden Controllern, Y/B lang = nächster Server, kurz = neue Farbe (beim Loslassen).
- Startmenü: CLIENT / SERVER / SERVER + CLIENT, Servername-Feld, Argumente `--server [--local] [--name=<Name>]`, `--client=<IP>`, `--solo` (`--lan` entfällt).

### Phase 1 (2026-12-02)
- **Modul `modul_sketch`:** gemeinsames Zeichnen. Trigger zeichnet in der Spielerfarbe (beide Hände), Stick links/rechts ändert die Strichstärke auch während des Strichs (2 bis 50 mm), der berührte Strich wird rot, Grip löscht ihn für alle, Server-Button *Delete all sketches*. Band-Shader (unbeleuchtet), ENet-Kanal 2, Late Join, Codec mit 7 Byte je Punkt, Obergrenze `situs_core/sketch/max_points`.
- **Interface als Szene:** Stab (`ControllerMesh`, beide Hände exakt 12°), `Hud` und `Warning` je Hand in `xr_player.tscn`, im 3D-Editor einstellbar. Das Zeichenwerkzeug liest Lage und Größe des Stabs von dort. Die Kugel (Strichstärke) sitzt mit der Mitte Radius plus 1 cm vor dem Stabende.
- **Tasten getauscht:** X/A = Super Jump (Standard `ax_touch`, Long-Press, Sprung selbst nur körperlich), Y/B = neue Spielerfarbe (`by_touch`). HUD-Texte angepasst. Eigene Werte im Setting *Jump → Button* gelten weiter.
- Rote Warnzeile am Controller, solange Super Jump an ist (zeilenweise umbrochen).
- Serversuche: der erste gefundene Server gewinnt, die feste IP nur als Rückfall. Die Verbindungstafel zeigt während der Suche "Searching for server ...".
- Avatar-Ringe doppelseitig (`CULL_DISABLED` für alle Ringe).

### Hinzugefügt
- Server-HUD zeigt die Spielerfarbe je Client als Farbblock statt als Hex-Wert.
- Controller-HUD zeigt die geglättete Bildrate. `set_hud_entry()` für Projekteinträge.
- Super Jump muss freigeschaltet werden: Sprungtaste lange halten (Setting *Jump → Hold S*, Standard 1,2 s) schaltet ein und aus, kurzes Tippen springt. Auch der Körpersprung wirkt nur dann. Setting *Jump → Requires Activation* (Standard an). Neues lokales HUD am linken Controller (`player/hand_hud.gd`, `set_entry()` für spätere Infos und Menüs). Nur XR, PC-Spieler springen weiter mit der Leertaste.
- Standalone: nur noch per Trigger (VR), Name über Setting *Standalone → Label*, neues Signal `SceneManager.standalone_changed`. Verbindet sich später doch ein Server, endet der Standalone-Modus.
- Todo: Der Boost-Sprung soll erst im Spiel freigeschaltet werden (Toggle), Details folgen.
- Serversuche im LAN: Clients finden den Server per UDP-Broadcast (Port 7778) und verbinden sich selbst, das Startmenü am PC trägt den gefundenen Server ins IP-Feld ein. Setting *Network → Discovery* (Standard an). Die feste IP wird bevorzugt, wenn sie antwortet, und dient als Rückfall.
- PC-Versionen: Startmenü mit IP-Feld (zuletzt benutzte IP in `user://situs_client.cfg`), Button *Als Spieler lokal*, *Einzelspieler* (startet denselben Programmcode als minimierten Server-Prozess und verbindet sich als Spieler mit 127.0.0.1, standardmäßig nur lokal, Häkchen *Für andere im LAN öffnen*) und *Als Server starten*. Startparameter nach `--`: `--server [--local]`, `--client=<IP>`, `--solo [--lan]`. `GameState.local_only` bindet den ENet-Server an 127.0.0.1.
- Boost-Sprung für PC-Spieler auf der Leertaste (`fps_player.gd`): nur der Kopf hebt ab, der Körper bleibt am Boden. Die Sprunglogik liegt jetzt in `player/jump_boost.gd` und wird von XR- und FPS-Spieler genutzt.
- Hinweis im Blickfeld beim Tastendruck zeigt jetzt Hand, Aktionsname und aktives OpenXR-Profil.
- Boost-Sprung überarbeitet: Aufstieg wie ein Wurf (1,2 s, läuft nach oben aus), Höhe 4 m, Herabsinken 6,8 s. Neue Settings *Situs Core → Jump → Button* (Sprungtaste, Standard `by_button`) und *Show Button Names* (zeigt den Namen der gedrückten Taste im Blickfeld).
- Kontrolle: Beim Drücken einer Controller-Taste blitzt der eigene Controller-Quader kurz weiß auf.
- Sprung auf beiden Controllern (Setting *Button*, Standard seit 2026-12-02 `ax_touch`, X/A). `by_touch` (Y links, B rechts) würfelt die eigene Spielerfarbe neu (`NetworkManager.request_random_color()`, Server verteilt an alle). Anzeigetexte (Menü, Server-HUD, Verbindungstafel, Tastenhinweis) sind jetzt englisch. Das Server-HUD zeigt zusätzlich die Ack-Zeit je Client, wenn das Modul modul_data_channel vorhanden ist.
- Server-HUD (oben rechts) listet die verbundenen Clients mit ID, Spielerfarbe, RTT, Paketverlust und IP (aus ENet, ohne zusätzlichen Datenverkehr), Aktualisierung einmal pro Sekunde.
- Menü: Die Buttons heißen *Client mit Verbindung zu <IP>* (folgt dem IP-Feld) und *Client mit Verbindung zu 127.0.0.1*. `jump_boost.gd.uid` nachgetragen.
- Brillentest 2026-11-11: Die Focus Vision meldet das Profil `touch_controller` (nicht `vive_focus3_controller`). Ankommende Aktionen, beidseitig: `ax_touch`, `by_touch`, `trigger_click`, `grip_click`, `primary_click` (Thumbstick-Druck); links zusätzlich `menu_button`, rechts öffnet das Vive-Menü (keine Godot-Aktion). `ax_button` und `by_button` kommen nicht an. Deshalb ist die Sprungtaste jetzt standardmäßig `by_touch` (rechte Hand, im Test bestätigt), die Auswahl enthält auch `by_touch` und `ax_touch`. *Show Button Names* ist standardmäßig aus (Project Settings → Situs Core → Jump).
- Boost-Sprung: B-Taste (rechts) oder Hocke und Hochspringen hebt die eigene Sicht auf einstellbare Höhe (Project Settings *Situs Core → Jump*: Höhe 5 m, Aufstieg 0,4 s, Gleiten 5 s) und gleitet langsam zurück, in der Luft gesperrt. Der Körper des Avatars bleibt am Boden, die Ringsäule streckt sich bis zum Kopf, Ringe kommen mit der Höhe dazu (`max_ring_spacing`, `max_rings`). Kein Netzwerk-Ereignis nötig. Fallbacks der Erkennung: `docs/JUMP_FALLBACKS.md`.

### Entfernt
- Gedämpfter Schleppen-Modus (`TrailMode.DAMPED`, `damping_bottom`, `damping_curve`): Die lineare Schleppe passt.
- Erster Sprung-Ansatz mit Ghost und RPC (siehe Git-Historie).

### Hinzugefügt
- Sprung: Rückmeldung für den Springenden selbst (Vibration beider Controller). Mit `jump_debug` zeigt ein Hinweis im Blickfeld Anstieg, Sprung und den Namen jeder gedrückten Taste.
- Controller in Spielerfarbe (Avatar und eigene Controller). Controller werden nur gezeigt, wenn sie aktiv getrackt sind (ausgeschaltete lagen in der Raummitte).
- Sprung: zusätzlicher Auslöser per Controller-Taste (Project Setting `situs_core/avatar/jump_button`, Standard `by_button`), Körpererkennung neu (Anstieg und Abstieg des Kopfes, ohne Hocke und ohne Wartezeit). Schleppe dreimal länger (`lazy_follow_rate` 1.0).
- Lokale Controller im XR-Spieler sind jetzt Quader (wie im Avatar) statt Kugeln. Sprung-Erkennung überarbeitet (funktioniert mit Tracking-Raum am Boden oder am Kopf, Log mit `jump_debug`).
- Avatar `avatar_dynamic_cone` nach dem Vorbild von Spatial Encounters (Lizenz in `docs/THIRD_PARTY.md`): lineare Schleppe mit trägem Bodenpunkt (`trail_mode`, der gedämpfte Modus bleibt zum Vergleich), flache unbeleuchtete Bänder (`flat_rings`), Farbverlauf (`color_gradient`).
- Sprung-Effekt: Erkennung (Hocke, dann Hochspringen) in `xr_player.gd`, RPC `send_jump()`, Avatar fliegt und wächst, ein durchsichtiger Geist bleibt an der echten Position. Project Setting `situs_core/avatar/jump_enabled`.
- Avatar `avatar_dynamic_cone`: Kopfkugel mit Brillen-Würfel davor (Blickrichtung), Controller als Quader (`update_hands()`). `NetworkManager.send_player_state()` überträgt optional zwei Controller-Posen und eine Tracking-Maske. **Die RPC-Signatur hat sich geändert: alle Geräte müssen denselben Stand haben.**
- `docs/INSTALL.md` (Einrichtung auf neuem Rechner, Skript-Inhalt, Referenz für Focus 3/Vision) und `tools/setup_android.ps1`.
- `docs/plan.md` (Stand und TODO-Liste), `docs/HI3_MIGRATION_PLAN.md` und `.html` (Plan für die spätere Umstellung von Hyper-Irrealismus III, dort wird bis dahin nichts geändert).
- `docs/ai-chat-log.md` (Entwicklungsprotokoll) und dieser Changelog.
- Hinweis in der README: Der Standard `127.0.0.1` für die Server-IP funktioniert auf der Brille nicht.

### Geändert
- `.gitignore`: `build/` (APK-Ausgabe) wird ignoriert.
- README gekürzt und auf `docs/INSTALL.md` verwiesen. Die Herkunft aus Hyper-Irrealismus III steht als Fußnote.

### Entfernt
- Veraltete HI-III-Dokumente aus `docs/`: `ARCHITECTURE.md`, `design_teams.md`, `dev_team.md`, `venue_team.md` (Godot 4.6, Szenen-Teams, Meta Quest). Sie liegen in der Git-Historie.

### Meilenstein 2026-10-30
- Im Einsatz bestätigt (MatLab_CommTest): Brillen verbinden sich im Netzwerk mit dem Server, Avatare sind sichtbar, MATLAB-Daten werden verteilt.

## [1.1.0]

### Hinzugefügt
- Project Settings unter *Situs Core*: `network/server_ip`, `room/width_m`, `room/length_m`, `room/rotation_deg` (Zugriff über `SitusSettings`). Die Werte stehen in `project.godot` und gelten im Editor wie in der APK.
- Raumdrehung wird auf den XR-Ursprung angewendet, nicht auf die Szenen. Die Spielfläche wird aus Breite und Länge erzeugt.
- `scene_provider`, `request_scene()` und das Signal `scene_step_requested` im `SceneManager`.

### Geändert
- `NetworkManager.server_ip` liest die Einstellung statt eines festen Werts.
- `plugin.gd` trägt die Einstellungen ein und registriert die Autoloads der Module.

### Behoben
- Parse-Fehler im Plugin (Variant-Inferenz bei `var key := ...`).

## [1.0.0]

### Hinzugefügt
- Eigenes Repo, aus Hyper-Irrealismus III extrahiert (gefilterte Historie, kein Fork). Branch `dist` enthält nur `addons/situs_core/` für git subtree.
- Optionales Modul `modul_scene_loop` (Registry, Timer, Auto-Wechsel). Ohne Module läuft eine Szene (`situs_core/default_scene`).
- `.gd.uid`-Dateien werden committet, damit UIDs im geteilten Plugin stabil sind.
- `export_presets.cfg.template` (Preset „Android – HTC Focus 3“).

### Geändert
- Godot 4.7, nur GL Compatibility.
- `SYSTEM/` heißt jetzt `addons/situs_core/`.
- `openxr/startup_alert=false`, damit am PC ohne Headset kein Dialog erscheint.

### Entfernt
- Meta Quest (Preset, Plugin-Optionen, Action-Map-Profil).
