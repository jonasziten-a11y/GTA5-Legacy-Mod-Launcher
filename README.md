# 🚀 GTA 5 Legacy Mod Launcher v7.6.2 – Modrinth Edition

**Der zentrale Mod-Manager für GTA 5 Legacy.**

Der GTA 5 Legacy Mod Launcher verwaltet deine GTA-5-Legacy-Mods weitgehend automatisch – von der Suche und Installation über Abhängigkeiten und Profile bis hin zu Backups, Reparaturen und Updates.

Mit **155 integrierten Mods**, einem eigenen Sicherheitszentrum (**ModShield Guard V3.1**) und einem modularen Update-System bietet der Launcher eine zentrale Verwaltung für deine GTA-5-Mods.

OpenIV wurde vollständig entfernt. Der Fokus liegt auf einer einfachen, schnellen und übersichtlichen Mod-Verwaltung.

---

## ✨ Features im Überblick

- 📦 155 vorinstallierte Mods im integrierten Katalog
- 🔎 Mod-Suche und Kategorienfilter
- ⚡ Automatische Installation und Abhängigkeitserkennung
- 🧩 Unterstützung für eigene Mod-Dateien und Archive
- 🎭 Profile für Vanilla, Zombie-Apokalypse und LSPatrol
- 🛡 ModShield Guard V3.1 mit 10 Schutzmodulen
- 🔒 Datei- und Integritätsprüfungen
- 📋 Eigene Whitelist-Verwaltung
- ♻ Automatische Backups und Rollback
- 🩺 Super-Fix und Auto-Heal
- 🔄 Integriertes Update-System
- 📊 Installations- und Scan-Protokolle

## 📥 1. Installation und Update auf v7.6.2

### Voraussetzungen

- GTA 5 Legacy (nicht GTA 5 Enhanced)
- Windows-PC
- Vorhandene Launcher-Version 7.6 oder 7.6.1 für das beschriebene Update-Verfahren

### Update installieren

1. Lade `Launcher_Update_v7_6_2_ModShield_V3_1.zip` herunter.
2. Lasse die Datei als ZIP-Archiv gepackt. Nicht entpacken.
3. Starte deinen bisherigen Launcher.
4. Öffne links unter **SYSTEM & WARTUNG** den Bereich `🔄 Update für Launcher`.
5. Klicke auf `📦 Update-Paket / Modul / Erweiterung installieren`.
6. Wähle die heruntergeladene ZIP-Datei aus.
7. Warte, bis ModShield das Paket geprüft und das automatische Backup erstellt hat.

### Automatische Prüfungen

Vor der Installation werden unter anderem folgende Prüfungen durchgeführt:

- Versionsprüfung
- Schema- und JSON-Strukturprüfung
- Python-Syntaxprüfung mit `py_compile`
- Sicherheitsprüfung des Update-Pakets
- Erstellung eines vollständigen Backups

Bei einem fehlgeschlagenen Update ist eine automatische Wiederherstellung vorgesehen.

### Update aktivieren

**Bei Verwendung von START_LAUNCHER.bat / .pyw:**

Starte den Launcher nach dem Update neu. Danach sollten der aktualisierte Mod-Katalog und ModShield Guard V3.1 verfügbar sein.

**Bei Verwendung der kompilierten EXE:**

Die aktualisierten Daten und Sicherheitsregeln können über `🧩 Erweiterung ausführen` aktiviert werden.

Für die Aktualisierung der Hauptoberfläche kopierst du die aktualisierte `GTA5_Legacy_Mod_Launcher_v7_6.pyw` aus dem Installationsordner:

`%LOCALAPPDATA%\GTA5_Legacy_Mod_Launcher`

in deinen entpackten Launcher-Ordner. Führe anschließend `INSTALL_LAUNCHER.bat` aus.

### GTA-5-Spielpfad einstellen

Falls dein Spielpfad nicht automatisch erkannt wird:

1. Klicke oben rechts auf `Pfad ändern`.
2. Wähle deinen GTA-5-Legacy-Hauptordner.
3. Achte darauf, dass sich dort die `GTA5.exe` befindet – nicht die `GTA5_Enhanced.exe`.
4. Kontrolliere die Bestätigung in der Statusleiste.

