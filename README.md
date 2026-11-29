# FRITZ!OS 8.51: DNS-Ausfall bei einem übernommenen WireGuard-Full-Tunnel

Nach dem Update einer FRITZ!Box 7590 von FRITZ!OS 8.25 auf 8.51 funktionierte die Namensauflösung über die FRITZ!Box bei aktiviertem WireGuard-Full-Tunnel nicht mehr. Eine ergänzte DNS-Angabe in der Importdatei und der anschließende Neuimport des Profils stellten die Funktion wieder her.

Dies ist ein dokumentierter Einzelfall vom 29. November 2026. Er beweist weder einen allgemeinen Fehler aller 8.51-Installationen noch einen bestimmten Migrationsfehler. DNS-Ergänzung und Neuimport wurden gemeinsam durchgeführt; ihre Einzelwirkungen wurden nicht getrennt getestet.

## Fehlerbild

- FRITZ!Box 7590, ausdrücklich kein AX-Modell; Update von 8.25 auf 154.08.51.
- Bestehender WireGuard-Full-Tunnel zu einem eigenen Linux-Server.
- Kill-Switch aus, keine Gerätebeschränkung, automatische MTU.
- Ohne Tunnel funktionierte die Namensauflösung über die FRITZ!Box.
- Mit Tunnel scheiterten Aufrufe auf Geräten mit automatischem DNS.
- Ein vorübergehend direkt am Endgerät eingetragener Resolver ließ denselben Test mit aktiviertem Tunnel funktionieren. Das diente ausschließlich der Eingrenzung.

Der anfängliche Eindruck war ein Unterschied zwischen LAN und WLAN. Der anschließend belegte Unterschied lag beim DNS-Pfad. Eine allgemeine Aussage über LAN- gegenüber WLAN-Verhalten lässt sich daraus nicht ableiten.

## Was die Diagnose zeigte

Die FRITZ!Box erhielt im LAN-Mitschnitt bei aktivem altem Tunnelprofil 232 DNS-Anfragepakete, gab im betrachteten Abschnitt aber keine DNS-Antworten zurück. Nach Abschaltung des Tunnels kamen Antworten wieder an. Paketanzahlen enthalten Wiederholungen und entsprechen nicht der Anzahl unterschiedlicher Namensauflösungen.

Supportdaten aus einem späteren Zeitfenster mit demselben Fehlerbild zeigten:

- leere aktive DNS-Serverlisten;
- eine leere VPN-DNS-Zuordnung;
- wiederholtes Hinzufügen und sofortiges Entfernen aller acht angebotenen Resolver;
- 44 vollständige Aufnahme-/Entfernungszyklen je Resolver innerhalb des untersuchten Logfensters, mit typischer Lebensdauer von nur einer Millisekunde.

Am VPN-Server kam der beobachtete Verkehr weiterhin mit der zugelassenen Tunnel-Quelladresse an. Direkt adressierte DNS-Abfragen konnten den Tunnel passieren und beantwortet werden. Eine Ausweitung der serverseitigen Quelladressregeln war für die Reparatur nicht erforderlich.

## Durchgeführte Reparatur

Vor dem Austausch wurde die FRITZ!Box-Konfiguration mit Kennwort exportiert. Originalprofil, Schlüssel, Einstellungen und Rückweg lagen gesichert vor. Die Sicherungsdatei wurde auf Vollständigkeit und Prüfsumme geprüft; ein tatsächlicher Wiederherstellungstest wurde nicht durchgeführt.

In einer Kopie der ursprünglichen Importdatei wurde im vorhandenen Abschnitt `[Interface]` genau eine Zeile ergänzt:

```ini
[Interface]
DNS = 8.8.8.8
```

Das ist nur ein Ausschnitt. Alle bestehenden Zeilen einschließlich privatem Schlüssel und Adresse bleiben erhalten. Der Ordner enthält keine vollständige importierbare VPN-Konfiguration. Die Datei [dns-ergaenzung.diff](dns-ergaenzung.diff) zeigt ausschließlich die Ergänzung.

`8.8.8.8` ist der in diesem Fall getestete Resolver. Daraus folgt keine allgemeine Pflicht, diesen Anbieter zu verwenden. Für eine andere Umgebung muss der vorgesehene Resolver über deren Tunnel erreichbar sein; andere Resolver wurden in diesem Reparaturversuch nicht geprüft.

