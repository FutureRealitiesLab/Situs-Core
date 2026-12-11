# Situs Core

Co-located Multiuser-VR-Template für **Godot 4.7** (GL Compatibility, OpenXR).
Bis zu 8 XR-Clients im selben physischen Raum plus Desktop-Server, verbunden über LAN (ENet UDP, Port 7777).

**Hardware:** HTC Vive Focus Vision, HTC Focus 3 · *Pico 4 Ultimate: geplant* · Meta Quest wird nicht mehr unterstützt.

**Status:** Im Einsatz getestet (Spatial_Insights): Server plus Brillen im Netzwerk, Avatare sichtbar, Daten werden verteilt. Offen sind Tests mit 4 bis 8 Brillen, siehe [docs/plan.md](docs/plan.md).

**Neu auf einem Rechner?** Siehe [Installation und Konfiguration](docs/INSTALL.md).

Situs Core ist ein Godot-Plugin (`addons/situs_core/`), das in beliebige Projekte eingebunden wird.[^1]

---

## Was der Core kann

- Startmenü am PC: CLIENT, SERVER (mit Servername), SERVER + CLIENT (immer offen fürs LAN), XR-Client automatisch, wenn OpenXR läuft
- Netzwerk: ENet-Relay, Spieler-Positionen, Farben, automatischer Reconnect
- Spieler: XR-Player (Thumbstick-Bewegung, Walk-Area) und FPS-Player (Desktop)
- Avatare: Remote-Avatare mit Varianten (Dynamic Cone, Box, Capsule, Sphere, Ghost)
  - Dynamic Cone: Schleppe und Farbverlauf nach dem Vorbild von Spatial Encounters, siehe [docs/THIRD_PARTY.md](docs/THIRD_PARTY.md)
- Mehrere Server im LAN: dauerhafte Serversuche (Broadcast), Liste im Controller-Interface, Y/B lange halten wechselt, der zuletzt gewählte Server wird gemerkt, die feste Server-IP ist nur der Rückfall
- Passthrough pro Brille (Grip lange halten, Alpha-Blend, Test)
- Controller-Interface (HUD) für den eigenen Spieler, Super Jump nur nach Freischalten (X/A halten)
- Fade-Übergang zwischen Szenen, Server-HUD, Netzwerk-Diagnose (Tab)
- Ohne Module läuft **eine** Szene (`situs_core/default_scene`, Standard: `templates/team_scene.tscn`)

## Module

Module liegen unter `addons/situs_core/modules/` und sind optional: Ordner löschen oder in den Project Settings deaktivieren.
Das Plugin registriert ihre Autoloads automatisch.

| Modul | Zweck |
|-------|-------|
| [`modul_scene_loop`](addons/situs_core/modules/modul_scene_loop/README.md) | Mehrere Szenen nacheinander abspielen: Registry, Timer, Auto-Wechsel, Standalone-Navigation |

| [`modul_sketch`](addons/situs_core/modules/modul_sketch/README.md) | Gemeinsames Zeichnen im Raum: Trigger zeichnet in der Spielerfarbe, Grip löscht, Server hält den Bestand (Late Join) |

Weitere Module folgen.

---

## Einbinden in ein Projekt (git subtree)

Das Plugin liegt im Repo unter `addons/situs_core/`. Für Projekte gibt es den Branch **`dist`**, der nur diesen Ordnerinhalt enthält.

```bash
git remote add situs-core git@github.com:futurerealitieslab/situs-core.git
git subtree add --prefix=addons/situs_core situs-core dist --squash
```

Dann in Godot: *Project → Project Settings → Plugins → Situs Core → Enable*.
Das Plugin trägt die Autoloads ein. Außerdem im Projekt nötig:

1. `project.godot`: `Rendering → Renderer: GL Compatibility`, OpenXR aktivieren, `openxr/action_map="res://openxr_action_map.tres"`.
   Außerdem `XR → OpenXR → Startup Alert` ausschalten (`openxr/startup_alert=false`), sonst erscheint am PC ohne Headset bei jedem Start eine Fehlermeldung.
