🌍 **Deutsch** ∙ [English](guide-en.md) ∙ [Français](guide-fr.md) ∙ [Startseite](../README.md)

# Lag-Spitzen bei devolo Magic Powerline-Adaptern beheben

Diese Anleitung zeigt, wie du herausfindest, ob deine Powerline-Adapter die Lags verursachen, und wie du sie behebst, indem du den Stromsparmodus ausschaltest.

> [!TIP]
> **Keine Zeit?** Öffne die Webseite **jedes** Adapters, gehe zu **System > Verwaltung**, entferne den Haken bei **Stromsparmodus aktiviert** und speichere. Details stehen in [Schritt 2](#schritt-2-stromsparmodus-ausschalten).

- [Ist diese Anleitung etwas für dich?](#ist-diese-anleitung-etwas-für-dich)
- [Betroffene Modelle](#betroffene-modelle)
- [Woher das Problem kommt](#woher-das-problem-kommt)
- [Schritt 1: Messen, bevor du etwas änderst](#schritt-1-messen-bevor-du-etwas-änderst)
- [Schritt 2: Stromsparmodus ausschalten](#schritt-2-stromsparmodus-ausschalten)
- [Schritt 3: Erneut messen](#schritt-3-erneut-messen)
- [Unsere Ergebnisse](#unsere-ergebnisse)
- [Immer noch Lags?](#immer-noch-lags)
- [Was nichts gebracht hat](#was-nichts-gebracht-hat)
- [Änderung rückgängig machen](#änderung-rückgängig-machen)
- [FAQ](#faq)
- [Quellen](#quellen)

## Ist diese Anleitung etwas für dich?

Ja, wenn:

- dein PC oder deine Konsole über devolo Magic Powerline-Adapter mit dem Router verbunden ist;
- dein Spiel immer wieder für einen Sekundenbruchteil einfriert oder ein Lag-Symbol anzeigt;
- deine Downloadgeschwindigkeit in Ordnung ist.

Wir haben es mit diesem Aufbau getestet:

| Standort | Adapter | Firmware |
|---|---|---|
| Am Router | devolo Magic 1 LAN 1-1 | 7.12.9.142 |
| Am PC | devolo Magic 1 WiFi 2-1 | 6.0.1 |

Das Spiel war Overwatch, unter Windows 10 mit Glasfaseranschluss.

## Betroffene Modelle

Die Handbücher dieser Modelle beschreiben dieselbe Einstellung, und fast alle warnen vor höherer Latenz. Gemessen haben wir nur an zwei Modellen.

| Modell | Status | Stromsparmodus ab Werk, laut Handbuch |
|---|---|---|
| Magic 1 LAN 1-1 | ✅ Getestet | [2018](https://www.avxperten.dk/files/179523/mmo_62343043_1542640444_7673_1294.pdf): **an**<br>[spätere Ausgabe](https://manuals.plus/m/2632798a6e080abc1bd605b765d27009933d9c4baff962d655dcbccfb9fc1a7f): **aus** |
| Magic 1 WiFi 2-1 | ✅ Getestet | [2018](https://www.avxperten.dk/files/179519/mmo_62343046_1542618984_1914_27473.pdf): unklar¹<br>[2021](https://gzhls.at/blob/ldb/1/4/d/b/00d99cffc8207f0d111ad56a334b22cdbdc8.pdf): **aus** |
| Magic 1 WiFi mini | 📖 Laut Handbuch | [Handbuch](https://m.media-amazon.com/images/I/B1kAgo6H3qS.pdf): **aus** |
| Magic 2 LAN 1-1 | 📖 Laut Handbuch | [2018](https://asset.conrad.com/media10/add/160267/c1/-/de/001826344ML01/bedienungsanleitung-1826344-devolo-magic-2-lan-powerline-erweiterungsadapter-8255-ch-powerline-2400-mbits.pdf): **an**<br>[aktuelle Ausgabe](https://www.devolo.de/media/ab/ba/ea/1753864023/Manual_devolo_Magic_2_LAN_DE_EN_FR_NL.pdf): **aus** |
| Magic 2 LAN triple | 📖 Laut Handbuch | [Handbuch](https://asset.conrad.com/media10/add/160267/c1/-/en/002150839ML00/upute-za-rukovanje-2150839-devolo-magic-2-lan-triple-starter-kit-powerline-pocetni-komplet-8517-eu-powerline-2400-mbits.pdf): **aus** |
| Magic 2 LAN DINrail | 📖 Laut Handbuch | [Handbuch](https://gzhls.at/blob/ldb/6/5/c/2/4c34171483691f74e40ce8256bcd869835ec.pdf): **aus** |
| Magic 2 WiFi next | 📖 Laut Handbuch | [Handbuch](https://www.devolo.pl/media/30/b3/76/1753864182/Manual_devolo_Magic_2_WiFi_next_DE_EN_FR_NL.pdf): **aus** |
| Magic 2 WiFi 6 next | 📖 Laut Handbuch | [Handbuch](https://www.devolo.de/media/fa/30/62/1779284429/devolo_Magic_2_WiFi_6_next_DE_EN_ES_FR_NL.pdf): **aus** |
| Magic 2 WiFi 2-1 | 📖 Laut Handbuch | [2018](https://images-eu.ssl-images-amazon.com/images/I/A1yG6-hfvDS.pdf): unklar¹<br>2021: **aus** |

<sub>¹ Die WiFi-Handbücher von 2018 nennen den Standby „Stromsparmodus“. Sie lassen daher keinen Schluss zu.</sub>

Verlass dich nicht auf die Werkseinstellung: Bei unseren beiden Adaptern war der Stromsparmodus eingeschaltet. **Sieh immer selbst nach**, auch bei einem Magic 2. Hast du eines der nicht getesteten Modelle? [Teile deine Messwerte](../../../issues).

## Woher das Problem kommt

```mermaid
flowchart LR
    PC[PC] -- Ethernet --> A[Adapter<br>am PC]
    A -- "Stromleitung<br>⚠️ hier entsteht die Verzögerung" --> B[Adapter<br>am Router]
    B -- Ethernet --> R[Router]
    R --> I((Internet))
```

Der Stromsparmodus startet, wenn wenig Daten durch den Adapter fließen. devolo warnt auf der Einstellungsseite selbst, dass sich die Latenz verschlechtern kann.

Ein Onlinespiel sendet kleine Pakete, dutzende Male pro Sekunde. Das sind sehr wenig Daten, also kann der Adapter **mitten im Spiel** in den Stromsparmodus wechseln. Die Pakete gehen nicht verloren, sie kommen zu spät an.

Ein Speedtest sendet viele Daten und löst diesen Modus daher vermutlich nie aus. Deshalb kann deine Geschwindigkeit perfekt aussehen, während dein Spiel ruckelt.

## Schritt 1: Messen, bevor du etwas änderst

1. Finde die Adresse deines Routers, zum Beispiel `192.168.1.1`. Bei einer FRITZ!Box ist es meist `192.168.178.1`. Führe unter Windows `ipconfig` aus und suche nach **Standardgateway**.
2. Beende alle Downloads und pinge den Router 100-mal an. Ersetze die Adresse durch deine eigene.

   Windows:
   ```powershell
   ping -n 100 192.168.1.1
   ```
   macOS oder Linux:
   ```bash
   ping -c 100 192.168.1.1
   ```
3. Notiere den **Mittelwert** und das **Maximum**.

Liegt das Maximum weit über dem Mittelwert, verzögert etwas die Verbindung zwischen PC und Router. Sind die Werte niedrig und gleichmäßig, liegt es wahrscheinlich nicht an den Adaptern: Weiter geht es bei [Immer noch Lags?](#immer-noch-lags)

## Schritt 2: Stromsparmodus ausschalten

> [!IMPORTANT]
> Mach das bei **allen** Adaptern, nicht nur bei dem am PC.

1. Suche die Adresse jedes Adapters in der Geräteliste deines Routers. Auch die kostenlose **devolo Home Network App** und die Software **devolo Cockpit** können die Seite des Adapters öffnen.
2. Öffne diese Adresse im Browser, zum Beispiel `http://192.168.1.10`.
3. Gehe zu **System > Verwaltung**.
4. Entferne den Haken bei **Stromsparmodus aktiviert**. Bei manchen Modellen heißt das Kästchen **Einschalten** und steht unter **Stromsparmodus**.
5. Klicke auf die grüne Schaltfläche zum **Speichern** (Diskettensymbol).
6. Lade die Seite neu und prüfe, ob der Haken weiterhin entfernt ist.
7. Wiederhole das bei den anderen Adaptern.

> [!CAUTION]
> Klicke auf der Seite **Powerline** nicht auf **Powerline-Netzwerk verlassen**. Das würde den Adapter abmelden und deine Verbindung trennen.

Den **Standby-Modus** kannst du eingeschaltet lassen. Er startet nur, wenn kein eingeschaltetes Gerät am Adapter angeschlossen ist.

## Schritt 3: Erneut messen

Führe denselben Befehl wie in [Schritt 1](#schritt-1-messen-bevor-du-etwas-änderst) aus und vergleiche. Vor allem das Maximum sollte sinken.

Spiele danach ein paar Runden: Das ist der Test, der wirklich zählt.

## Unsere Ergebnisse

Jede Spalte entspricht einer einminütigen Messung an einem PC im Leerlauf, mit 750 bis 860 Pings pro Ziel.

| | Vorher | Ohne Stromsparmodus |
|---|---|---|
| Ping zum Router, Median | 5 ms | **1 ms** |
| Ping zum Router, schlechtester Wert | 115 ms | **17 ms** |
| Ping ins Internet, Median | 13 ms | **6 ms** |
| Ping ins Internet, schlechtester Wert | 119 ms | **20 ms** |
| Internet-Pings über 20 ms | 5,7 % | **0 %** |
| Verlorene Pings | 0 | 0 |

> [!NOTE]
> Diese Zahlen stammen aus einem einzigen Haushalt, bei geschlossenem Spiel. Eine vollständige Spielsitzung haben wir seit der Änderung noch nicht aufgezeichnet.

## Immer noch Lags?

Probiere es in dieser Reihenfolge:

1. **Stecke die Adapter direkt in die Wandsteckdose**, nie in eine Steckdosenleiste. Eine einzelne Steckdose ist besser als eine in einer Reihe.
2. **Stecke deine Steckdosenleiste in die integrierte Steckdose des Adapters**, falls er eine hat. Ihr Filter verringert Störungen durch Netzteile. Beachte die maximale Leistung, die auf dem Adapter steht.
3. **Behalte deinen Prozessor im Blick.** Bei uns kamen einige Hänger vom Prozessor, der 100 % erreichte. Eine Begrenzung der Bildrate im Spiel entlastet ihn.
4. **Teste einen Abend lang ein langes Ethernet-Kabel** zwischen PC und Router. Verschwinden die Lags, liegt es an der Powerline-Verbindung.
5. **Lass das Kabel liegen**, wenn du kannst. Nur so verschwindet die Verzögerung durch Powerline vollständig.

## Was nichts gebracht hat

**Volle Sendeleistung.** Auf der Seite **Powerline** gibt es einen Kompatibilitätsmodus, der das Signal abschwächt, um VDSL-Leitungen zu schützen. Wir haben von automatisch auf volle Leistung (**Full power**) umgestellt: Der Unterschied ist zu klein, um zu zählen.

| | Ohne Stromsparmodus | + Full power |
|---|---|---|
| Ping zum Router, Median | 1 ms | 2 ms |
| Ping zum Router, schlechtester Wert | 17 ms | 14 ms |

Wenn du oder deine Nachbarn VDSL nutzen, lass den automatischen Modus eingeschaltet.

**Neue Adapter kaufen.** Das hätten wir fast getan. Prüfe zuerst diese Einstellung, sie kostet nichts.

## Änderung rückgängig machen

Gehe bei jedem Adapter wieder zu **System > Verwaltung**, setze den Haken beim Stromsparmodus und speichere.

## FAQ

**Steigt dadurch meine Stromrechnung?**
Kaum. Das Handbuch des Magic 1 LAN nennt höchstens 3,2 W.

**Ist die Einstellung ab Werk aktiv?**
Das hängt von Modell und Baujahr ab, siehe [Betroffene Modelle](#betroffene-modelle). Sieh bei deinem Gerät nach.

**Kann die Einstellung zurückkommen?**
Ja, nach dem Zurücksetzen. Wer die Taste am Adapter länger als 10 Sekunden drückt, löscht seine Einstellungen.

**Funktioniert das auch bei anderen Marken?**
Wir haben nur devolo Magic 1 getestet. Haben deine Adapter eine Stromsparfunktion, kannst du denselben Vorher-Nachher-Test machen.

## Quellen

- [Handbuch devolo Magic 1 LAN](https://www.devolo.com/media/73/84/36/1753864013/Manual_devolo_Magic_1_LAN_DE_EN_FR_NL.pdf) (aktuelle Ausgabe, PDF)
- [Handbuch devolo Magic 2 LAN](https://www.devolo.fr/media/ab/ba/ea/1753864023/Manual_devolo_Magic_2_LAN_DE_EN_FR_NL.pdf) (aktuelle Ausgabe, PDF)
- Handbuch devolo Magic 1 LAN, französische Ausgabe, Version 1.0, September 2018: Stromsparmodus und Standby (S. 28), Steckdosen (S. 16 und 30)
- [Spätere Ausgabe des Handbuchs zum Magic 1 LAN](https://manuals.plus/m/2632798a6e080abc1bd605b765d27009933d9c4baff962d655dcbccfb9fc1a7f) (Englisch), in der der Stromsparmodus ab Werk ausgeschaltet ist