Danach wurde ausschließlich die betroffene Verbindung über den regulären WireGuard-Assistenten der FRITZ!Box ersetzt und die ergänzte Datei importiert. Full-Tunnel, Geräteumfang, Kill-Switch, Ausschlüsse und MTU-Einstellung wurden beibehalten. Der Server blieb unverändert. Vor einem vergleichbaren Austausch müssen Originalprofil und eine verwendbare Konfigurationssicherung verfügbar sein; das alte Profil nicht vor Sicherung des Rückwegs entfernen.

## Ergebnis

Die anschließenden Supportdaten zeigen den eingetragenen Resolver als aktiven Server mit Quelle `VPN`. Die VPN-DNS-Liste ist gefüllt. Der aktive Resolver wird nicht mehr fortlaufend entfernt. Andere Resolver wurden während des Umschaltens vorübergehend hinzugefügt bzw. entfernt; die frühere dauernde Schleife mit leerer aktiver Liste kehrte im beobachteten Fenster nicht zurück.

Die Routerstatistik enthält 372 Anfragen, 368 Antworten ohne DNS-Fehler, drei NXDOMAIN-Antworten und einen Timeout. Nach dem Timeout wurde derselbe Resolver erneut erfolgreich ausgewählt. Die Reparatur bedeutet deshalb nicht, dass jede einzelne Anfrage fehlerfrei gewesen wäre.

Eine anschließende fünfminütige Servermessung erfasste 606 DNS-Anfragen und 605 zugehörige Antworten am Tunnel. Die letzte Anfrage lag nur rund 0,35 Sekunden vor Messende; ihre Antwort blieb im Mitschnitt offen. Es gab keine Capture-Socket-Drops oder erhöhten WireGuard-Interface-Dropzähler. Einzelne andere Firewall- und globale Conntrack-Zähler stiegen; sie wurden nicht als Ursache des behobenen DNS-Ausfalls nachgewiesen. Eine allgemeine Verlustfreiheit wird nicht behauptet.

Auf den getesteten Geräten funktionierten Webseiten und Fast.com wieder mit **automatischem DNS**. Eine angeforderte Streaming-Probe von ungefähr zwei Minuten wurde mit durchgehendem Bild und Ton bestätigt. Nicht sämtliche vorhandenen Geräte wurden einzeln protokolliert; eine umfassende Langzeitabnahme steht damit nicht fest.

Die während der Diagnose ausgeschaltete Layer-2-Beschleunigung wurde anschließend vom Betreiber wieder eingeschaltet. Laut Rückmeldung funktionierte der Betrieb weiterhin. Diese Rückkehrprüfung ist eine Nutzerbeobachtung; dafür wurde kein weiterer Paketmitschnitt erstellt. Dauerhaft abgeschaltete Layer-2-Beschleunigung war in diesem Fall für die wiederhergestellte Funktion nicht erforderlich.

## Einordnung und Grenzen

Die zentrale DNS-Zuordnung der FRITZ!Box wurde korrigiert. Eine manuelle DNS-Konfiguration der Endgeräte ist für diesen reparierten Zustand nicht nötig.

Offen bleibt, ob ein Fehler bei der Profilmigration, eine geänderte Behandlung eines Profils ohne DNS-Angabe oder ein anderer interner Zustand den ursprünglichen Ausfall ausgelöst hat. Auch die Verbreitung über weitere Geräte oder Modelle ist unbekannt.

Nur die Importdatei hatte exakt eine zusätzliche Zeile. Beim Neuimport änderten sich außerdem automatisch erzeugte Routerattribute, unter anderem der lokale Listen-Port und ein ungenutzter manueller MTU-Wert. Die MTU-Automatik und die wirksame MTU blieben gleich. Der gesamte Routerzustand war deshalb nicht bytegleich.

Dieser Bericht enthält bewusst keine Schlüssel, echten Endpunkte, Roh-Supportdaten, Konfigurationssicherungen oder Paketmitschnitte. Die vollständigen Nachweise bleiben privat. An den Hersteller wurden keine Daten übermittelt.