2. `openxr_action_map.tres` ins Projekt-Root kopieren (Godot verlangt sie dort).
3. `export_presets.cfg.template` als `export_presets.cfg` kopieren (das Setup-Skript macht das, siehe [docs/INSTALL.md](docs/INSTALL.md)).
4. Plugin [Godot OpenXR Vendors](https://github.com/GodotVR/godot_openxr_vendors) nach `addons/godotopenxrvendors/` installieren (HTC-Support). Das Setup-Skript erledigt das.
5. Hauptszene: `res://addons/situs_core/core/main.tscn`.

**Update einspielen:**

```bash
git subtree pull --prefix=addons/situs_core situs-core dist --squash
```

**`dist` aktualisieren** (im situs-core-Repo, nach Änderungen auf `main`):

```bash
git subtree split --prefix=addons/situs_core -b dist
git push origin dist
```

---

## Einstellungen

Das Plugin legt im Editor unter *Project Settings → Situs Core* diese Felder an. Die Werte stehen in `project.godot` und sind damit in der APK. Sie gelten auch beim Play im Editor, ein Export ist dafür nicht nötig. Nach einer Änderung an Server-IP, Raum oder Drehung muss die APK neu exportiert werden.

| Setting | Bedeutung | Default |
|---------|-----------|---------|
| `situs_core/network/server_ip` | IP des Servers, zu der sich Clients verbinden | `127.0.0.1` |
| `situs_core/room/width_m` | Breite der Spielfläche (Weltachse x) in m | `4.0` |
| `situs_core/room/length_m` | Länge der Spielfläche (Weltachse z) in m | `8.0` |
| `situs_core/room/rotation_deg` | Drehung des Tracking-Raums der Brillen gegenüber der Welt, in Grad | `0` |

- **Server-IP für Brillen:** Der Standard `127.0.0.1` zeigt auf die Brille selbst. Vor dem Export die LAN-IP des Server-PCs eintragen, sonst meldet die Brille „keine Verbindung“.
- **Rotation:** Sie wird auf den XR-Ursprung angewendet, nicht auf die Szenen. Alle Szenen passen sich automatisch an. Damit lässt sich die Ausrichtung des Raums korrigieren, ohne die Brillen neu auszurichten. Ein Wert gilt für alle Brillen.
- **Servername und gemerkter Server:** Der Name wird beim Start des Servers im Menü eingegeben (Feld "Server name") oder per `--name=<Name>` übergeben, leer = Rechnername. Die Brille merkt den zuletzt gewählten Server in `user://situs_servers.cfg` (kein Project Setting).
- **Passthrough:** Braucht im Projekt `xr/openxr/extensions/htc/passthrough=true` (Vendors-Plugin, `XR_HTC_passthrough`) und einen Export mit dem Khronos-Loader.
- **Andere IP nur für die APK:** Bei der Einstellung *Override For…* → `android` wählen. Dann gilt im Editor weiter der Standardwert.
- **Spielfläche:** Sie begrenzt die Bewegung (Thumbstick und FPS) und wird aus Breite und Länge erzeugt. Szenen lesen die Werte über `SitusSettings` (`addons/situs_core/core/situs_settings.gd`, z. B. `get_room_size()`).

## Architektur

Autoloads, Rollen, Netzkanäle, Interface als Szene, Module und Subtree-Ablauf: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Installation und Konfiguration

Einrichtung auf einem neuen Rechner (Godot, Android-Export, Brille) und was das Setup-Skript installiert: **[docs/INSTALL.md](docs/INSTALL.md)**.

Kurz: Godot 4.7.2 installieren, `tools/setup_android.ps1` ausführen, Projekt öffnen, F5. Für die Brille zusätzlich Server-IP setzen und die APK exportieren (Preset „Android – HTC Focus 3“, gilt auch für Focus Vision).

**Lokal testen:** F5, *SERVER*. Zweite Instanz (*Debug → Run Multiple Instances*): *CLIENT*. Oder *SERVER + CLIENT* in einer Instanz.

## Steuerung

**VR-Controller (HTC):** Trigger Standalone aktivieren (nur ohne Server und mit Setting *Standalone → Enabled*, Standard aus) · X/A lange halten Super Jump ein und aus · Y/B antippen neue Spielerfarbe, lange halten nächster Server · Grip lange halten Passthrough an/aus (mit `modul_sketch` löscht Grip außerdem den berührten Strich) · Thumbstick Y Bewegung · Thumbstick X Drehung. Mit `modul_sketch`: Trigger zeichnen, Stick links/rechts Strichstärke, Grip Strich löschen (Stick-Bewegung und Drehung sind dann geparkt).

Das Interface an den Controllern (`player/hand_hud.gd`) ist reiner Text mit Rahmen auf festem Raster: Display (Warnungen, Hinweise, Meldungen), FPS, Status, Magic, Farbe, Strichstärke, Super Jump, Passthrough, Server. Es klappt seitlich vom Stab auf, sobald man es zu sich dreht. Stab und Interface sind Nodes in `player/xr_player.tscn` (`ControllerMesh`, `Hud` je Hand). Lage und Drehung stellt man im 3D-Editor ein, dort ist es mit Beispieldaten aufgeklappt zu sehen. Layout und API: [docs/plan_controller_hud.md](docs/plan_controller_hud.md). Szene nur in diesem Repo bearbeiten, nicht in der Kopie eines Projekts (der nächste `git subtree pull` überschreibt sie).

**FPS-Desktop:** WASD/Pfeile Bewegung · Maus Umsehen · Leertaste Springen · Q/E Szene zurück/vor (Szenen-Modul) · ESC Maus freigeben · Tab Netzwerk-Diagnose

---

## Ordnerstruktur

```
addons/situs_core/
  plugin.cfg, plugin.gd     ← Plugin: Autoloads + Inputs
  core/                     ← main.tscn/.gd, scene_manager, cam_dolly, net_info_board
  networking/               ← GameState, NetworkManager (Autoloads)
  player/                   ← xr_player, fps_player
  avatar/                   ← remote_avatar + variants/
  templates/                ← scene_hooks.gd, team_scene.tscn (kopieren)
  modules/
    modul_scene_loop/       ← optionales Modul
    modul_sketch/           ← optionales Modul (gemeinsames Zeichnen)
docs/                       ← INSTALL.md, plan.md, Migrationsplan, Marker-Ausrichtung
tools/setup_android.ps1     ← richtet einen Rechner für den Android-Export ein
project.godot               ← Demo-Host
openxr_action_map.tres      ← Controller-Belegung (muss im Projekt-Root liegen)
```

[^1]: Situs Core entstand aus dem Projekt [Hyper-Irrealismus III](https://github.com/FutureRealitiesLab/Hyper-Irrealismus-III). Deren Anleitungen (Architektur, Design-, Dev- und Venue-Team) wurden entfernt, weil sie nicht zur Plugin-Struktur passen. Sie bleiben in der Git-Historie und im Ursprungsrepo.