---

## 📦 2. Mods entdecken und installieren

### Integrierter Mod-Katalog

Im Tab `🏠 Entdecken` findest du 155 vorinstallierte Mods.

Die Mods sind unter anderem in folgende Kategorien eingeteilt:

- 🚓 Polizei & Action
- 🧟 Zombies & Heists
- 🚗 Autos & Realismus
- 🎨 Grafik & Visuals
- 🗺 Maps & Interiors

Der Katalog bietet 30 Mods pro Seite.

### Die fünf Pflicht-Mods

Über `⚡ Alle 5 Pflicht-Mods` können die vorgesehenen Grundkomponenten in der richtigen Reihenfolge installiert werden:

1. Script Hook V
2. Script Hook V .NET (Nightly 2026)
3. HeapAdjuster Enhanced
4. Packfile Limit Adjuster Enhanced
5. LemonUI

### Einzel- und Sammelinstallation

- `⬇ Installieren`: Installiert eine ausgewählte Mod.
- `⬇ Ausgewählte`: Installiert mehrere markierte Mods.
- Fehlende Abhängigkeiten werden erkannt und können vorab installiert werden.

### Erweiterte Mod-Suche

**Top 1000+ Sync**

Erweitert den Katalog um bis zu 1.000 beliebte Mod-Einträge von gta5-mods.com.

**Internet Mod-Suche**

Ermöglicht eine Live-Suche auf gta5-mods.com und GitHub.

### Eigene Mods installieren

Über `+ Eigene Mod` können lokale Dateien ausgewählt werden:

- `.zip`
- `.rar`
- `.7z`
- `.asi`
- `.dll`
- `.cs`
- `.xml`
- `.ini`

Der Launcher ordnet unterstützte Dateien automatisch den vorgesehenen Verzeichnissen zu:

| Dateityp | Zielverzeichnis |
|---|---|
| `.asi` | GTA-Hauptverzeichnis |
| .NET-Skripte | `scripts/` |
| Menyoo-Maps | `menyooStuff/Spooner/` |
| ReShade-Dateien | Vorgesehenes ReShade-Verzeichnis |

### Installierte Mods verwalten

Im Tab `✅ Installierte Mods` kannst du:

- Mods pausieren und wieder aktivieren
- Mods entfernen
- Installierte Mods auf Updates prüfen

Beim Pausieren werden aktive Dateien mit der Endung `.off` deaktiviert, statt sie zu löschen.

---

## 🎭 3. Mod-Profile

Mit den integrierten Profilen kannst du komplette Mod-Konfigurationen wechseln, ohne jedes Mal deine Mods neu installieren zu müssen.

### 🛡 Vanilla

- Pausiert installierte Mods.
- Deaktiviert unter anderem `dinput8.dll` und weitere ASI-Dateien.
- Löscht die Mods nicht.
- Ermöglicht den Wechsel zum möglichst unveränderten Originalspiel.

### 🧟 Zombie-Apokalypse

Vorgesehenes Survival-Setup mit:

- Simple Zombies Reborn
- NativeUI
- Menyoo 2.0
- Ped Riot
- Blackout
- Enable All Interiors
- Simple Fuel
- Persistence V4
- Ragdoll FX

Fehlende Profil-Mods können über `⬇ Profil-Mods installieren & starten` nachinstalliert werden.

### 🚓 LSPatrol – Polizei-Einsatz

Vorgesehenes Polizei-Setup mit:

- LSPatrol
- Expansion Pack mit 222 Callouts
- LSCrime
- Police Remake
- Pull Me Over
- Menyoo 2.0
- Bodyguard Menu
- Enable All Interiors
- Speedometer

### Eigene Profile

Du kannst dein aktuelles Mod-Setup unter einem eigenen Namen speichern und später jederzeit wieder laden.

---

## 🛡 4. ModShield Guard V3.1 – Sicherheitszentrum

