# CH_Glide

Lua-App für Jeti-Sender (DS-12, DC/DS-24): gibt ein Steuersignal als Lua-Geber aus.
Ein Tablet liest den zugehörigen Servokanal am EX Bus mit und schaltet danach Seiten
und Funktionen (Thermik-/Gleiten-/Start-/Info-Seite, Vario stumm, Navbox-Ansagen).

Getestet im JETI-Studio-Emulator (DC/DS-24) und auf einer DS-12 mit Firmware 5.08.

## Punkte und Standardwerte

Jeder Punkt bekommt im App-Menü eine Schalterstellung, einen Ausgabewert
(−100 … +100 %) und eine Art. Einstellungen werden pro Modell gespeichert.

| Punkt | Standardwert | Art |
|---|---|---|
| Start/Neustart | +80 % | Impuls 2,0 s |
| Thermik-Seite | −60 % | Halten |
| Gleiten-Seite | −40 % | Halten |
| Start-Seite | −80 % | Halten |
| Info-Seite | −100 % | Halten |
| Vario stummschalten | +20 % | Halten |
| Navbox-Wert Ansage 1 | +40 % | Impuls 1,0 s |
| Navbox-Wert Ansage 2 | +50 % | Impuls 1,0 s |
| Navbox-Wert Ansage 3 | +60 % | Impuls 1,0 s |
| kein Punkt aktiv | 0 % | – |
| Fehler in der App | +100 % | – |

- **Halten:** Der Wert liegt an, solange der Schalter an ist.
- **Impuls:** Beim Einschalten des Schalters kommt der Wert für die eingestellte Dauer
  (0,5 … 10,0 s). Ist der Schalter beim Einschalten des Senders schon an, kommt kein Impuls.
- **Vorrang:** Ein laufender Impuls gewinnt (bei zweien der zuletzt ausgelöste). Sonst gewinnt
  der zuletzt eingeschaltete Halten-Punkt; wird er ausgeschaltet, gilt wieder der vorherige.
- **Lebenszeichen:** Der Wert wechselt jede zweite Sekunde um 1 % Richtung 0. Bleibt er
  starr, hängt die App. Das Tablet wertet daher mit ±2 % Toleranz aus.
- **Absicherung:** Ein Lua-Fehler beendet die App nicht; stattdessen wird +100 % ausgegeben,
  bis die Berechnung wieder klappt. Wird die App entfernt, fällt der Kanal auf 0 %.

## Installation

1. `CH_Glide.lc` per USB in den Ordner `Apps` des Senders kopieren (nur die `.lc`).
2. **Anwendungen › Benutzerapplikationen › +** › CH_Glide.
3. **Anwendungen › CH_Glide:** je Punkt Schalter, Wert, Art und Dauer einstellen.
   Die Detailseite zeigt unten live, ob der Schalter erkannt wird („Schalter: AKTIV“).
4. **Modell › Funktionszuordnung:** Funktion anlegen, Geber = Lua-Geber **CHG**
   (Geber wählen › + › Benutzerapplikationen › „CHG CH_Glide“).
5. **Modell › Servozuordnung:** die Funktion auf den Kanal legen, den das Tablet liest.
6. Servoeinstellung des Kanals neutral: Mitte 0, Weg ±100 %, kein Reverse,
   keine Verzögerung, keine Kurve/Expo.

Geänderte Werte müssen auch am Tablet nachgetragen werden.

## Dateien

| Datei | Inhalt |
|---|---|
| `CH_Glide.lua` | Quelltext (Einstellungen für Entwickler oben im Code: `DEBUG`, `HEARTBEAT`, `ERROR_VALUE`, Standardwerte in `items`) |
| `CH_Glide.lc` | kompilierte Fassung für den Sender |

Ein normales `luac` erzeugt keine für Jeti ladbare `.lc`. Kompiliert wird im
JETI-Studio-Emulator mit der Hilfs-App `LCDUMP.lua` aus
[eichmyve/JetiDeck](https://github.com/eichmyve/JetiDeck).

## Versionen

- **1.1** – Werte frei −100 … +100 %; Vorrang „zuletzt eingeschaltet“ (vorher konnten
  Info-Seite und Vario von einer aktiven Seite verdeckt werden); Live-Schalteranzeige.
- **1.0** – neun Punkte mit Halten/Impuls, Menü mit Detailseite je Punkt
  (Nachfolger der internen App TabSig).

## Lizenz

MIT, siehe [LICENSE](LICENSE). Nutzung auf eigene Gefahr.
