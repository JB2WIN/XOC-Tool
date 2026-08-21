# Xbox Controller Tool

Windows-Programm für Xbox-Controller: Live-Ansicht, Rumble-Blocker, Kalibrierungs-Assistent und —
optional — eine Brücke über einen virtuellen Controller, damit die Kalibrierung auch in Spielen
wirkt. Dazu Zugriff auf mehrere **undokumentierte XInput-Exporte**, die Microsoft nie
veröffentlicht hat.

**Sprachen:** Deutsch und Englisch, automatisch nach Systemsprache, unter *Einstellungen*
umschaltbar. → [English version of this file](README.md)

**Starten:** `Programm\XboxControllerTool.exe` — kein Installer, keine Adminrechte.

---

## ⚠ Vorher lesen

Diese Software spricht mit Hardware, ruft undokumentierte Betriebssystem-Funktionen auf und kann
auf Wunsch Kerneltreiber laden sowie Geräte vor anderen Programmen verstecken. Das ist nicht
risikofrei.

### Keine Gewährleistung

Dieses Programm steht unter der **GNU General Public License v3** und kommt in den Worten dieser
Lizenz **OHNE JEDE GEWÄHRLEISTUNG**. Verbindlich sind die Abschnitte 15 und 16 in
[LICENSE](LICENSE). Alles Folgende ist eine Zusammenfassung der praktischen Risiken in
Alltagssprache, kein Ersatz dafür.

**Die Nutzung erfolgt auf eigenes Risiko.** Der Autor haftet nicht für Schäden an Hardware,
Software, Benutzerkonten oder für den Verlust des Zugangs zu Spielen.

### Anti-Cheat: Der Zugang zu Spielen kann verloren gehen

Die Seite *In Spielen* legt über den Treiber ViGEmBus einen **virtuellen Controller** an und
versteckt den echten mit HidHide vor anderen Programmen. Von außen ist ein virtueller Controller
nicht von einem echten zu unterscheiden — genau deshalb schauen Anti-Cheat-Systeme darauf.

| Situation | Einschätzung |
|---|---|
| Kernel-Anti-Cheat (**Riot Vanguard** — Valorant, League of Legends; **FACEIT**) | **Nicht benutzen.** Diese blockieren ViGEmBus schon beim Laden. Im besten Fall startet das Spiel nicht. |
| Wettbewerbstitel allgemein | Nicht empfohlen. Für Werkzeuge auf derselben Grundlage (z. B. reWASD) hat es in Einzelfällen Sperren gegeben. |
| EAC / BattlEye, Einzelspieler-Titel | Meist unproblematisch — Steam Input und DS4Windows nutzen dieselbe Technik und sind millionenfach im Einsatz. **Trotzdem keine Garantie.** |

Auch das Verstecken per HidHide kann für sich genommen auffallen, unabhängig vom virtuellen
Controller. **Die Regeln ändern sich mit jedem Spiel-Patch.** Niemand — dieses Projekt
eingeschlossen — kann zusichern, dass ein bestimmtes Spiel das heute oder morgen toleriert.

Das Programm hat dafür einen **Notschalter**, der beide Treiber mit einem Klick deaktiviert, und
einen Eintrag im Infobereich, der die Brücke ohne Fensteröffnen stoppt. Vor dem Start eines
Wettbewerbsspiels benutzen.

### Kerneltreiber

Die Brücke braucht zwei fremde Kerneltreiber, beide von Nefarius Software Solutions:

- **[ViGEmBus](https://github.com/nefarius/ViGEmBus)** — erzeugt den virtuellen Controller
- **[HidHide](https://github.com/nefarius/HidHide)** — versteckt den echten Controller vor anderen Programmen

**Dieses Programm lädt und installiert sie niemals selbst.** Es erkennt nur, ob sie vorhanden
sind, und öffnet auf Wunsch die offizielle Downloadseite im Browser. Kerneltreiber zu
installieren ist eine Entscheidung, die du selbst triffst — aus einer Quelle, der du vertraust.

### Was das Programm an deinem System ändern kann

Alles Folgende passiert **nur auf Knopfdruck**. Jeder Schritt, der Adminrechte braucht, zeigt
vorher den genauen Befehl im Klartext und löst eine sichtbare UAC-Abfrage aus. Nichts wird
still geändert.

| Aktion | Was passiert | Rückgängig |
|---|---|---|
| HidHide einrichten | Versteckt deinen Controller vor allen Programmen außer diesem; schaltet die Ausblendung scharf | Ja, ein Klick |
| Notschalter | Deaktiviert die Geräte ViGEmBus und HidHide über `pnputil` | Ja, ein Klick |
| Autostart | Legt einen Wert unter `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` an | Ja, Häkchen |

> **Wichtige Falle:** Solange die HidHide-Ausblendung aktiv ist und die Brücke **nicht** läuft,
> sehen Spiele **gar keinen Controller**. Wenn die Eingabe verschwindet: HidHide-Einrichtung auf
> der Brücken-Seite zurücknehmen oder den Notschalter benutzen.

### Undokumentierte Schnittstellen

Mehrere Funktionen rufen XInput-Exporte auf, die keinen Namen, keine Dokumentation und keine
Stabilitätszusage haben (siehe unten). Microsoft darf sie mit jedem Windows-Update ändern oder
entfernen. Jeder dieser Aufrufe ist einzeln abgesichert und meldet „nicht verfügbar", statt
abzustürzen — aber eine künftige Windows-Version kann diese Funktionen schlicht abschalten.

Einer davon, `XInputPowerOffController`, **schaltet deinen Controller aus**. Er liegt hinter
einem eigenen Knopf; nicht versehentlich drücken.

### Keine Verbindung zu den Herstellern

Dies ist ein unabhängiges Hobbyprojekt. Es steht in keiner Verbindung zu Microsoft oder Nefarius
Software Solutions und wird von dort weder unterstützt noch befürwortet. *Xbox* ist eine Marke
der Microsoft Corporation und wird hier nur zur Beschreibung der Kompatibilität verwendet.

### Lizenz

**GNU General Public License v3.0 oder später** — siehe [LICENSE](LICENSE).
Fremdkomponenten und ihre Lizenzen: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## Die Vibration abschalten

Windows hat keinen Schalter „Rumble aus". Ob der Controller vibriert, entscheidet das Spiel,
und es sagt das dem Treiber direkt. Von außen lässt sich das nur überschreiben.

Genau das macht der Blocker: Ein eigener Thread schickt den Motoren durchgehend Stärke 0.
Startet ein Spiel eine Vibration, wird sie spätestens nach einem Intervall (Standard 8 ms)
wieder abgewürgt. Übrig bleibt bestenfalls ein Antippen, das man nicht mehr spürt.

Ein hundertprozentiger Block geht nur über die **Brücke** (siehe unten): Dort landen die
Vibrationsbefehle am virtuellen Controller und werden verworfen, statt übertönt zu werden.

### Alle vier Motoren

Der Xbox-One-Controller hat vier Motoren: zwei große im Griff und je einen kleinen in LT und RT
(die *Impulse Trigger*). **XInput kennt nur die beiden großen** — die Trigger-Motoren tauchen in
der gesamten API nicht auf. Ein reiner XInput-Blocker lässt sie also weiterrumpeln.

Deshalb greift der Blocker auf Wunsch zusätzlich über `Windows.Gaming.Input` zu, wo jeder Motor
einzeln ansprechbar ist. Die Option heißt **„Impulse-Trigger mitblockieren"** und ist
standardmäßig an. Erst damit ist wirklich Ruhe.

---

## Input-Lag

Das Programm sitzt **nicht** im Eingabepfad. Es ist ein eigener Prozess, der den Controller
parallel abfragt; das Spiel holt seine Eingaben weiterhin direkt beim Treiber. Ein Lesevorgang
hier verzögert dort nichts.

Drei Dinge sind trotzdem bewusst so gebaut:

| Problem | Übliche Lösung | Was hier passiert |
|---|---|---|
| Genaues Timing für 8 ms | `SpinWait` | High-Resolution Waitable Timer — der Thread schläft echt, statt einen Kern auszulasten |
| `Sleep(1)` ist ~15,6 ms ungenau | `timeBeginPeriod(1)` | Nicht verwendet, das würde die Timer-Auflösung **systemweit** hochdrehen |
| Live-Anzeige kostet CPU | dauerhaft weiterlaufen | Poll-Thread und UI pausieren komplett, sobald das Fenster minimiert oder im Tray ist |

Der einzige echte Berührungspunkt ist der Blocker selbst, weil er Pakete *an* den Controller
schickt (Out-Endpoint per USB bzw. Bluetooth). Deshalb ist das Intervall einstellbar:

- **8 ms** (Standard) entspricht der üblichen USB-Abfragerate und fällt nicht auf
- **16 ms** für Bluetooth, wenn man ganz sicher gehen will
- **4 ms** wenn der Block maximal scharf sein soll

---

## Undokumentierte Funktionen

`xinput1_4.dll` exportiert mehrere Funktionen **ohne Namen** — sie haben nur eine Ordinalzahl,
stehen in keinem Header und werden intern von Windows selbst benutzt.

Rankommen ist tückischer, als es aussieht: `NativeLibrary.TryGetExport(h, "#103")` funktioniert
**nicht**. .NET reicht den String unverändert an `GetProcAddress` weiter, und für `GetProcAddress`
ist `"#103"` schlicht ein Name, den es nicht gibt. Ordinale erwartet die API als Zahl im Zeiger
selbst (`MAKEINTRESOURCE`) — also muss `GetProcAddress` direkt mit einem `IntPtr` aufgerufen
werden. Das erledigt `NativeOrdinal` in `XInput.cs`.

| Ordinal | Funktion | Genutzt |
|---|---|---|
| `#100` | `XInputGetStateEx` — wie `XInputGetState`, aber **mit Xbox-/Guide-Button** | ja |
| `#101` | `XInputWaitForGuideButton` | nur erkannt |
| `#102` | `XInputCancelGuideButtonWait` | nein |
| `#103` | `XInputPowerOffController` — **schaltet einen kabellosen Controller ab** | ja |
| `#104` | `XInputGetBaseBusInformation` | ja |
| `#108` | `XInputGetCapabilitiesEx` — liefert **Vendor- und Produkt-ID** | ja |

Konkret heißt das im Programm:

- **Xbox-Button** leuchtet in der Live-Ansicht mit. Das normale `XInputGetState` liefert ihn nicht —
  Microsoft filtert ihn heraus, weil er dem System gehört.
- **Modellerkennung.** Das öffentliche `XInputGetCapabilities` sagt nur „Gamepad". Über `#108`
  kommen VID/PID heraus, und damit das genaue Modell — Xbox One S, Elite Series 2, Series X|S usw.
- **Controller ausschalten** per Knopfdruck, als hätte man den Xbox-Button gedrückt gehalten.

Der Aufbau der `#104`-Struktur ist nirgends dokumentiert. Ein Abgleich mit `#108` zeigt aber,
dass die ersten sechs Bytes Vendor-ID, Produkt-ID und Version als 16-Bit-Werte in Little-Endian
sind — das Programm deutet sie entsprechend und zeigt zusaetzlich die Rohbytes.

`#101` wird bewusst nicht aufgerufen: Die Funktion blockiert den aufrufenden Thread und ihre
Parameter sind nicht belastbar dokumentiert.

Dazu kommt `XInputGetKeystroke` — dokumentiert, aber praktisch ungenutzt. Statt eines Zustands
liefert XInput hier eine **Ereignis-Warteschlange** mit Down, Up und einem Autorepeat, den XInput
selbst erzeugt. Auch Stickrichtungen kommen als eigene Tasten an. Unter „Versteckte APIs" gibt es
dafür einen Mitschnitt.

> Undokumentiert heißt: Microsoft darf das jederzeit ändern. Jeder dieser Aufrufe ist einzeln
> abgesichert und meldet im Zweifel „nicht verfügbar", statt das Programm mitzureißen.

---

## Kalibrierung (Stick-Drift)

> Die Kalibrierung allein wirkt nur in diesem Programm. Damit sie auch **in Spielen** ankommt,
> braucht es die Brücke — siehe Abschnitt „In Spielen".

Der Assistent unter **Kalibrierung** korrigiert drei Dinge, in dieser Reihenfolge:

1. **Nullpunkt** — die Ruhelage ist selten exakt `(0,0)`. Gemessen wird über 3 Sekunden bei
   losgelassenen Sticks, der Mittelwert wird künftig abgezogen. Das ist die eigentliche
   Drift-Korrektur.
2. **Reichweite** — kaum ein Stick erreicht in alle vier Richtungen dieselben Maximalwerte.
   8 Sekunden am äußeren Rand im Kreis führen, dann wird jede Richtung mit ihrer eigenen
   gemessenen Spanne normiert. Optional, überspringbar.
3. **Deadzone** — radial, **mit Nachskalierung**. Ohne die würde der Wert am Rand der Deadzone
   von 0 auf den Deadzone-Betrag springen; so beginnt er sauber bei 0. Vorgeschlagen wird ein
   Wert knapp über dem gemessenen Zittern, per Regler änderbar.

**„Nur Nullpunkt neu setzen"** ist der Schnellweg: 2 Sekunden messen, Reichweite und Deadzone
bleiben unverändert.

### Warum die Mitte zweimal gemessen wird

Nach der Reichweitenmessung prüft der Assistent die Ruhelage ein zweites Mal. Der Grund ist ein
Effekt, den eine einzelne Messung nicht zeigen kann:

Bei einem Testcontroller lag die Ruhelage über 643 Messwerte hinweg **absolut konstant** — Streuung
exakt null. Zwischen Messungen, die Minuten auseinander lagen, wanderte sie aber um bis zu 2900
Einheiten. Der Stick kommt also nicht an dieselbe Stelle zurück, sondern je nachdem, wohin er
zuletzt gedrückt wurde (Stiction).

Folgen für die Kalibrierung: Die Mitte wird auf den Mittelwert beider Messungen gelegt, und die
Deadzone muss diesen Wanderbereich abdecken — sonst käme das Wandern als Phantom-Eingabe durch.
Eine Deadzone allein aus dem momentanen Zittern abzuleiten wäre bei einem solchen Stick viel zu
klein (dort: 3 % statt der nötigen ~9 %).

### Befund nach der Reichweitenmessung

Schritt 2 sagt anschließend, *was* mit dem Stick los ist. Zwei Zustände sehen in der Anzeige gleich
aus — „geht nach einer Seite schlechter" — haben aber gegensätzliche Folgen:

| Befund | Bedeutung | Behebbar? |
|---|---|---|
| Beide Seiten am Vollausschlag | gesunder Stick | nichts zu tun |
| Eine Seite läuft an, die andere bleibt zurück | **verschobener Nullpunkt** | die zurückbleibende Seite vollständig; am angelaufenen Ende bleibt etwas Stickweg ohne Wirkung |
| Beide Seiten bleiben zurück | Stick erreicht den Vollausschlag nicht | vollständig |

Der mittlere Fall ist der häufigste. Beispiel bei einer Ruhelage von `+1654`: rechts läuft der Wert
schon bei `32767` an die Obergrenze, links kommt er nur bis `-31114` — also 5 % zu kurz. Ohne
Kalibrierung liefert Vollausschlag links nur `-0,950`, rechts `1,000`. Nach der Kalibrierung
erreichen **beide Seiten exakt `±1,000`**, und die Ruhelage liegt bei `0,000`.

Was bleibt: am angelaufenen Ende bewirken die letzten Millimeter nichts mehr. Diese Information ist
im Wandler bereits verloren, keine Software holt sie zurück.

Die Vorschau zeigt roh und kalibriert nebeneinander — bei losgelassenen Sticks muss der rechte
Punkt exakt in der Mitte stehen und dort ruhig bleiben.

Profile liegen in `%AppData%\XboxControllerTool\calibration.json`, ein Eintrag je Gerät. Der
Schlüssel kommt aus VID/PID (`XInputGetCapabilitiesEx`), damit ein Controller sein Profil behält,
auch wenn XInput ihm beim nächsten Mal einen anderen Slot gibt.

Die Rechnung ist mit Testfällen abgesichert: Ruhelage → exakt `(0,0)`, Vollausschlag → exakt
`±1.000`, kein Sprung am Deadzone-Rand, streng monoton über den ganzen Weg, Betrag auf der
Diagonale nie über 1.

---

## Was sonst noch drin ist

- **Live-Ansicht** — Sticks mit Deadzone-Ring, Trigger, alle Tasten, Akkustand, Verbindungsart
- **Stick-Drift-Test** — misst die größte Auslenkung im Ruhezustand und vergleicht sie mit der
  Deadzone. Damit lässt sich belegen, ob ein Stick wirklich driftet
- **Tray-Betrieb** — Fenster schließen legt das Programm in den Infobereich, der Blocker läuft weiter
- **Autostart** — optional, nur für den aktuellen Benutzer (`HKCU\...\Run`), keine Adminrechte

Einstellungen liegen in `%AppData%\XboxControllerTool\settings.json`.

---

## In Spielen (die Brücke)

> ### ⚠ Anti-Cheat zuerst lesen
>
> Ein virtueller Controller ist von außen nicht von einem echten zu unterscheiden — genau deshalb
> schauen Anti-Cheat-Systeme darauf.
>
> **Nicht benutzen** bei Spielen mit Kernel-Anti-Cheat wie **Riot Vanguard** (Valorant, League of
> Legends) oder **FACEIT**. Die blockieren ViGEmBus schon beim Laden. Für Werkzeuge auf derselben
> Grundlage (z. B. reWASD) hat es in Einzelfällen Sperren gegeben.
>
> **Meist unproblematisch** bei Einzelspieler-Titeln und bei EAC/BattlEye — Steam Input und
> DS4Windows arbeiten mit derselben Technik und sind millionenfach im Einsatz. Eine Garantie ist
> das trotzdem nicht; die Regeln ändern sich mit jedem Patch.
>
> Auch das Verstecken per HidHide kann auffallen, unabhängig vom virtuellen Controller. Im Zweifel:
> Brücke aus, bevor ein Wettbewerbsspiel startet — geht auch über das Symbol im Infobereich.

Ohne diese Seite wirkt die Kalibrierung nur in diesem Programm — Spiele fragen XInput selbst ab
und bekommen die Rohwerte. Die Brücke löst das:

```
echter Controller  →  XInput lesen  →  Kalibrierung  →  virtueller Xbox-360-Controller  →  Spiel
                   ←──────── Vibration: durchreichen oder verwerfen ←────────
```

Warum Xbox 360 als virtuelles Gerät: Das 360-Protokoll ist genau das, was XInput spricht — Achsen,
Trigger und Tastenbits liegen eins zu eins so, wie XInput sie liefert. Verlustfrei, ohne Umrechnung.

**Der Rückkanal ist der zweite Gewinn.** Vibrationsbefehle landen am virtuellen Pad, nicht am
echten Controller. Wer sie dort verwirft, hat die Vibration *wirklich* abgeschaltet — der Befehl
erreicht die Motoren nie. Das ist etwas anderes als der Blocker auf der Seite „Vibration", der
nur übertönt.

### Voraussetzungen

| | |
|---|---|
| **ViGEmBus** | Treiber für den virtuellen Controller. [github.com/nefarius/ViGEmBus/releases](https://github.com/nefarius/ViGEmBus/releases) |
| **HidHide** | Versteckt den echten Controller vor Spielen — sonst sehen sie beide und du bekommst doppelte Eingaben. [github.com/nefarius/HidHide/releases](https://github.com/nefarius/HidHide/releases) |

Die Seite prüft beides und zeigt an, was fehlt. HidHide richtet sie auf Knopfdruck ein — mit
sichtbarer UAC-Abfrage und dem vollständigen Befehl im Klartext davor. Von allein wird nichts
umgestellt.

### Notschalter

Anti-Cheat stört sich meist nicht daran, *dass* ein virtueller Controller benutzt wird, sondern
daran, dass der Treiber überhaupt geladen ist. **„Treiber abschalten"** deaktiviert deshalb beide
Geräte über `pnputil` — dasselbe wie „Gerät deaktivieren" im Geräte-Manager. Deaktivierte Geräte
laden ihren Treiber nicht; danach ist der Rechner unauffällig, ohne dass etwas deinstalliert werden
muss. Ein Klick macht es rückgängig.

Der Ablauf beim Abschalten ist bewusst in dieser Reihenfolge: erst die Brücke stoppen, dann die
HidHide-Ausblendung lösen, dann die Treiber deaktivieren. Andersherum stünde man kurzzeitig ganz
ohne sichtbaren Controller da.

Für den Vorgang startet sich das Programm einmal selbst mit Adminrechten und beendet sich danach
wieder — so gibt es genau eine UAC-Abfrage statt einer pro Befehl.

### Latenz

Es kommt genau **eine Abtastperiode** dazu, plus die Übergabe an den Treiber. Bei 1000 Hz sind das
im Mittel 0,5 ms, insgesamt ungefähr 1 ms. Deshalb:

- Abtastung standardmäßig mit **1000 Hz**, nicht mit der Anzeigerate
- Ein Bericht geht nur raus, wenn sich tatsächlich etwas geändert hat
- Derselbe High-Resolution Timer wie beim Blocker — kein Busy-Waiting

Wer diese Millisekunde nicht ausgeben will, lässt die Brücke aus und bleibt beim treiberfreien
Blocker. Der kostet nichts an Latenz, lässt aber ein kurzes Zucken durch und die Kalibrierung
bleibt auf dieses Programm beschränkt.

### Zwei Fallen, die beim Testen aufgefallen sind

**Ein Bericht aus lauter Nullen wird nicht übertragen.** Ein frisch angemeldetes virtuelles Pad
steht intern schon auf Null. Wird derselbe Zustand gesendet, ändert sich nichts — also geht kein
Paket raus, XInput zeigt weiter den uninitialisierten Zustand, und die Paketnummer bleibt stehen.

Das trifft hier zwangsläufig zu: Ein *kalibrierter* Stick in Ruhe ergibt exakt `(0,0)`. Ohne
Gegenmaßnahme hätte das Pad also nie einen echten Bericht gesendet, solange der Controller
unbewegt bleibt — im Spiel wäre statt der Mitte dauerhaft Müll angekommen. `VirtualPad.Prime()`
schickt deshalb nach dem Verbinden einmal einen Wert ungleich null und danach die Ruhestellung.

**`IXbox360Controller.UserIndex` ist nicht der XInput-Slot.** Gemessen lag das Pad auf XInput-Slot 2,
während `UserIndex` 0 meldete; in anderen Durchläufen wirft die Eigenschaft direkt nach dem
Verbinden. Wer sich darauf verlässt, liest im schlimmsten Fall aus dem eigenen virtuellen Pad und
schreibt wieder hinein. Verlässlich ist nur der Vergleich der belegten Slots vorher und nachher.

Zusätzlich schickt die Brücke auch ohne Änderung alle 250 ms einen Bericht. Ein ruhender Stick
erzeugt sonst nie einen neuen — ein einmal falscher Stand bliebe dauerhaft stehen.

### Rückkopplungsschutz

Der gefährlichste Fehler wäre, aus dem virtuellen Pad zu lesen und wieder hineinzuschreiben.
Deshalb ermittelt die Brücke beim Start den XInput-Slot des virtuellen Controllers (über
`UserIndex`, ersatzweise durch Vergleich der belegten Slots vorher/nachher), bricht ab, wenn er
mit der Quelle zusammenfällt, und schließt ihn aus der automatischen Slot-Suche aus.

---

## Was auch mit der Brücke nicht geht

- **Tastenbelegung umbauen.** Technisch wäre es über den virtuellen Controller möglich, ist aber
  nicht eingebaut.
- **Die Kalibrierung in den Controller schreiben.** Siehe unten.

---

## Warum die Kalibrierung nicht in den Controller passt

Naheliegender Gedanke: Wenn die Korrektur im Controller selbst säße, bräuchte es weder virtuellen
Controller noch Treiber — und kein Anti-Cheat hätte etwas zu beanstanden. Geht aber nicht:

**Es gibt keine dokumentierte Schnittstelle dafür.** Xbox-Controller sprechen am USB- und
Funkanschluss das proprietäre **GIP** (Gaming Input Protocol). Microsoft hat es nie veröffentlicht.
Eine Werkskalibrierung liegt im Controller, aber kein öffentlicher Befehl liest oder schreibt sie.

**Über Bluetooth erst recht nicht.** Dort meldet sich der Controller als gewöhnliches HID-Gerät.
Der Herstellerkanal, über den solche Befehle überhaupt liefen, existiert auf diesem Weg nicht.

**Microsofts eigenes Werkzeug kann es auch nicht.** Die Xbox-Zubehör-App speichert auf einem
normalen Series-Controller nur Tastenbelegung im Gerät. Stick-Kurven, Deadzones und Empfindlichkeit
gibt es dort ausschließlich beim **Elite Series 2**, der drei Profile intern ablegt — und selbst
dort keine Neukalibrierung des Nullpunkts.

**Und der Preis eines Fehlversuchs ist hoch.** Zurückgebliebe wäre nur, Herstellerbefehle zu raten
und in den Firmware-Speicher zu schreiben. Ein falscher Wert an der falschen Stelle macht den
Controller dauerhaft unbrauchbar. Dafür gibt es keinen Rückweg.

### Was auf Hardware-Ebene wirklich hilft

| | |
|---|---|
| **Firmware aktualisieren** | Xbox-Zubehör-App aus dem Microsoft Store. Behebt gelegentlich Stick-Probleme. |
| **Elite Series 2** | Speichert Stick-Kurven und Deadzones tatsächlich im Controller — anti-cheat-unsichtbar, weil das Gerät selbst schon korrigierte Werte liefert. |
| **Sticks tauschen** | Drift ist Verschleiß an den Potentiometern. Hall-Effekt-Module verschleißen nicht und sind die einzige dauerhafte Lösung. |

---

## Quellcode

```
XboxControllerTool/
  Calibration.cs        Stick-Kalibrierung: Rechnung und Profilablage
  BridgeService.cs      Weiterleitung echt -> virtuell, inklusive Vibrations-Rueckkanal
  VirtualPad.cs         virtueller Xbox-360-Controller ueber ViGEmBus
  HidHideManager.cs     Steuerung von HidHide ueber dessen CLI
  DriverControl.cs      Treiber per pnputil ab- und wieder anschalten
  XInput.cs             P/Invoke-Wrapper, lädt xinput1_4 → 1_3 → 9_1_0 dynamisch
  XInputSecrets.cs      die undokumentierten Ordinal-Exporte
  ImpulseTriggers.cs    Windows.Gaming.Input für die Trigger-Motoren
  PrecisionTimer.cs     High-Resolution Waitable Timer
  ControllerService.cs  Poll-Thread + Blocker-Thread
  MainForm.cs           Oberfläche
  Theme.cs / Widgets.cs Darstellung
```

Neu bauen:

```bash
dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o ..\Programm
```

Ohne `--self-contained false` wird die komplette .NET-Runtime mit eingepackt (~126 MB statt ~24 MB).