ModShield Guard V3.1 ist das integrierte, auf GTA-Mods ausgerichtete Sicherheitszentrum des Launchers.

Es bietet vier zentrale Verwaltungsbereiche.

### 🔍 Analyse und Link-Check

**Download-Links prüfen**

Vor einem Download können URLs überprüft und anhand der hinterlegten Regeln eingestuft werden:

| Stufe | Bedeutung |
|---|---|
| S | Hinterlegte offizielle Quellen und eigene Freigaben |
| A | Bekannte Mod-Plattformen |
| B | Lokale Dateien |
| C | Warnung bei bestimmten Filehostern |
| D | Blockierung bestimmter Kurzlinks und Fake-Seiten |

**Datei- und Archivprüfung**

ModShield untersucht unterstützte Dateien und Archive anhand verschiedener Merkmale:

- Erkennung von ASI-Mods
- Erkennung von .NET-Mods
- Prüfung von Menyoo-XML-Dateien
- ReShade-Erkennung
- Erkennung verdächtiger Fake-EXE-Dateien
- Abgleich mit 47 hinterlegten Dateisignaturen
- Abgleich mit den 155 Katalog-Mods
- Auslesen der ursprünglichen Download-URL über Windows `Zone.Identifier`
- Risiko-Score von 0 bis 100
- Verweis auf VirusTotal

**GTA-5-Ordner-Inventar**

Scannt den GTA-Spielordner und unterscheidet zwischen bekannten Mod-Dateien und unbekannten ASI- beziehungsweise DLL-Dateien.

### 📋 Whitelist-Verwaltung

Du kannst eigene vertrauenswürdige Dateinamen und Domains hinzufügen oder entfernen.

Möglichkeiten:

- Einträge manuell hinzufügen
- Dateien über die Dateiauswahl hinzufügen
- Dateien direkt nach einem Scan freigeben
- Eigene Domains verwalten
- System-Whitelist ansehen

Die persönlichen Freigaben werden in folgender Datei gespeichert:

`modshield_user_whitelist.json`

Sie bleiben bei späteren Updates erhalten.

### ⚙ Zehn einzeln verwaltbare Schutzmodule

Jedes der zehn Schutzmodule kann über die Oberfläche ein- oder ausgeschaltet werden.

1. Whitelist
2. Fake-Mod- und Hochstapler-Blocker
3. Coin-Miner- und Trojaner-Filter
4. Archiv- und ZIP-Bomb-Schutz
5. Text-Script-Guard
6. NTFS-Herkunftserkennung
7. Live-GitHub-API
8. SHA-256-Integritätsprüfung
9. Filehoster-Warnung
10. Automatische Quarantäne

Änderungen werden in `modshield_settings.json` gespeichert.

### 🔒 Quarantäne, Integrität und Protokolle

- Integritäts-Check für installierte Mod-Dateien
- Prüfsummen neu einlesen
- Quarantäne verwalten
- Scan-Verlauf einsehen
- Sicherheitsprotokolle auswerten

**Sicherheitshinweis:** ModShield ist ein ergänzendes, auf GTA-Mods ausgerichtetes Prüfsystem und kein vollständiger Ersatz für eine etablierte Antivirensoftware. Windows Defender sollte als zusätzliche Schutzschicht aktiviert bleiben. Auch eine positive Prüfung garantiert nicht, dass eine Datei ungefährlich ist.

---

## 🩺 5. Super-Fix und automatische Reparatur

Der Super-Fix überprüft den GTA-5-Mod-Installationszustand in acht Prüfschritten.

Unter anderem werden kontrolliert:

- GTA-5-Build
- Core-Loader
- Konflikte zwischen Loader-Dateien
- Fehlende Abhängigkeiten
- Beschädigte oder ungeeignete 32-Bit-Dateien
- .NET 4.8 und Visual C++
- ModShield
- Crash-Logs

### 🔧 Auto-Heal

Die automatische Reparatur kann erkannte Probleme beheben. Vor Reparaturen wird ein Backup erstellt.

### 🕵️ 50/50 Crash-Finder

