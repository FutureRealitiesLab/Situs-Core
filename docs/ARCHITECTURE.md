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

- **Server** (PC, Peer-ID 1), **Client** (Brille per OpenXR automatisch, PC-Spieler), **Standalone** (Brille ohne Server, nur per Trigger).
- Transport ENet auf UDP 7777. **Kanäle:** 0 Posen und Standard-RPCs, 1 Simulationsdaten (Projekt-Modul `modul_data_channel`), 2 Skizzen (`modul_sketch`).
- **Serversuche:** Client sendet Broadcast auf UDP 7778, der Server antwortet (`server_discovery.gd`). Der erste Treffer gewinnt, die feste IP (`situs_core/network/server_ip`) ist nur der Rückfall.
- **Late Join:** Der Server schickt Neuen den Stand (Farben, Skizzen, bei Projekten weitere Zustände) bei `peer_connected`.

## Spieler und Interface

- `xr_player.tscn` ist die **einzige Quelle** für die Controller: `LeftHand` und `RightHand` mit `ControllerMesh` (Stab, 12° geneigt), `Hud` (Label3D, Skript `hand_hud.gd`) und darunter `Warning` (rote Zeile). Lage, Drehung, Größe und Blindtext stellt man im 3D-Editor ein, zur Laufzeit ersetzt das Skript nur den Text.
- `hand_hud.gd`: `set_entry(key, text)` für Zeilen (Reihenfolge des ersten Setzens), `set_warning(text)` für die rote Zeile. `xr_player.set_hud_entry()` schreibt in beide Hände.
- **Super Jump** (`jump_boost.gd`, `xr_player.gd`): Freischalten per Long-Press auf der Sprungtaste (Standard X/A, Setting `jump/button`, `jump/hold_s`), ausgelöst nur körperlich (Hocke, Hochspringen). Verlauf wie ein Wurf, Setting `jump/height_m`, `rise_s`, `glide_s`. Rote Warnung am Controller, solange er an ist.
- **Farbwechsel:** Y/B (`by_touch`) → `NetworkManager.request_random_color()` → Server verteilt an alle.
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

Unter *Project Settings → Situs Core* (Details im README): `network/server_ip`, `network/discovery`, `room/width_m`, `length_m`, `rotation_deg`, `jump/*` (`enabled`, `height_m`, `rise_s`, `glide_s`, `button`, `requires_activation`, `hold_s`, `show_button_names`), `standalone/label`, `sketch/max_points`, `modules/<name>`. Lesen über `SitusSettings` (`core/situs_settings.gd`).

## Szenen-Hooks

Projektszenen erweitern `templates/scene_hooks.gd` (`_enter_tree`, `_ready` mit `super()`), lesen Raum und Settings über `SitusSettings` und bekommen die Rolle von `GameState`. Beispiel: `templates/team_scene.tscn`. Der Raumursprung wird über den XR-Ursprung gedreht (`room/rotation_deg`), nicht über die Szenen.

## Subtree und dist

Projekte beziehen das Plugin über den Branch `dist` (Inhalt von `addons/situs_core`) per `git subtree`. Änderungen gehören ins Situs-Repo, danach `dist` neu bauen und im Projekt `git subtree pull` ausführen. Ablauf mit Befehlen: [README](../README.md#einbinden-in-ein-projekt-git-subtree).
