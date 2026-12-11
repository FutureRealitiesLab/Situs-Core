# Architektur von Situs Core

Kurzbeschreibung für Entwickler. Einrichtung: [INSTALL.md](INSTALL.md), Überblick: [README](../README.md), Aufgaben: [plan.md](plan.md). Stand 2026-12-02.

## Inhalt

- [Aufbau](#aufbau)
- [Autoloads](#autoloads)
- [Rollen und Netz](#rollen-und-netz)
- [Spieler und Interface](#spieler-und-interface)
- [Avatare](#avatare)
- [Module](#module)
- [Settings](#settings)
- [Szenen-Hooks](#szenen-hooks)
- [Subtree und dist](#subtree-und-dist)

## Aufbau

```text
addons/situs_core/
  plugin.gd              trägt Autoloads, Inputs und Settings ein
  core/                  main (Startmenü, Rollen), scene_manager, situs_settings, net_info_board
  networking/            game_state, network_manager (ENet, RPCs), server_discovery (Broadcast)
  player/                xr_player (+ .tscn), fps_player, jump_boost, hand_hud
  avatar/                remote_avatar, variants/ (Dynamic Cone u. a.)
  modules/               modul_scene_loop, modul_sketch (optional)
  templates/             scene_hooks.gd, team_scene.tscn (zum Kopieren)
```

## Autoloads

| Name | Datei | Aufgabe |
|---|---|---|
| `GameState` | `networking/game_state.gd` | Modus (Server, Spieler, XR), Spielerfarben je Peer-ID, Optionen wie `local_only` |
| `NetworkManager` | `networking/network_manager.gd` | ENet-Server und Client, Reconnect, Posen, Farben (`request_random_color`), Serversuche (`found_servers`) |
| `SceneManager` | `core/scene_manager.gd` | aktive Szene, Standalone-Modus, Szenensignal |
| `SceneLoop` | `modules/modul_scene_loop` | optional: mehrere Szenen nacheinander |
| `SketchManager` | `modules/modul_sketch` | optional: gemeinsames Zeichnen |

Das Plugin trägt sie ein, Module nur, wenn ihr Ordner existiert und `situs_core/modules/<name>` nicht `false` ist.

## Rollen und Netz

- **Server** (PC, Peer-ID 1), **Client** (Brille per OpenXR automatisch, PC-Spieler), **Standalone** (Brille ohne Server, nur per Trigger und nur mit Setting `standalone/enabled`, Standard aus).
- Transport ENet auf UDP 7777. **Kanäle:** 0 Posen und Standard-RPCs, 1 Simulationsdaten (Projekt-Modul `modul_data_channel`), 2 Skizzen (`modul_sketch`).
- **Serversuche und Serverauswahl:** Client sendet Broadcast auf UDP 7778, der Server antwortet mit Namen, Port und Projekt (`server_discovery.gd`). Die Suche läuft dauerhaft (nach dem Verbinden alle 2 s), Server ohne Antwort fallen nach 7 s aus der Liste (`servers_changed`). `NetworkManager.server_list()` liefert die Liste, `select_server()` und `switch_to_next_server()` wechseln (Verbindung wird getrennt und neu aufgebaut). Beim Start gilt: gemerkter Server (`user://situs_servers.cfg`), wenn er antwortet, sonst der erste gefundene, die feste IP (`situs_core/network/server_ip`) nur als Rückfall. Servername: `NetworkManager.server_name` (Menüfeld oder `--name=`). Startmenü am PC: CLIENT, SERVER, SERVER + CLIENT (Server-Prozess immer offen fürs LAN).
- **Late Join:** Der Server schickt Neuen den Stand (Farben, Skizzen, bei Projekten weitere Zustände) bei `peer_connected`.

## Spieler und Interface

- `xr_player.tscn` ist die **einzige Quelle** für die Controller: `LeftHand` und `RightHand` mit `ControllerMesh` (Stab, 12° geneigt) und `Hud` (Node3D, Skript `hand_hud.gd`, rechte Hand mit `grow_left`). Lage und Drehung stellt man im 3D-Editor ein, das Skript (`@tool`) baut Linie, Rahmen und Felder auch im Editor auf (Beispieldaten).
- `hand_hud.gd`: festes Zeichenraster (41 × 15), ein Label3D je Rahmenstück und je Feld. Display mit 2 Zeilen (Warnungen, Hinweise, Meldungen 4 s), Indikatoren, Haltebalken, 4 Server-Slots, Aufklappen per Winkel zum Kopf. `xr_player` reicht `set_hud_field()`, `hud_log()`, `set_hud_warning()`, `set_hud_note()`, `set_hud_status()` an beide Hände weiter. Details: [plan_controller_hud.md](plan_controller_hud.md).
- **Super Jump** (`jump_boost.gd`, `xr_player.gd`): Freischalten per Long-Press auf der Sprungtaste (Standard X/A, Setting `jump/button`, `jump/hold_s`), ausgelöst nur körperlich (Hocke, Hochspringen). Verlauf wie ein Wurf, Setting `jump/height_m`, `rise_s`, `glide_s`. Rote Warnung am Controller, solange er an ist.
- **Y/B (`by_touch`):** kurz antippen = neue Spielerfarbe (`NetworkManager.request_random_color()`, ausgelöst beim Loslassen), lange halten (Zeit wie `jump/hold_s`, Balken `#`) = nächster Server der Liste. HUD-Zeile "Server (hold Y/B to select)" an beiden Händen, aktueller Server mit `*`.
- **Passthrough** (`xr_player.gd`, Grip lange halten): schaltet `environment_blend_mode` auf Alpha-Blend (sonst Additiv), `transparent_bg` und setzt alle `WorldEnvironment` auf Clear Color (neue Szenen werden alle 0,5 s nachgezogen). **Bei aktivem Passthrough ist der Super Jump gesperrt** (HUD "SUPER JUMP blocked", keine Warnung, `_detect_jump` bricht ab). Braucht `xr/openxr/extensions/htc/passthrough=true` im Projekt, sonst meldet das HUD "not supported" mit der Liste der Modi. Test, auf der Brille noch zu prüfen. Der Grip löscht mit `modul_sketch` auch den berührten Strich.
- **Bewegung:** Thumbstick; mit `modul_sketch` sind Drehen und Fliegen geparkt (der Stick gehört der Strichstärke).

## Avatare

`remote_avatar.tscn` mit Varianten unter `avatar/variants/`. Standard `avatar_dynamic_cone`: Kopfkugel mit Brillen-Würfel, Controller als Quader in Spielerfarbe (nur sichtbar, wenn aktiv getrackt), lineare Schleppe mit trägem Bodenpunkt, flache Ringe (beidseitig gerendert) mit Farbverlauf. Lizenz der Vorlage: [THIRD_PARTY.md](THIRD_PARTY.md).

## Module

| Modul | Inhalt |
|---|---|
| `modul_scene_loop` | Registry, Timer, Auto-Wechsel von Szenen |
| `modul_sketch` | Band-Striche (Shader), Codec mit 7 Byte je Punkt, Server als Bestand, Trefferindex, Löschen mit Grip. Siehe das README des Moduls |

Das Datenkanal-Modul (`modul_data_channel`) liegt noch im Projekt Spatial Insights und soll später hierher wandern.

## Settings

Unter *Project Settings → Situs Core* (Details im README): `network/server_ip`, `network/discovery`, `room/width_m`, `length_m`, `rotation_deg`, `jump/*` (`enabled`, `height_m`, `rise_s`, `glide_s`, `button`, `requires_activation`, `hold_s`, `show_button_names`), `standalone/enabled`, `standalone/label`, `sketch/max_points`, `modules/<name>`. Lesen über `SitusSettings` (`core/situs_settings.gd`).

## Szenen-Hooks

Projektszenen erweitern `templates/scene_hooks.gd` (`_enter_tree`, `_ready` mit `super()`), lesen Raum und Settings über `SitusSettings` und bekommen die Rolle von `GameState`. Beispiel: `templates/team_scene.tscn`. Der Raumursprung wird über den XR-Ursprung gedreht (`room/rotation_deg`), nicht über die Szenen.

## Subtree und dist

Projekte beziehen das Plugin über den Branch `dist` (Inhalt von `addons/situs_core`) per `git subtree`. Änderungen gehören ins Situs-Repo, danach `dist` neu bauen und im Projekt `git subtree pull` ausführen. Ablauf mit Befehlen: [README](../README.md#einbinden-in-ein-projekt-git-subtree).