Hilft bei der Eingrenzung von Mod-Konflikten, indem jeweils die Hälfte der zusätzlichen Mods pausiert wird.

So kann die Suche nach einer problematischen Mod systematisch eingegrenzt werden.

---

## ♻ 6. Backups und Rollback

Vor Mod-Installationen, Deinstallationen und Reparaturen werden automatische Sicherungspunkte angelegt.

Speicherort:

`_rollback_snapshots/`

Über `↩ Zurückrollen` kann ein vorheriger Zustand wiederhergestellt werden.

### Notfallfunktionen

**💀 Kill GTA**

Beendet hängende `GTA5.exe`-Prozesse.

**🗑 Vanilla Reset**

Entfernt nach einer Sicherheitsabfrage die vom Launcher erkannten Mod-Dateien aus dem Spielordner. Die Original-Spieldateien sollen dabei erhalten bleiben.

---

## ▶ 7. GTA 5 starten und BattlEye

Für den Einsatz von Mods im Story-Modus muss BattlEye entsprechend den Vorgaben des Rockstar Games Launchers deaktiviert sein.

Der Launcher unterstützt dafür die Startoption:

`-nobattleye`

Die Option kann über die Launcher-Einstellungen in die `commandline.txt` eingetragen werden.

Bei Steam kann sie zusätzlich in den Startoptionen hinterlegt werden.

**Wichtig:** Modifizierte Spielinstallationen sind für den Story-Modus vorgesehen. Verwende sie nicht für GTA Online. Beachte die geltenden Rockstar-Vorgaben.

---

## 🔄 8. Integriertes Update-System

Der Launcher besitzt ein eigenes Update-System zur Aktualisierung des Programms und einzelner Komponenten.

Unterstützte Update-Arten:

- Vollständige ZIP-Update-Pakete
- Einzelne JSON-Datenbanken
- Aktualisierte Sicherheitsregeln
- Python-Erweiterungen

Über `🔄 Update für Launcher` kannst du neue Pakete installieren.

### Rollback für Launcher-Updates

Falls dir ein Update nicht gefällt, kannst du über `↩ Letztes Update zurückrollen` zur vorherigen Launcher-Version zurückkehren.

Vorhandene Backups dienen dabei als Wiederherstellungspunkt.

---

## 📁 9. Wichtige Dateien und Ordner

| Datei / Ordner | Funktion |
|---|---|
| `_launcher_backups/` | Vollständige Launcher-Backups |
| `_rollback_snapshots/` | Sicherungspunkte für Mod-Änderungen |
| `modshield_user_whitelist.json` | Eigene Whitelist |
| `modshield_settings.json` | Einstellungen der Schutzmodule |
| `Security_log.json` | Sicherheitsprotokoll, sofern vorhanden |
| `START_LAUNCHER.bat` | Launcher starten |
| `INSTALL_LAUNCHER.bat` | Launcher installieren |

---

## 🧪 10. Projektstatus

**Version:** 7.6.2  
**Edition:** Modrinth Edition  
**Mod-Katalog:** 155 integrierte Einträge  
**Sicherheitszentrum:** ModShield Guard V3.1  
**Schutzmodule:** 10  
**Spielversion:** GTA 5 Legacy

Der Launcher wird kontinuierlich weiterentwickelt. Geplant beziehungsweise vorgesehen sind weitere Mod-Einträge, Verbesserungen am Sicherheitszentrum, Optimierungen und Fehlerbehebungen.

---

## ⚠️ Hinweise

- Dieses Projekt ist ein unabhängiges Community-Projekt.
- Es ist kein offizielles Produkt von Rockstar Games.
- GTA 5 und zugehörige Marken gehören ihren jeweiligen Rechteinhabern.
- Mods und Erweiterungen können eigene Installationsbedingungen und Lizenzen besitzen.
- Vor Änderungen am GTA-Verzeichnis werden zusätzliche Backups empfohlen.
- Sicherheitsprüfungen können Fehlalarme oder übersehene Bedrohungen enthalten.

**GTA 5 Legacy Mod Launcher – Modding einfacher verwalten.** 🚀
