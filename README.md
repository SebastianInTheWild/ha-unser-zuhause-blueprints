# Unser Zuhause – Automationen (Blueprints)

[![Validate](https://github.com/SebastianInTheWild/ha-unser-zuhause-blueprints/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/SebastianInTheWild/ha-unser-zuhause-blueprints/actions/workflows/validate.yml)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.10%2B-41BDF5?logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![Blueprints](https://img.shields.io/github/directory-file-count/SebastianInTheWild/ha-unser-zuhause-blueprints/blueprints/automation/unser_zuhause?type=file&label=Blueprints&color=41BDF5)](blueprints/automation/unser_zuhause)
[![Benötigt: Unser Zuhause](https://img.shields.io/badge/ben%C3%B6tigt-Unser%20Zuhause-blue)](https://github.com/SebastianInTheWild/ha-unser-zuhause-integration)
[![Lizenz](https://img.shields.io/github/license/SebastianInTheWild/ha-unser-zuhause-blueprints)](LICENSE)
[![Letzter Commit](https://img.shields.io/github/last-commit/SebastianInTheWild/ha-unser-zuhause-blueprints)](https://github.com/SebastianInTheWild/ha-unser-zuhause-blueprints/commits/main)

Automationen zum Dashboard **„Unser Zuhause“** als Home-Assistant-Blueprints. Mit einem Klick importieren,
Personen auswählen, fertig.

| Blueprint | Was er macht | Import |
| --- | --- | --- |
| **Systemwarnungen** | Push an die Home-Assistant-App, wenn der Global Health Score fällt, der Speicher fast voll ist oder das letzte Backup zu alt ist. Antippen öffnet die System-Seite. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Fsystemwarnungen.yaml) |
| **Abwesenheits-Check** | Wechselt der Hausmodus auf „Abwesend“: Push mit allem, was noch offen ist oder läuft (Fenster & Türen, Lichter, Musik, Geräte) – mit Knopf „Lichter & Musik aus“. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Fabwesenheits_check.yaml) |
| **Kamera-Modus** | Stellt Kameras/Alarmanlagen nach Hausmodus und Uhrzeit auf Abwesend, Zuhause oder Nacht – einzelne erst, wenn z. B. der Fernseher aus ist. Optional Push, wenn sich ein Modus geändert hat. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Fkamera_modus.yaml) |
| **Hausmodus** | Setzt den Hausmodus auf „anwesend“, sobald jemand heimkommt, und auf „abwesend“, wenn alle weg sind. Optional mit Pause-Schalter, der sich selbst wieder abschaltet. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Fhausmodus.yaml) |
| **Rollläden** | Öffnet und schließt Rollläden je Jahreszeit, getrennt nach Mo–Fr und Sa/So, nach Uhrzeit oder Sonnenstand, mit Hausmodus (abwesend/heimkommen), Aussperr- und Hitzeschutz. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Frolllaeden.yaml) |
| **Licht nach Zeitplan** | Lichter an bei Sonnenuntergang und/oder zur Uhrzeit, aus zur Uhrzeit und/oder bei Sonnenaufgang – mit Helligkeit, Farbtemperatur, Einblenden und Bedingung. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Flicht_zeitplan.yaml) |
| **Lüften fertig** | Sprachausgabe und Push, wenn der CO₂-Wert (oder ein anderer Messwert) eines Raums unter die Grenze fällt. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Flueften_fertig.yaml) |
| **Person kommt/geht** | Push, wenn jemand nach Hause kommt oder geht (mit Zone, z. B. „📍 Arbeit“). | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Fkommt_geht.yaml) |
| **Wake on LAN** | Push nach dem Wake-on-LAN-Knopf: war schon an, ist jetzt online oder nach der Wartezeit noch nicht erreichbar. | [![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSebastianInTheWild%2Fha-unser-zuhause-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funser_zuhause%2Fwake_on_lan.yaml) |

## Voraussetzungen

- **Home-Assistant-App** auf dem Handy, angemeldet mit dem eigenen Benutzer – dorthin gehen die Nachrichten.
- Integration [Unser Zuhause](https://github.com/SebastianInTheWild/ha-unser-zuhause-integration): Du wählst
  im Blueprint Personen statt Handys, die Aktion „Benachrichtigen“ findet deren Handys selbst. Die Person muss
  mit ihrem Benutzer verknüpft sein (Einstellungen → Personen).
- **Systemwarnungen:** Integration *System Monitor* (Sensor „Speicherplatz belegt“ in %), die eingebaute
  *Backup*-Integration und optional *Home Assistant Global Health Score* (HAGHS, über HACS).
- **Abwesenheits-Check:** am einfachsten die Sensoren der Integration Unser Zuhause (Hausmodus,
  „Fenster & Türen“, „Lichter an“). Eigene Sensoren gehen auch, wenn sie im Attribut `entity_id` die Liste
  der offenen bzw. eingeschalteten Entitäten führen (wie Gruppen).
- **Kamera-Modus:** eine Alarm-Zentrale (`alarm_control_panel`), z. B. Eufy (Entität „Security mode“), Alarmo
  oder Ring. Die Integration Unser Zuhause braucht es nur für die Nachricht und den Hausmodus.
- **Hausmodus:** der Hausmodus der Integration Unser Zuhause (oder ein eigenes `input_select`).
- **Rollläden:** Home Assistant 2026.8 oder neuer (getestet mit 2026.12) und die Integration
  [Jahreszeit](https://www.home-assistant.io/integrations/season/). Die Integration Unser Zuhause braucht es nur für Hausmodus und Push-Nachricht.
- **Lüften fertig:** ein Messwert je Raum (z. B. CO₂) und eine Sprachausgabe (*TTS*, z. B. Piper) mit Lautsprecher.
- **Wake on LAN:** ein Wake-on-LAN-Knopf (Integration *Wake on LAN*) und ein Online-Status – Geräte-Tracker
  (z. B. UniFi, FRITZ!Box) oder Binärsensor (z. B. *Ping*).

## Einrichten

1. Oben auf **Blueprint importieren** klicken (oder in HA: *Einstellungen → Automationen & Szenen →
   Blueprints → Blueprint importieren* und den Link zur YAML-Datei einfügen).
2. *Automation erstellen* aus dem Blueprint, **Personen** auswählen (eine oder mehrere), Werte bei Bedarf anpassen, speichern.

### Systemwarnungen – Einstellungen

| Feld | Standard |
| --- | --- |
| Global Health Score / Warnen unter | `sensor.system_ha_global_health_score` / 80 (30 Minuten lang) |
| Speicherplatz / Warnen über | `sensor.disk_use_percent_config` / 85 % (10 Minuten lang) |
| Letztes Backup / älter als | `sensor.backup_letztes_erfolgreiches_automatisches_backup` / 2 Tage, geprüft um 09:00 |
| Seite beim Antippen | `/unser-zuhause/system` |

### Abwesenheits-Check – Einstellungen

| Feld | Standard |
| --- | --- |
| Hausmodus / Zustand „abwesend“ | `select.unser_zuhause_hausmodus` / `abwesend` |
| Fenster & Türen | `binary_sensor.unser_zuhause_fenster_turen` |
| Lichter an | `sensor.unser_zuhause_lichter_an` |
| Weitere Geräte | leer – z. B. „Läuft“-Sensor des Trockners (gemeldet bei `on`, `run`, `running`) |
| Musik/Medien melden | an (alle `media_player` im Zustand „playing“) |

Beispiel-Nachricht:

```
🏠 Noch offen oder an
🪟 Offen: Büro Fenster
💡 An: LED Streifen
🔊 Spielt: Wohnzimmer
[ Lichter & Musik aus ]
```

### Kamera-Modus – Einstellungen

| Feld | Standard |
| --- | --- |
| Alarm-Zentralen | – (Pflicht) |
| Hausmodus / Zustand „abwesend“ | `select.unser_zuhause_hausmodus` / `abwesend` (jeder andere Wert gilt als zuhause) |
| Zuhause-Modus ab / Nacht-Modus ab | 07:00 / 21:00 |
| Später in den Nacht-Modus | leer – z. B. die Zentrale im Wohnzimmer, erst wenn der Fernseher 5 Minuten aus ist; bis dahin Zuhause-Modus |
| Personen | leer = keine Nachricht |
| Status prüfen nach | 30 Sekunden (Eufy meldet den neuen Modus verzögert) |

Beispiel-Nachricht (nur, wenn sich ein Modus geändert hat):

```
📷 Kameras
Hamm: 😴 Nacht
Speicher: 😴 Nacht
```

### Hausmodus – Einstellungen

| Feld | Standard |
| --- | --- |
| Personen | – (Pflicht) |
| Alle weg seit mindestens | 30 Sekunden |
| Hausmodus / Zustände | `select.unser_zuhause_hausmodus` / `anwesend` / `abwesend` |
| Pause-Schalter / endet nach | leer / 1 Stunde – solange an, bleibt der Hausmodus, wie er ist |
| Personen benachrichtigen | leer – sonst Nachricht, wenn die Pause beginnt oder endet |

Wer in einer anderen Zone ist (z. B. Arbeit), zählt als weg. Beim Start von Home Assistant und am Ende einer
Pause wird der Hausmodus neu berechnet.

### Rollläden – Jahreszeit und Anwesenheit

Oben werden die Rollläden gewählt (einzeln oder per Bereich, Etage, Label). Eine Rollladen-Gruppe zählt als ein
Rollladen; ihre Mitglieder lassen sich nicht einzeln ausnehmen.

| Feld | Bedeutung |
| --- | --- |
| Nie automatisch öffnen / schließen | Einzelne Rollläden vom Öffnen bzw. Schließen ausnehmen |
| Feiertagskalender | An Tagen mit Eintrag gelten die Zeiten für Sa/So. Der Kalender darf nur freie Tage enthalten |

Je Jahreszeit:

| Feld | Bedeutung |
| --- | --- |
| Höhe beim Öffnen / Schließen | Für alle Rollläden gleich (100 % = ganz offen) |
| Mo–Fr und Sa/So, Öffnen und Schließen | Oben wählen: Uhrzeit, Sonnenaufgang bzw. Sonnenuntergang oder „Nicht öffnen/schließen“. Es erscheint nur das passende Feld. |
| Uhrzeit | Feste Zeit |
| Sonnenaufgang / Sonnenuntergang | Versatz (negativ = vorher), Frühestens und Spätestens; alles kann leer bleiben |

#### Aus „Unser Zuhause“

Mit der Integration Unser Zuhause ab 1.1.0 trägst du Feiertagskalender, Jahreszeit-Sensor und die Labels je
Himmelsrichtung einmal dort ein. Die Felder im Blueprint bleiben dann leer; eigene Einträge haben Vorrang. Der
Hitzeschutz läuft, sobald ein Temperatursensor gewählt ist. Ohne die Integration trägst du alles hier ein.

#### Frühestens / spätestens

Beim Sonnenstand je Jahreszeit, Öffnen/Schließen und Mo–Fr/Sa/So einzeln einstellbar. Beispiel: Öffnen bei
Sonnenaufgang, aber nicht vor 06:30 Uhr. Leer heißt: keine Grenze.

Mit der Integration Unser Zuhause ab 1.1.0 kommen Sonnenauf- und -untergang exakt von dort. Ohne sie berechnet der
Blueprint die Zeit selbst (gespiegelt am Sonnenhöchststand) und kann etwa 2 Minuten abweichen.

#### Aussperrschutz

Je Tür ein Eintrag aus Rollladen und Türkontakt. Ist der Kontakt offen oder nicht erreichbar, fährt dieser
Rollladen nicht nach unten. Er wird **nicht nachgeholt**, wenn die Tür später geschlossen wird. Der Schutz prüft nur
beim Start der Fahrt: Wird die Tür während der Fahrt geöffnet, stoppt der Rollladen nicht.

#### Anwesenheit

| Feld | Standard |
| --- | --- |
| Hausmodus / Zustände | `select.unser_zuhause_hausmodus` / `anwesend` / `abwesend` |
| Höhe bei abwesend | 0 % (ganz zu) |
| Am Abend beim Heimkommen öffnen | leer |
| Tagsüber bis | 20:00 (und zwischen Sonnenaufgang und Sonnenuntergang) |
| Personen benachrichtigen / eigene Aktionen | leer |

- Bei **abwesend** fahren die Rollläden aus den Grundeinstellungen auf die „Höhe bei abwesend“, ohne
  Aussperrschutz. Ausgenommen sind die unter „Nie automatisch schließen“.
- Schließen nach Zeitplan fährt nie höher: Wer schon tiefer steht, bleibt so.
- Die eigenen Aktionen laufen auch nach Zeitplan (z. B. für einen Status-Helfer), beim Öffnen nur, wenn jemand
  zuhause ist. Eine Nachricht gibt es nur beim Weggehen und Heimkommen.
- Solange niemand zuhause ist, öffnet nichts automatisch (Zeitplan und Ende des Hitzeschutzes). Schließen und
  Hitzeschutz laufen weiter.
- Beim **Heimkommen** öffnen tagsüber alle außer „Nie automatisch öffnen“, abends nur die dafür gewählten, bei
  Hitze nur auf die Hitzeschutz-Höhe.
- Wer noch den früheren Blueprint „Rollläden nach Hausmodus“ nutzt, deaktiviert dessen Automation, sonst fahren
  beide.

#### Hitzeschutz

Außentemperatur-Sensor, Temperaturgrenze und **Ausrichtung Norden** gelten für alle Himmelsrichtungen. Nord, Ost, Süd
und West werden einzeln ein- und ausgeschaltet und haben je eigene Rollläden (einzeln, per Label, Bereich oder Etage), Höhe (mindestens 10 %, nie ganz zu) und
Mindesthöhe der Sonne. Standard ist alles aus.

Bei Ausrichtung Norden trägst du die Kompassrichtung ein, in die die Nordseite des Hauses zeigt. Die Sonnenbereiche
aller Seiten drehen sich mit:

| Seite | Sonne ab – bis (bei 0°) | Mindesthöhe der Sonne |
| --- | --- | --- |
| Nord | 270° – 90° (über Norden) | 5° |
| Ost | 60° – 150° | 10° |
| Süd | 120° – 240° | 15° |
| West | 210° – 300° | 10° |

Ist es wärmer als die Grenze und steht die Sonne im Bereich einer aktiven Seite, fahren deren Rollläden herunter.
Verlässt die Sonne den Bereich oder wird es 2 Grad kühler, fahren sie wieder auf die Öffnungshöhe der Jahreszeit.

- Eine Nordseite bekommt nur im Sommer früh morgens und abends direkte Sonne.
- Ein Eckzimmer darf bei zwei Seiten stehen. Es bleibt unten, solange eine davon Sonne hat.
- Geschlossene Rollläden bleiben zu; von Hand verstellte werden nicht wieder hochgefahren.
- Liegt die Schließhöhe der Jahreszeit nahe der Hitzeschutz-Höhe (±3 %), wird nicht wieder hochgefahren.

#### Verpasste Zeitpunkte

Ein verpasster Zeitpunkt (z. B. während eines Neustarts) wird nicht nachgeholt.

### Licht nach Zeitplan – Einstellungen

| Feld | Standard |
| --- | --- |
| Lichter | – (Pflicht; auch Bereich oder Label) |
| Einschalten bei Sonnenuntergang / zur Uhrzeit | an / aus (05:00) |
| Nur einschalten, wenn | leer – z. B. Hausmodus ist „anwesend“ |
| Ausschalten zur Uhrzeit / bei Sonnenaufgang | an (23:00) / an |
| Helligkeit / Farbtemperatur | 0 = so lassen |
| Sanft einblenden | 0 s – sonst ab 1 % in dieser Zeit hoch |

Für mehrere Lampen mit unterschiedlichen Zeiten einfach mehrere Automationen aus dem Blueprint anlegen.

### Lüften fertig – Einstellungen

| Feld | Standard |
| --- | --- |
| Sensoren der Räume | – (Pflicht; der Raumname kommt aus dem Bereich des Sensors) |
| Lüften fertig unter / mindestens so lange | 450 / 0 (sofort) |
| Stimme (TTS) / Ausgabegeräte | – (Pflicht) |
| Personen | leer = keine Push-Nachricht |
| Titel / Text | `Lüften` / „{raum} ist fertig gelüftet. Das Fenster kann jetzt geschlossen werden.“ |
| Nur melden, wenn | leer – z. B. nur tagsüber |

Gemeldet wird jedes Mal, wenn ein Wert unter die Grenze fällt – Fensterkontakte werden nicht geprüft.

### Person kommt/geht – Einstellungen

| Feld | Standard |
| --- | --- |
| Personen / Empfänger | – (Pflicht) |
| Titel | `Anwesenheit` |

### Wake on LAN – Einstellungen

| Feld | Standard |
| --- | --- |
| Wake-on-LAN-Knopf / Online-Status | – (Pflicht) |
| Name des Rechners | leer = Name des Online-Status |
| Warten bis zu | 5 Minuten |
| Personen | – (Pflicht) |

## Dazugehörige Repos

- [ha-unser-zuhause](https://github.com/SebastianInTheWild/ha-unser-zuhause) – Dashboard-Strategy
- [ha-unser-zuhause-cards](https://github.com/SebastianInTheWild/ha-unser-zuhause-cards) – Karten
- [ha-unser-zuhause-integration](https://github.com/SebastianInTheWild/ha-unser-zuhause-integration) – Integration

## Lizenz

MIT · Autor: SebastianInTheWild
