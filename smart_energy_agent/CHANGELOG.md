# Changelog

## 0.15.0

- Ladevorgänge (Verlauf) und Räume (Analysen) sortierbar: Klick auf einen Spaltenkopf, noch einmal dreht die Richtung; die Wahl bleibt gespeichert, Summe bleibt unten
- Tabellen: Kopfzeile mit denselben Ecken wie ihr Rahmen, keine runden Köpfe im eckigen Kasten
- Verlauf: Heute, Tag, Woche, Monat, Jahr, bis jetzt und ◀ ▶ stellen die Datumsfelder sofort auf den gewählten Zeitraum
- Handbuch neu: kurz und im gemeinsamen Habitron-Rahmen mit Pfad, Suche, Inhalt, Glossar, Drucken und eigenem Tab; neue Bilder, Bedienung mit der Tastatur; die Hilfe springt zur passenden Stelle
- Oberfläche im gemeinsamen Habitron-Rahmen wie der Smart Configurator: roter Kopf mit Zeichen und Version, Menü links mit Logo, dunkelrote Leiste unten, Schrift Segoe UI
- Hilfe (F1, ?) öffnet rechts neben der Seite wie in den anderen Habitron-Apps – die Seite bleibt stehen; Esc, noch einmal ? oder ein Klick daneben schließt
- Eingabefeld mit Fokus: dunkelroter Strich links vor der Beschriftung, Feld mit dunkelrotem Rand statt rosa Ring
- Verbindung zu Home Assistant und Uhrzeit der letzten Daten links unten in der roten Leiste, auf jeder Seite; gelber Punkt, wenn keine neuen Daten kommen
- Vorgaben im Habitron-Aussehen: Karten, Felder, Knöpfe, Tabellen und Hinweise wie im Smart Configurator
- Seitentitel ohne Symbol – Symbole nur im Menü
- Erklärungen und Dialoge als Habitron-Fenster: Knöpfe bleiben unten sichtbar, Esc oder ein Klick daneben schließt, der Fokus kehrt zum Knopf zurück
- Heute im Habitron-Aussehen: Kennzahlen als Kacheln, Hinweise mit × im Kopf, Plan und Energiebilanz wie im Smart Configurator; am Telefon untereinander
- Strategien: Einleitungen knapp, Erklärungen in der Hilfe (ⓘ)
- Hinweise auf „Heute“ knapp: was los ist im Text, was zu tun ist hinter dem (i); ohne Warnzeichen im Titel
- Energiefluss am PC halb so hoch: Verbraucher kleiner in einer Spalte, Namen daneben; keine Linie kreuzt mehr eine Beschriftung
- Energiebilanz: Autarkie und Eigenverbrauch als Balken mit Wert
- Analysen knapper: Energiebilanz nur mit Werten (Bezugskosten und Einspeisevergütung als eigene Zeilen), Erklärungen von Tarifvergleich, Investition und Heizung hinter dem (i); Ersparnis am Telefon ohne Balkenspalte
- Energieeffizienz des Hauses: kurze Begriffe, Energieklasse als eigene Zeile; am Telefon jeder Begriff in einer Zeile
- Status: Karte „Netz“ statt „Netz (Bezug/Einspeisung)“
- Verlauf im Habitron-Aussehen: Zeitraum als Umschalter, freie Spanne in einer Zeile, Diagramme ohne Kasten in voller Kartenbreite (Scrollen nur am Telefon), Ladevorgänge als Tabelle; Erklärungen hinter dem (i)
- Knöpfe und Eingabefelder wie in den anderen Habitron-Apps: Knöpfe hell warmgrau, Hauptknopf dunkel, ohne Rot; ein Knopf neben einem Feld ist so hoch wie das Feld
- Dialog mit ungespeicherten Änderungen: Abbrechen, Esc oder ein Klick daneben fragen erst „Änderungen verwerfen?“ – „Zurück“ behält sie
- Tabellenköpfe dunkel mit weißer Schrift, wie in den anderen Habitron-Apps, auch in der Dokumentation
- Blättern am Seitenende wie in den anderen Habitron-Apps, jetzt auch mit Pfeil hoch/runter
- Hilfe gleitet von rechts herein und wieder hinaus
- Speichern nur nach einer Änderung: Regeln, Lizenz, Aktion und die Auswahl-Dialoge; ungespeicherte Regeln fragen beim Seitenwechsel nach
- Einrichtung im Habitron-Aussehen: jedes Gerät, Fahrzeug und jeder Raum als aufklappbare Unterkarte mit „Entfernen“ am Ende, Anzahl je Gattung; Entitäten mit Namen, ✎ und × in einer Spalte; Listen mit „+ Eintrag“ darunter
- Analysen im Habitron-Aussehen: aufklappbare Karten, Zeitraum als Umschalter, Tabellen und Kennwerte wie im Smart Configurator; Einleitungen knapp
- Status: Kennwerte als Name · Wert mit (i) (Wirkungsgrad, Kapazität, Zustand, Prognose); Kartenkopf ohne doppelte Gattung, veraltete Werte auch an der geschlossenen Karte
- Status: „Jetzt“ und Tageswerte der PV-Prognose zeigen gemessen zuerst und sagen, dass sie für alle Anlagen gelten
- Heute: Energiefluss klappt mit einem Pfeil auf statt „+“; Plan nennt „Ziel“ und „Steuerung“, die Erklärung steht hinter dem (i)
- Status im Habitron-Aussehen: aufklappbare Karten, Messwerte als Tabelle (Name, Kennung, Takt · Wert), Werte brechen am Telefon nicht mehr um
- Temperaturabsenkung: jeder Raum zeigt seine Werte als Felder mit Namen darüber (Komfort, Eco, Komfort ab, Vorausschauend, Eigener Plan, Speichern) statt in einer umbrechenden Zeile; „wie Wohnung“ nennt den Wert der Wohnung
- Sicherheit: Seite und Einstellungen antworten nur noch über die Home-Assistant-Oberfläche – eine andere App im internen Netz konnte über SEA Akku, Wallbox, Heizung und Home-Assistant-Dienste steuern; die Schnittstelle der Habitron-Integration bleibt mit ihrem Schlüssel erreichbar
- Sicherheit: der Schlüssel der Habitron-Schnittstelle liegt im privaten App-Ordner statt in der Samba-Freigabe – ein vorhandener wird übernommen, die Integration bleibt verbunden
- Eigene Regeln: eine Regel falscher Form (Aktion ohne Entitäts-Kennung, zu tief verschachtelt, zu groß) wird nicht gespeichert
- Auto mit Ladegrenze als Steuerung: die Grenze bleibt die des Autos – SEA schaltet nur zwischen ihr und dem kleinsten Wert und stellt sie beim Abstecken wieder her (SEA schrieb seinen Höchst-Ladestand hinein, abgesteckt blieb z. B. 30 % stehen)
- Vorgaben und Sofort laden: ein Ziel über der Ladegrenze im Auto fragt nach – Grenze bis zum Erreichen anheben (dann zurück) oder Grenze behalten
- Aktionen: der Test wartet auf die Rückmeldung und meldet „angekommen“ oder „nicht bestätigt“ (er zeigte sofort den alten Stand, z. B. 90 nach dem Senden von 80)
- Aktionen: das Ziel eines Dienstes wird über das Auswahlfenster gewählt – nur Entitäten, die der Dienst annimmt
- Aktionen: Speichern lässt den Editor offen – darunter erscheint „Testen“, der Knopf heißt „Schließen“, bis wieder etwas geändert ist
- Aktionen: die Entität der Rückmeldung wird über das Auswahlfenster gewählt (nur Entitäten, das Gerät der Aktion oben) statt als Kennung eingetippt
- Aktionen: die Suche im Reiter „Aktionen“ des Auswahlfensters findet auch die Home-Assistant-Dienste – ein Tipp legt die Aktion an (sie suchte nur unter schon angelegten Aktionen, die Liste war sofort leer); der Knopf „+ Neue Aktion“ entfällt
- Auswahl der Ladegrenze: die Ziel-Ladestand-Entität eines Autos steht oben, auch als Konfigurations-Entität mit englischem Namen (Mercedes „Target state of charge“ stand ohne Suche nicht in der Liste)
- Aktionen: die Dienst-Suche findet auch über den Namen der Integration (z. B. „mercedes“) und die Felder des Dienstes
- Aktionen: angelegt, bearbeitet und gewählt im Auswahlfenster über den Umschalter „Entitäten / Aktionen“ statt in einer eigenen Karte der Einrichtung
- Aktionen: der Dienst wird über eine eigene Suchliste gewählt (Wörter aus Name, Kennung oder Beschreibung) – die Vorschlagsliste des Browsers erschien im Home-Assistant-Panel nicht
- Aktionen: wo ein Gerät keine Entität zum Schalten oder Setzen hat, sondern nur einen Home-Assistant-Dienst (z. B. die Ladegrenze eines Mercedes), wird eine Aktion angelegt und wie eine Entität gewählt – das Formular kommt aus der Beschreibung des Dienstes in Home Assistant; ein Auto mit Mindest-Ladestand, das SEA nicht steuern kann, meldet das jetzt
- Heizkreis-Führung: zurück aus dem Urlaub gilt wieder die Heizkurve von vor dem Urlaub – die während des Urlaubs gelernte Absenkung verfällt (die Fußbodenheizung kam mit −2,5 K zurück)
- Vorheizen: ohne Raummodell und ohne gelernte Rate heißt der Vorheizbeginn „nach Standardwert (noch nichts gelernt)“ statt „nach gelernter Aufheizrate“
- Wärme- und Wasserzähler: ein neu eingetragener Zähler übernimmt seinen Verlauf aus der Home-Assistant-Statistik – Kennlinie und Auswertungen rechnen sofort damit statt erst nach Tagen
- Ersparnis: alle Vergleiche rechnen mit derselben Last ohne SEAs Verschiebungen – verschobene Geräte und Wärme stehen bei SEA statt bei „Eigenverbrauch“, „Speicher“ ist nicht mehr zu klein, ohne Akku zeigt die Steuerung ihren Nutzen statt 0 €; gespeicherte Tageswerte werden neu berechnet
- PV-Prognose im Tagesverlauf: der Abgleich der letzten halben Stunde vergleicht mit der Prognose zur jeweiligen Minute statt mit dem Stundenmittel (korrigierte bei steigender oder fallender Sonne auch eine richtige Prognose um bis zu 50 %)
- Tagesplan: Geräte-Läufe zählen beim Ziel „Kosten“ die aufgegebene Einspeisung mit – eine günstige Netzstunde schlägt das Sonnenfenster, wenn sie billiger ist als die Vergütung
- Restwert der Akku-Ladung mit dem gemessenen Wirkungsgrad statt fest 94 %
- Investition: jede geöffnete Seite bekommt das Ergebnis ihres Zeitraums (eine zweite Seite ließ die erste endlos weiterrechnen)
- Batterie-Unterstützung: eine Wallbox oder Last geht aus, sobald PV und Akku sie nicht mehr tragen (lief bisher bis zur Untergrenze aus dem Netz weiter); sie startet nicht mehr unter der Notstrom-Reserve
- Entladen nach Preis oder Plan: bei PV-Überschuss lädt der Akku wie gewohnt statt einzuspeisen; ein eingefrorener Netzzähler lässt die Entladung nicht mehr hochlaufen
- Ladevorgänge: ein kurzer Aussetzer der Kabel-Entität beendet den Ladevorgang nicht mehr („Laden beenden“ bleibt); ein Gast bleibt Gast; „voll“ erst nach 10 min ohne Bezug seit dem Einschalten und nie ohne Messwert; an einer Wallbox ohne verknüpftes Auto gelten ihre eigenen Einstellungen
- Auto mit Ladegrenze als Schalter: ein angehobener Höchst-Ladestand wird ins Auto geschrieben, auch während es lädt
- Entitäten, die Home Assistant entfernt oder umbenennt, liest SEA nicht mehr mit ihrem letzten Wert weiter: sie fehlen sofort (Hinweis „Entitäten fehlen“), ein Wärmezähler hat dann Lücken statt 0 kWh (16.–21.11. zeichnete ein umbenannter Zähler tagelang denselben Wert auf)
- Energiekennlinie: ein stehender Wärmezähler ohne Nachholsprung ist eine Pause, auch über Tage (seit beta.116 fehlten echte Pausen der zweiten Wärmepumpe, „zu wenige Heiztage“); die Auswertung wird nach dem Update neu berechnet, ältere Ersatz-Kennlinien nicht mehr genutzt
- Heizkreis-Führung: kommt ein Raum zu kurz, während die gelernte Absenkung beim Vorheizen ruht, zählt das für die Heizkurven-Empfehlung, und der Grund nennt den Raum
- Heizkreis-Führung: heizt ein Raum des Kreises vor (z. B. Rückkehr aus dem Urlaub), ruht die gelernte Kurvenabsenkung – der Kreis geht auf deine Kurve +1 K statt darunter zu bleiben
- Temperaturabsenkung: ein von Hand am Thermostat gestellter Wert wird die Komforttemperatur des Raums, auch der beim ersten Übernehmen vorgefundene (SEA schrieb 21 °C über eingestellte 22–22,8 °C); nicht bei Abwesenheit, Urlaub, Wochenplan oder einem Wert bis zur Eco-Temperatur
- Analysen, Akku- und Gerätesteuerung: das ⓘ zeigt Kosten ohne SEA-Steuerung, Ist-Kosten und Ersparnis, aufgeteilt in Geräte im Überschuss, Wärme im Überschuss und Reaktions- und Update-Zeiten (bei schwankendem Preis: Akku nach Preis); gespeicherte Tageswerte werden dafür neu berechnet
- Energiekennlinie: steht ein Wärmezähler tagelang still, gelten diese Tage als Lücke statt als 0 kWh (17.–21.11. drückten die Kennlinie nach unten); eine mit solchen Tagen gelernte Kennlinie wird nicht weiter als Ersatz genutzt
- Analysen, Ersparnis: ⓘ-Texte knapper; Wärmemanagement sagt, dass angepasste Heizkurven nicht enthalten sind; Wärmemanagement steht unter Akku- und Gerätesteuerung
- Analysen: ein abgeschlossener Zeitraum (z. B. ein voriger Monat) wird 6 Stunden lang nicht neu berechnet, solange keine Einstellung gespeichert wird (bisher 10 Minuten)
- Analysen: Karte heißt „Ersparnis“, Summe „Gesamtersparnis“, Heizungsabsenkung „Wärmemanagement“; Balken stehen in jedem Zeitraum an derselben Stelle (auf dem Handy schob ein Hinweis wie „keine Außentemperatur“ sie in die Beschriftung); Trennlinie über der Summe durchgehend; „berechne …“ steht links unter den Knöpfen
- Ziel & Kontrolle: der Einstellungsvergleich prüft auch eine niedrigere Überschuss-Schwelle der Wärmepumpen-Anhebung (aus der gemessenen Leistung der letzten 30 Tage) und zeigt neben Vorschlägen zu Heizstab/Anhebung, was die letzten 30 Tage aufgezeichnet haben
- Analysen: Heizstab-Wärme wird mit dem COP der Wärmepumpe zum jeweiligen Zeitpunkt bewertet (ab jetzt mit aufgezeichnet; ältere Zeiten mit dem eingestellten Wert statt dem heutigen Sensorwert)
- Analysen: Karte „Woher die Ersparnis kommt“ statt „Vergleich mit anderen Betriebsarten“ – Ersparnis gegenüber einem Haus ohne PV, aufgeteilt in PV-Anlage (Einspeisevergütung, Eigenverbrauch), Speicher und SEA (Heizungsabsenkung, Akku- und Gerätesteuerung), als Balken; die Vergleichskosten im ⓘ
- Analysen: gespeicherte Tageswerte werden neu berechnet – die Heizungsabsenkung der Tage bis 19.11. stand noch mit der alten, rund dreimal zu kleinen Schätzung drin
- Heizkreis-Führung ausgeschaltet: auch keine Heizkurven-Hinweise mehr
- Heizkurve anheben wird nur noch empfohlen, wenn Räume nicht aufs Soll kamen oder die Ventile fast offen stehen und es kälter wird; nächster Schritt frühestens nach 3 Tagen
- Heizkurven-Hinweise: Knopf „Ignorieren“ (wie ×) – kommt erst wieder, wenn es dringender wird oder die Lage vorbei ist
- Heizkreis-Führung: bei „Automatisch“ übernimmt SEA die Heizkurven-Empfehlung selbst (Kreise auf „folgt den Räumen“/„vorausschauend führen“, nach 2 Stunden, meldet es im Verlauf); bei „Manuell“ Hinweis ohne Knopf
- Verlauf: Messwerte erscheinen sofort, die Prognose wird ergänzt, sobald sie berechnet ist (wartete bis zu 15 s)
- Große Abfragen (Verbrauchsprognose, Ersparnis, Tarifvergleich, Batterie-Messungen) lesen neben laufenden Rechnungen in Blöcken statt Zeile für Zeile – 28 Tage Verlauf in rund 1 s statt bis zu 30 s
- Status liest die Batterie-Gesundheit nicht mehr bei jedem Aufruf aus 60 Tagen Verlauf – Messung von Start und Nacht
- Status und Aufzeichnung warten nicht mehr bis zu einer Minute, während SEA im Hintergrund rechnet (z. B. Einstellungsvergleich nach dem Öffnen der App): die Datenbank kam neben der Rechnung kaum zum Zug
- Heizkreis-Führung: ohne lesbaren Sollwert keine Empfehlung mehr (sie beruhte auf einem alten Wert)
- Hinweis „Entitäten fehlen in Home Assistant“: nennt eingerichtete Entitäten, die HA nicht mehr kennt (umbenannt oder entfernt)
- Heizkurven-Empfehlung: ein Raumsoll, das von Hand am Gerät geändert wurde, zählt wie eine übernommene Empfehlung – die Empfehlung verschwindet
- Heizkurven-Empfehlung schlägt zuerst nur einen kleinen Schritt vor: Raumsoll des Heizkreises ±0,5 K, Steilheit eine Stufe
- Verschattungs- und Himmelskarte sind nach einem Neustart sofort da (gespeichert statt jedes Mal neu gelernt)
- Status: Karten klappbar wie in der Einrichtung (Zustand bleibt gespeichert); Unterkarten wie „Details zur PV-Prognose“ einheitlich
- Status und alle Seiten wieder flüssig: die PV-Prognose wurde je Prognosepunkt komplett neu eingelesen – der Server stand dadurch alle 15 s rund 4 s still
- Protokoll: langsame Schritte von Aufzeichnung, HA-Werten und PV-Abweichung werden mit Namen gemeldet; „SEA-Rechenzeit“ zählt ab Beginn der Blockade
- Heizkreis-Führung: je Heizkreis die Temperaturen jetzt (Vorlauf, gemessen oder laut Kurve, und außen)
- Home Assistant: neue Werte Strom-Ampel (grün/gelb/rot: jetzt einschalten?) und nächstes PV-Fenster (Beginn und Ende)
- Überschuss-Liste: unter jedem schaltbaren Gerät steht, was gerade gilt und wann SEA es ein- und ausschaltet
- Umzug alter Daten: eine fehlgeschlagene Datei wird beim nächsten Start kopiert, auch wenn SEA inzwischen eine eigene geschrieben hat (diese wird beiseitegelegt)
- Wiederherstellung aus einer Sicherung führt deren einmalige Befehle (Steckdose, Führung) nicht erneut aus
- Heizungs-Ersparnis: Heizkreis zählt nur als abgesenkt, wenn die Führung wirklich tiefer schreibt (Mindest-Vorlauf kann sie auf 0 halten)
- Open-Meteo-Umlegung: bricht an einer Statistik-Stunde nicht mehr halb ab (sonst doppelt verschoben) und verschiebt auch eingefrorene Vergleichsquellen
- Gesteuerte Batterie-Bank ohne Ladestand-Sensor: Plan-Ladestand unbekannt statt die andere Bank über die Gesamtkapazität
- Unbekannter Stecker-Zustand: das Auto behält sein günstiges Ladefenster im Plan
- Wallbox-Rückgabe überschreibt nach einem Neustart keinen Wert einer Regel
- Wallbox mit Batterie-Unterstützung wird in „Manuell“/PV aus ebenfalls auf Maximum zurückgegeben – die Hausdeckung allein hielt sie aus
- Umbenanntes Auto erscheint sofort mit neuem Namen in der Auswahl „Unbekanntes Auto gilt als“ der Wallbox
- Ladevorgänge: Hinweis „nicht mehr gespeichert“ nur für die Wallbox, die wirklich ältere Ladevorgänge verloren hat, mit ihrem Namen
- Einspeise-Zeile: „(Durchschnitt)“ nur, wenn Stunden wirklich anders bezahlt wurden – nicht mehr durch Rundung bei kleiner Einspeisung
- Übernahme aus dem HA-Energie-Dashboard zählt ab ihrem Start als Speichern: ein währenddessen gespeicherter Wert wird nicht überzeichnet
- Ein mit Enter gespeichertes Feld zeigt nach dem Neuzeichnen den vom Server gespeicherten Wert, nicht den getippten
- Räume nach Wohnung gruppiert: Heizkurven-Hinweis, Unterversorgungs-Grund und „Aktuell“ nennen bei mehreren Wohnungen erst die Wohnung, dann ihre Räume
- **Heizungsersparnis zählt einen Kreis, der seinen Räumen folgt** — senkte die Heizkreis-Führung ihn bei Abwesenheit ab, fehlten seine ungesteuerten Räume in der Ersparnis.
- **Einrichtung: Import aus dem Energie-Dashboard auch während des Ladens** — ein Klick vor dem Aufbau der Seite meldete einen Fehler, und die nächste Änderung löschte die übernommene Anlage.
- **Ladevorgänge im Verlauf vollständig für den Zeitraum** — die Liste holt den gewählten Zeitraum vom Server und sagt, ab wann ältere Ladevorgänge nicht mehr gespeichert sind.
- **Analysen „Einspeisung (Ist)“ geht auf** — sind Negativstunden unbezahlt oder kosten, zeigt die Zeile die mittlere Vergütung statt des eingestellten Satzes.
- **Tarifvergleich zählt Tage über die Zeitumstellung richtig; Tagesdeckel eines Wärmespeichers nach lokalem Tag** — die Sommerzeit-Woche hatte 6 Tage, der Tagesdeckel wechselte um Mitternacht UTC.
- **Backup-Import und Laden prüfen Zahlen-Grenzen** — ein bearbeitetes Backup behielt z. B. 150 % Notstrom-Reserve oder negative Deckel; ein unlesbarer Wert nimmt den Standard.
- **Geordneter Stopp ohne Traceback** — jeder Stopp und jedes Update endete mit einem Fehler im Log und Exit-Code 1.
- **Alt-Daten nach einem Kopierfehler wirklich erneut übernommen** — die schon kopierte Datenbank setzte die Fertig-Marke, die Anlage blieb in /data.
- **Einmal-Befehle nicht im Backup** — Steckdose schalten und Heizkreis-Führung verschieben liefen beim Wiederherstellen eines Backups erneut.
- **Hausdeckung nur über eine Batterie mit „deckt Netzbezug“** — stand die deckende Bank auf Automatik, deckte eine andere Bank das Haus gegen ihre Einstellung.
- **Fahrzeug-Karte zeichnet nach ×, „Fähigkeit“ und „Verknüpfter Lader“ neu** — die V2H-Felder erschienen nicht, eine entfernte Entität blieb sichtbar.
- **Vorgaben → Strategien: Eingabe im nächsten Feld bleibt beim Speichern** — das Neuzeichnen nach dem Speichern nahm Fokus und getippten Wert weg.
- **Gestufter Heizstab: Tagesenergie nach vergangener Zeit** — Ausblick und Analysen zählten nur 1/18 seiner Energie und zwangen alle Stufen ans Netz.
- **Kurzer Aussetzer des Steckers beendet kein Pflicht- oder Netzladen** — nur ein ausdrückliches „abgesteckt“ schaltet die Wallbox ab, ein „nicht verfügbar“ hält den letzten Stand.
- **„Werte an HA“ aus nimmt die SEA-Entitäten zurück** — sie blieben bis zum HA-Neustart auf ihrem letzten Wert, „günstig“ konnte dauerhaft an stehen.
- **Mehrere Batterien: eine unlesbare Bank macht den Gesamt-Ladestand unbekannt** — vorher galt der Ladestand der anderen Bank allein und verfälschte Plan, Ersparnis und Tarifvergleich.
- **Urlaub: Fußbodenheizung kommt rechtzeitig hoch, auch neben Heizkörper-Räumen** — sie folgte den Thermostat-Räumen und war erst ~1 h vor der Rückkehr oben statt 8 h; die Lastprognose rechnet ebenso.
- **Mieter mit Personen nur an den Räumen zählen fürs ganze Haus** — meldete ihr Tracker „unbekannt“, galt das Haus als weg und ein Heizkreis ohne Räume wurde abgesenkt.
- **Ausblick zeigt einen laufenden Waschgang** — ein an der Maschine gestarteter oder übergebener Lauf fehlte in Geräte-Spur, Netzbezug und Kosten der nächsten Stunden.
- **Ausblick kennt ein Auto mit Tracker** — ein einzelnes Auto mit Anwesenheits-Entität oder eigenem Kabel-Sensor galt in der Simulation als „kein Auto“ und lud sofort aus dem Netz.
- **Open-Meteo über die Energie-Seite auf der richtigen Stunde** — die Prognose lag eine Stunde zu früh; gespeicherte Stunden werden einmal verschoben, auch in Zeitzonen mit halber Stunde Versatz richtig.
- **Wallbox wie ohne SEA, wenn SEA sie nicht mehr steuert** — bei „Manuell“, PV-Überschuss aus und „SEA steuert das Laden nicht“ geht sie einmal auf Maximum bzw. wieder an; vorher blieb sie auf 0 A oder aus.
- **Negativer Börsenpreis: Einspeise-Deckel 0 W wirkt** — die Batterie lädt und die PV wird abgeregelt; vorher lief die Einspeisung ungebremst weiter.
- **Geräte-Einstellungen und Regeln sehen Änderungen sofort** — „Auto angesteckt“, „Stopp bei“, „Wechselrichter regelt selbst“, Start-Erkennung, Stufen, SG-Ready und die Entitäten der Regeln blieben auf dem Wert vom letzten Verbinden mit HA.
- **Warmwasser bleibt für Mieter ohne eingetragene Personen oben** — eine Wohnung, für die niemand eingetragen ist, gilt als bewohnt; das Warmwasser des Hauses wird nicht mehr abgesenkt, nur weil die Eigentümer weg sind.
- **Simulation schaltet ab, was SEA eingeschaltet hat** — Ausblick, Einstellungsvergleich und Investitionsprüfung rechnen ein von SEA gestartetes Gerät nicht mehr endlos durch.
- **Heizkreis-Führung senkt Mieterräume nicht mit ab** — ein Raum ohne Thermostat folgt seiner eigenen Wohnung; gehört er zu einer Wohnung ohne gesteuerte Räume, bleibt der Kreis oben.
- **Investitionsprüfung rechnet angebrochene Tage anteilig hoch** — ein kurzer erster Tag drückte den Jahreswert nicht mehr.
- **Ladevorgang kostet, was er beim Laden kostete** — Preis nach Ladeleistung gewichtet, nicht über die ganze Steckzeit gemittelt.
- **„von SEA in den Überschuss gelegt“ für Woche und Monat** — nicht nur der Wert von heute; die Tageswerte werden dafür einmal neu gerechnet.
- **Einstellungsvergleich und Investitionsprüfung unabhängig von der Uhrzeit** — vergangene Tage starten nicht mehr mit der Speichertemperatur von jetzt.
- **Analysen hängen nicht von der Uhrzeit der Rechnung ab** — eine Zeile ohne aufgezeichneten Preis nimmt beim dynamischen Tarif den Börsenpreis von damals, nicht den Preis von jetzt.
- **Einrichtung verliert keine Änderung beim Laden** — eine Eingabe während des Ladens blieb erhalten.
- **Verlauf vergangener Tage zeigt Geräte scharf** — Kurven nicht mehr verschmiert, Legenden mit dem Wert am Fensterende.
- **Befehlspuffer begrenzt** — ohne Datenbank wuchs er bis zum Neustart.
- **Verbindungsabbruch zu HA sofort erkannt** — auch während des Verbindungsaufbaus; keine eingefrorenen Werte mehr im Verlauf.
- **„Kosten heute“ in HA springt um Mitternacht** — nicht erst bis zu 15 min später.
- **Unendlich/NaN in Einstellungen oder Backup nimmt den Standardwert** — ein Backup mit „inf“ ließ SEA nicht mehr starten.
- **Alte Daten aus /data kommen nicht mehr zurück** — die Übernahme läuft einmal, nicht bei jedem Start.
- **Gelernte Abfahrt ohne Phantom-Fahrten** — ein stummer Auto-Tracker zählt nicht mehr als Abfahrt.
- **Zwei Autos an einer Wallbox: Ausblick rechnet mit dem angesteckten** — nicht mit dem ersten der Liste.
- **Ausblick ohne erfundene Preise** — hinter dem Ende der Day-Ahead-Preise ist der Preis unbekannt, Tarif-Verbraucher laufen dort nicht mehr „günstig“.
- **Raum mit eigenem Wochenplan bekommt seinen Planwert zurück** — auch bei „Manuell“ oder ausgeschalteter Absenkung, nicht den Komfortwert.
- **Warmwasser nach Hausurlaub rechtzeitig warm** — es kommt drei Stunden vor der ersten Rückkehr hoch, nicht erst, wenn jemand zu Hause ist.
- **Offene Vorgaben-Seite holt nichts zurück** — ein vorzeitig beendeter Urlaub und eine in HA ausgeschaltete Absenkung bleiben so.
- **Warmwasser folgt nur der Abwesenheit des ganzen Hauses** — auch mit einem Raum am Warmwasser-Kreis senkte eine einzelne Wohnung es ab.
- **Wallbox ohne Dauerschreiben auch bei fehlendem Messwert** — nicht mehr alle 10 s „0 A“.
- **PV-Begrenzer öffnet über dem Netzlade-Ziel** — ein Akku darüber galt als voll, die Sonne wurde abgeregelt.
- **„Sofort laden“ übersteht einen Cloud-Aussetzer** — nur ein ausdrückliches „abgesteckt“ beendet es.
- **Gast und unbekanntes Auto laden nie aus der Hausbatterie** — auch nicht an einer Wallbox mit Batterie-Unterstützung; ohne Erlaubnis lädt der Gast nach seiner Regel.
- **Heizstab „Sonnenstrom und günstige Stunden“ geht mit PV-Überschuss aus** — er heizte bei aktiver Tarif-Verschiebung aus dem Netz weiter.
- **Lizenz-Rückgabe: Wallbox mit vollem Ladestrom** — sie blieb auf 0 A stehen und lud ohne SEA nicht mehr.
- **SG-Ready-Relais und Heizstab-Stufen wählbar** — die Auswahl unter Einrichtung blieb leer.
- **Wallbox mit Batterie-Unterstützung lädt aus Überschuss** — auch mit Mindest-Ladestand und Abfahrtszeit vor dem spätesten Start und ohne steuerbare Batterie.
- **Auto-Befehl nach Cloud-Fehler wiederholt** — ein nicht angekommenes „aus“ ließ das Auto weiterladen.
- **„Manuell“ und PV-Regelung aus: eingeschaltete Relais gehen aus** — ein von SEA gestarteter Heizstab heizte aus dem Netz weiter.
- **Lizenz-Rückgabe nach Neustart vollständig** — auch Sollwerte, die „unbekannt“ zeigen, gehen auf 0.
- **Wallbox-Ladestrom ohne Dauerschreiben** — nur bei Änderung und als Lebenszeichen statt alle 10 s.
- **§14a: Netzladung einer anderen Batterie drückt das gedimmte Gerät nicht mehr** unter seine Mindestleistung.
- **Warmwasser im Urlaub senkt ab** — auch ohne eigene Absenktiefe am Warmwasser.
- **Zirkulationspumpe kommt wieder** — nach Neustart, geändertem oder geleertem Schalter schaltet SEA ein, was es ausgeschaltet hatte.
- **Wochen- und Monatsrückblick kommt an** — er blieb aus, wenn alle Tage schon festgeschrieben waren.
- **Kein Datenverlust nach Ladefehler** — Heizung, Fahrzeuge, Absenkung und Tarif speichern nicht, solange sie nicht geladen sind; eine geleerte Preis-Entität kommt nicht aus dem Energie-Dashboard zurück.
- **Geleerte Gerätewerte nehmen ihren Standard** — ein geleertes Netzlade-Ziel stoppte jedes Netzladen.
- **Planung rechnet Stunden ohne Preis nicht mehr gratis**; gelernte Abfahrt und Zapfzeiten stimmen am Tag der Zeitumstellung.
- **Ausblick mit dem Sollwert jedes Heizkreises und dem Stand der PV-Begrenzung**; Tagessimulationen hängen nicht mehr an unrechenbaren Tagen und starten ohne die Speichertemperatur von heute.
- **HA-Werte stimmen** — „nächstes günstiges Fenster“ mit Preis-Entität je Stunde, „Hinweise“ zählt nur offene.
- **Schattenkarte füllt neue Dachflächen aus der HA-Statistik**; Warmwasser-Monat ohne Daten eines Zählers bleibt offen; Kennlinie mit negativer Fremdwärme richtig gezeichnet, monatlich gemessene zählt Heizmonate.
- **Backup-Import bleibt** — eine Wiederherstellung am selben Tag nimmt den eingespielten Stand.
- **Strategie-Anzeige stimmt** — „Wirkt“ auch bei Netzanschluss-Grenzen, getrennt für Batterie-Deckung und Bezugs-Deckel; der Bezugs-Deckel bleibt an, solange die §14a-Dimmung eingerichtet ist; dynamischer Tarif auch mit Batterie allein verfügbar; Akku-Ladung nach Preis zählt zum Tarif, Batterie-Unterstützung zum PV-Überschuss, Bezugs-Deckel wirkt auch nur mit schaltbaren Verbrauchern.
- **Einstellungen robuster** — ein geleertes Feld nimmt wieder seinen Standardwert (auch Tarifpreise statt 0 ct), Schreibintervall mindestens 2 s, Komma als Dezimaltrennzeichen, Frostschutz 0–15 °C, kaputte Anfragen ändern nichts mehr.
- **SEA-Werte in Home Assistant** — PV-Prognose, Strompreis, günstiges Fenster, Akku-Plan, Kosten und Einsparung heute, Hinweise, negativer Preis, §14a; die Habitron-Integration findet SEA selbst und zeigt es als eigenes Gerät, sonst als `sensor.sea_…`; dazu Tarif und je Strategie ihr Zustand (Aus, Voraussetzung fehlt, Bereit, Wirkt) für Automationen; Strategien und Regelung aus HA schaltbar.
- **Gewohnheiten je Wochentag** — ohne eigene Frist plant SEA mit der gelernten Abfahrt und dem Tagesverbrauch des Autos; die Zirkulation kann SEA nach den gelernten Zapfzeiten schalten.
- **Heizungsersparnis ohne Lücke** — fehlt in einem milden Monat die Kennlinie, rechnet SEA mit der zuletzt gültigen weiter; Tage ohne Ersparnis werden nachgerechnet.
- **Heizkurven-Hinweis nennt die Räume** — welche Räume an wie vielen Tagen nicht auf ihr Soll kamen.
- **Schattenkarte vergisst nicht mehr** — jedes Feld behält seine letzten 5 klaren Tage, bis neue sie ablösen; einmal auch aus älteren Stunden der HA-Statistik gefüllt.
- **Kennlinie: Grund statt „weitere abwarten“** — steigt die Wärme nicht mit der Kälte, sagt SEA das.
- **Interne Begriffe vereindeutigt** — keine sichtbare Änderung; Einstellungen, Datenbank und gespeicherte Pläne werden beim Update übernommen, der Tagescache wird einmal neu gerechnet.
- **Hinweise nur mit Wirkung** — keine Umstellung und kein Vorschlag, der erst morgen wirken würde.
- **Rückblick** — wöchentlich und monatlich als HA-Benachrichtigung und aufs Handy.
- **Restlaufzeit der Haushaltsgeräte** — mit der vom Gerät gemeldeten Restlaufzeit plant SEA das gewählte Programm.
- **Negativer Börsenpreis** — Einstellung an der PV („wird vergütet / nicht vergütet / kostet“): bei negativem Preis keine Einspeisung, Akku und Verbraucher nehmen den Strom, Rest wird abgeregelt; der Plan reserviert vorher Kapazität.
- **§14a-Dimmung** — Dimm-Signal am Netz und „§14a-Gerät“ je Gerät: SEA hält den Netzbezug der Geräte unter der Grenze, Akku und PV decken den Rest; eine laufende Dimmung plant SEA zwei Stunden weiter ein und protokolliert jede Dimmung (3 Jahre).
- **Analysen und Ausblick mit negativen Preisen** — Einspeisung in diesen Stunden zählt nach der Einstellung an der PV (0 € oder Börsenpreis).
- **Start ruhiger** — große Hintergrund-Rechnungen laufen nacheinander und erst 30 s nach dem Start; das Protokoll nennt bei Blockaden und langsamen Abfragen, was nebenher rechnete.
- **Status nach dem Start schneller** — der Ausblick holt die Speicherschätzung nicht mehr bei jedem Lauf neu aus Home Assistant; die nächtliche Tagessimulation liest nur die fehlenden Tage; die PV-Karten lernen nur neu, wenn neue Stunden da sind, und merken sich Sonnenstand und Klarhimmel jeder Stunde (Lernrunde knapp dreimal so schnell); der dynamische Tarif in der Simulation rechnet nicht mehr quadratisch.
- **Überwachung** — jede Blockade des Servers wird mit SEA-Rechenzeit, Last und Speicher protokolliert.
- **Schattenkarte** — die Farben der Felder entsprechen den Stufen der Legende; ein Kreis auf der Linie „heute“ zeigt die Sonne jetzt; die Karte klappt nicht mehr von selbst zu.
- **Rechenfehler behoben** — Wärmeverlust des Speichers, Plan-Ladestand über dem Netzladeziel, zweite PV-Anlage in kW ×1000, Außentemperatur in °F, ein Tag zu viel im Investitionsbericht, Tage ohne Aufzeichnung, Heizungs-Ersparnis ohne Preis, Einsparung mit alten Tarifwerten.
- **Simulations-Cache kennt die Anlage** — nach einer Geräteänderung rechnet SEA die Tage neu; Tage ohne Rohdaten behalten ihren letzten Stand.
- **„Verpasste Einsparung“** zählt die gespeicherte Wärme; **Pufferladung** mit der Steilheit des Heizkreises; **PV-Korrektur** als Ganzes begrenzt.

- **Einrichtung lädt schneller** — die Seite fragt ihre fünf Teile gleichzeitig ab statt nacheinander.
- **SEA wurde nachts und alle 15 Minuten zäh** — der Restfehler der PV-Prognose rechnet 6-mal schneller; die nächtliche Neuberechnung der Tagessimulationen läuft in Häppchen mit Zeitgrenze und verliert bei einem Neustart nichts; die Tagesbilanz auf „Heute“ fragt nicht mehr jede Minute eine neue Rechnung an.
- **PV-Korrektur in zwei Teilen** — Dunst × Anlagengüte ÷ Normierung der Vorhersage × Schatten gilt ab dem ersten Tag, auch nach einem Wechsel des Wetterdienstes; nur der Restfehler des Dienstes wird aus dem Vergleich gelernt, der Faktor je Uhrzeit entfällt.
- **Schattenkarte bereinigt** — jede Stunde wird am Wert ihres Tages gemessen, Schmutz und Jahreszeit erscheinen nicht mehr als Schatten.
- **Feld „Energie“ heißt jetzt „Zähler“** (PV: „Ertragszähler“), mit Hinweis: nur Anzeige im Verlauf.
- **Zustand der Anlage** — Dunst, Anlagengüte und ihre Verluste durch Wärme, Wechselrichter, Schmutz und übrige (zusammen 100 %) in der Unterkarte „Details zur PV-Prognose“; ab 10 % Schmutz ein Hinweis mit kWh und € im Monat. Optional DC-Spannung und DC-Strom je Strang beim PV-Gerät.
- **Schattenkarte** — die Himmelskarte zeigt den Schatten allein: klare Stunden gegen die Dachflächen ohne Hindernis, Neigung und Ausrichtung aus den Einstellungen von Forecast.Solar (auch mit Flächen als Untereinträgen), Open-Meteo oder Solcast; Stunden vor dem Einbau des Helligkeitssensors zählen nach der PV allein.
- **Himmelskarte sofort** — die Vorgeschichte aus Home Assistant kommt von der geplanten Prognose, auch von Open-Meteo oder Solcast, nicht nur von Forecast.Solar.
- **Schattenkarte** — Gelb (volle Sonne) bis Braun (≤ 30 %), Weiß für ungelernte Felder, alle Felder der Sonnenbahn, Himmelsrichtungen NO bis NW.
- **Schattenkarte füllt sich schneller** — ein Feld gilt ab dem ersten klaren Tag, fast klare Stunden zählen hochgerechnet mit (Feld: 195 statt 140 von 206 Feldern, 5 % weniger Tagesabweichung).
- **Normierung mit 14 Tagen Rückblick** — eine graue Vorhersagewoche hebt die PV-Prognose nicht mehr an (Feld: 9 % weniger Tagesabweichung).
- **Hilfe mit Schattenkarte als Bild**; „NW“ am Kartenrand nicht mehr abgeschnitten.
- **Schattenkarte: leere Felder aus den Nachbarn** — ein ungelerntes Feld mit mindestens zwei Nachbarn bekommt deren Mittelwert, in Runden und bis an den Horizont (Feld: 2 % weniger Tagesabweichung).
- **Dachflächen mit ⓘ** — erklärt Neigung, Richtung und kWp.
- **Mehrere PV-Anlagen** — jede Anlage mit eigener Leistungsmessung zeigt ihre eigene Schattenkarte, Anlagengüte und Verluste; Dachflächen je Anlage eintragbar (z. B. Balkonanlage senkrecht am Geländer).
- **Zwei PV-Anlagen, nur eine mit DC-Sensoren** — kein Wechselrichterverlust mehr aus der DC-Leistung einer Anlage gegen die AC-Leistung beider; die Spannung zählt weiter für die Wärme.
- **Status-Zeilen auf dem Handy** — reicht die Breite nicht, steht der Wert unter der Beschriftung statt darüber.
- **PV-Prognosen sofort vergleichen** — aus der HA-Aufzeichnung ihrer Leistung jetzt; die Himmelskarte lernt nur aus der geplanten Prognose, neu beim Wechsel, und zeigt 100 % = unverschattet.
- **Status-Karten** — „Heizung – Räume“ nach Wohnungen gegliedert; die ⓘ stehen in einer eigenen Spalte am Zeilenende.
- **Mehrere PV-Prognosen vergleichen** — Solar-Prognosen der Energie-Seite und Open-Meteo/Solcast direkt über ihre Sensoren (Flächen einer Integration addiert) bewertet SEA jede für sich und plant nach 14 Tagen mit der, die klar besser trifft.
- **PV-Eichung im Winter** — die Korrektur nach Uhrzeit darf die Prognose bis auf 35 % senken (vorher 50 %); im Winter lag die Anlage darunter.
- **Auffälligkeiten der PV-Anlage** — in sonnigen Stunden (Helligkeitssensor) vergleicht SEA die Anlage mit sich selbst beim gleichen Sonnenstand und meldet Ausfall, neuen Schatten oder Reinigung mit Nachfrage; „Gereinigt“ hebt nur das Niveau; Helligkeitssensor samt Vorgeschichte aus Home Assistant; ohne ihn nur Ausfall-Erkennung.
- **Hilfetexte** — die ⓘ-Erklärungen, Statuszeilen und Hinweise sind kürzer und sachlicher; kein doppeltes ⓘ mehr.
- **PV-Karte unter Status** — eine Prognose (die geplante) neben der Messung für jetzt, heute und gestern, die Abweichung als kWh je Tag, Verschattung und Anlage mit kurzer Erklärung hinter ⓘ; der Netzlade-Abschlag erscheint nur, wo er wirkt.
- **Wetter und Prognosen** — PV-Prognose, Wetter und „Prognose eichen“ stehen unter Einrichtung in einer eigenen Karte statt unter „Allgemein“; Sonderfälle beim Lernen regelt SEA selbst.
- **PV-Korrektur im Lauf des Tages** — liefert die PV gerade weniger oder mehr als vorhergesagt, rechnen Plan und Ausblick den Rest des Tages entsprechend, nach vorn abklingend; die Status-Karte zeigt das Verhältnis.
- **Korrektur nach Sonnenstand** — SEA lernt Verschattung nach dem Ort der Sonne am Himmel aus bis zu 400 Tagen (auch rückwirkend aus der Statistik von Home Assistant) und wendet sie an; trifft sie schlechter als die Korrektur nach Uhrzeit, gilt diese; die PV-Karte zeigt die Himmelskarte.
- **Prognose gewechselt** — nach dem Wechsel der PV-Prognose oder der Wetter-Entität lernt die Korrektur neu, statt die Fehler der alten Quelle weiter anzuwenden.
- **Einrichtung** — die Hauptkarten heißen „Elektrizität“ (statt „Anlage“) und „Wärme“ (statt „Heizung“).
- **Wer lädt?** — „Heute“ zeigt je Wallbox, wer lädt, woran SEA es erkennt, die kWh und wie SEA steuert (mit „ändern“); der Verlauf listet die Ladevorgänge mit kWh und Kosten; zwei Wallboxen an einem Zähler teilen ihn.
- **Gast und Autos ohne Ladestand** — fester Eintrag „Gast“ unter Fahrzeuge und „Laden ohne Ladestand“ für Autos ohne Ladestand-Entität: nur Überschuss / sofort bis voll / bis zu einer Menge (mit Frist geplant), Hausbatterie für Gäste wählbar; SEA erkennt „voll“; ein Gast bekommt nie das Netzladen des eigenen Autos; ungesteuerte Ladungen gehen bis zu ihrem Ende in die Vorschau.
- **Ladevorgänge** — jede Wallbox kennt ihren Ladevorgang und wer lädt (eigenes Auto, vermutet oder Gast); „Sofort laden“/„Laden beenden“ enden mit dem Ladevorgang; abgeschlossene Ladevorgänge werden mit kWh gespeichert.
- **Heizungsersparnis mit Heizkreis-Absenkung** — die Schätzung zählt jetzt auch Stunden, in denen SEA den Heizkreis eines Raums absenkte (aufgezeichnet ab diesem Update).
- **Vergleich mit anderen Betriebsarten** — die geschätzte Heizungsabsenkung steckt jetzt in allen drei Vergleichen (ohne SEA keine Absenkung); SEAs Ersparnis wird in „Heizungsabsenkung“ und „Akku und Geräte“ aufgeteilt; neue Namen „PV mit Volleinspeisung“, „PV ohne Speicher“, „PV und Speicher ohne SEA“.
- **Steuerung am Auto** — eine Wallbox ohne eigene Steuerung lädt über den Lade-Schalter oder die Ladegrenze des Autos (z. B. 30–100 %), nur wenn das Auto an dieser Wallbox bestätigt ist, höchstens alle 15 min, Freigabe beim Abstecken.
- **Batterieplan an der Reserve** — ein geplanter Entlade-Schritt rechnete unter die Notstrom-Reserve, die folgenden Schritte mit zu leerem Akku.
- **Werte geprüft** — Notstrom-Reserve und Lade-Grenzen je Batterie höchstens 100 %, unbekannte Strategie- und Gerätenamen werden abgewiesen.
- **Preise in Kronen** — eine Preis-Entität in SEK/NOK/DKK pro kWh wird in Öre umgerechnet (sie galt 100-fach zu billig); Zeitstempel in Millisekunden werden erkannt.
- **Ansage zum Autoladen** — sagt „lädt voraussichtlich bis gegen …“ statt „ist fertig“ am Ende des ersten Ladeabschnitts.
- **„nicht vor“ allein** — die Meldung beim Übergeben sagt jetzt, dass „fertig bis“ fehlt, statt „keine Zeit gesetzt“.
- **Sauber beenden** — beim Stoppen wird die Datenbank geschlossen; die Historie wird schon nach dem Start bereinigt (vorher erst nach einem Tag Rechnerlaufzeit).
- **Bearbeitete Backups** — unsinnige Felder in einem von Hand bearbeiteten Backup bringen die Regelung nicht mehr zum Absturz.
- **Neueste Antwort gewinnt** — Preis-Verlauf, Anlagen-Einrichtung und Fahrzeuge zeigen nie eine überholte Antwort.
- **PV-Schwelle der Wallbox** — zählt nur noch Lasten mit niedrigerem Rang als frei; ein vorrangiger Heizstab ließ das Auto aus dem Netz starten.
- **Kurzer Planungshorizont** — ein Gerät mit Frist morgen wird nicht mehr nachts aus dem Netz gestartet, nur weil es nicht in den Horizont passt; eine selbst gestartete Maschine zählt in der ersten Stunde nicht mehr doppelt.
- **Analysen genauer** — „was SEA gespart hätte“ gleicht den Akkustand am Tagesende ab; die Vergleichsbatterie startet am ersten bekannten Ladestand (gespeicherte Tage werden neu gerechnet).
- **Tarifvergleich bevorzugt „dynamisch“ nicht mehr** — verschiebbare Geräte bekamen die Verschiebe-Gutschrift auch für den Strom, den ohnehin die Sonne lieferte; jetzt nur für den Anteil aus dem Netz (gespeicherte Tage werden neu gerechnet).
- **Tarifvergleich: Tage und eigener Tarif** — die Überschrift zeigte bei gespeicherten Tagen „(1 T.)“ für einen ganzen Monat, und in einem vergangenen Monat fehlte „mein Tarif · Ist“; jetzt stimmen Tageszahl und Markierung.
- **Simulierte Tage mit Aufzeichnungslücke** — war SEA einige Stunden offline, lief die Uhr der Tagessimulation danach um die Lücke nach (Preise, HT/NT-Fenster und Fristen zur falschen Zeit); jetzt hat jeder Schritt seine echte Zeit.
- **Investitionsrechner bei mehreren Batterien** — „Batterie +100 %“ rechnete bei zwei Batterien mit der doppelten Gesamtkapazität statt nur der vergrößerten Batterie; jetzt wie in der Live-Rechnung.
- **Heizkreis-Führung lernt nicht aus SEAs eigener Absenkung** — kühlte ein Raum ab, weil SEA den Kreis bei Abwesenheit absenkte, riet die Führung nach zwei Tagen „Heizkurve anheben“; solange SEA absenkt oder anhebt, wartet sie jetzt.
- **Heizkreis kommt vor der Urlaubsrückkehr hoch** — hatte eine Wohnung keinen von SEA gesteuerten Raum (z. B. Fußbodenheizung mit eigenem Raumregler), blieb ihr Heizkreis bis zur Rückkehrminute abgesenkt; jetzt endet die Absenkung 3 Stunden vorher, bei Fußboden- und Wandheizung 8 Stunden.
- **Urlaub vorbei, auch nach einem Neustart** — endete der Urlaub einer Wohnung ohne Personen (oder mit unbekannter Anwesenheit), während SEA neu startete, blieb der Raum dauerhaft auf der Urlaubstemperatur; jetzt bekommt er seine Komforttemperatur zurück.
- **Auto-Frist nach der Vorschau ist nicht verpasst** — lag die Frist des Autos hinter den nächsten 16 Stunden, warnte „Heute“ fälschlich „Auto erreicht nur …“ und „Automatisch“ passte stundenlang nichts an; solche Fristen beurteilt jetzt die Ladeplanung des Autos.
- **Plan folgt Strategie-Schaltern sofort** — wer eine Strategie, PV-Überschuss, den Tarif, Spitzenzeiten, den Börsen-Aufschlag oder die Temperaturabsenkung umschaltete, sah bis zu 15 Minuten den alten Plan; jetzt wird sofort neu geplant.
- **Start-Prüfung rechnet mit der laufenden Stunde** — ob die Sonne für einen Start reicht (Anhebung der Wärmepumpe, Geräte mit Mindestlaufzeit), wurde ohne die laufende Stunde und ungewichtet geschätzt; am Nachmittag blieb ein Start trotz Sonne gesperrt, kurze Fenster wurden gar nicht geprüft.
- **„Heute“ wieder ohne Meldungen vom Vortag** — „Waschmaschine: Durchlauf beendet“ von gestern Abend stand morgens wieder in den Hinweisen; jetzt nur noch Meldungen von heute.
- **Beschädigte Anlagen-Konfiguration wird wiederhergestellt** — war `energy_config.json` beim Start unlesbar, lief SEA still mit leerer Anlage; jetzt wird sie aus dem neuesten Backup geladen, die kaputte Datei beiseitegelegt und auf „Heute“ darauf hingewiesen.
- **Backup einspielen lässt die Lizenz in Ruhe** — ein Backup vom alten Gerät ersetzte den neuen Lizenzschlüssel und beendete die Probezeit; jetzt bleiben Schlüssel und Probezeit des Geräts, ein Schlüssel aus dem Backup kommt nur dazu, wenn keiner eingetragen ist.
- **Verbindung zu Home Assistant hängt nicht mehr** — startete HA genau beim Verbindungsaufbau neu, wartete SEA für immer, hielt sich für verbunden und zeichnete eingefrorene Werte auf; jetzt baut es die Verbindung neu auf.
- **Zwei Autos an einer Wallbox** — „Sofort laden“ wurde sofort wieder gelöscht, wenn das zuerst eingetragene Auto unterwegs war; jetzt zählt das Auto, das da ist.
- **Gespeicherte Tage folgen geänderten Einstellungen** — wer Vergütung, Tarif, Reserve oder Batterieleistung korrigiert, sieht die Tage, deren Rohdaten noch da sind, sofort mit den neuen Werten gerechnet; nachts werden sie neu gespeichert. Ältere Tage behalten ihren Wert.
- **„Sofort laden“ auch in „Manuell“** — die Knöpfe „Sofort laden“ und „Laden beenden“ meldeten in „Manuell“ (oder ohne PV-Überschuss) „ok“, aber nichts lud; jetzt wirken sie in jeder Stufe. Der Hilfetext zu „Manuell“ sagt richtig, dass die Absenkung bei Abwesenheit dort ruht.
- **Nur als App mit Lizenz** — außerhalb von Home Assistant als App (ohne Supervisor) startet SEA nicht mehr; vorher lief es dort ohne Lizenz.
- **Vergangene Tage ohne erfundenes Auto** — Analysen, Investitionsrechner und „was SEA gespart hätte“ simulierten jeden vergangenen Tag mit einem Auto bei 40 % an der Wallbox, das den Überschuss schluckte; vergangene Tage rechnen jetzt ohne Auto (die gespeicherten Tage werden neu gerechnet).
- **Hinweis ausblenden trifft nur diesen Hinweis** — ein × auf einer Plan-Warnung blendete 14 Tage lang alle Plan-Warnungen aus, „Kostet gerade Geld“ kam nach dem × sofort wieder; jetzt verschwindet genau der eine Hinweis und bleibt weg, auch wenn sich nur seine Zahlen ändern.
- **„Manuell“: Batterie deckt auch die teure Stunde** — mit „Entladen ab X ct“ ließ die Batterie in „Manuell“ (oder ohne PV-Überschuss bei Flattarif) das Haus in teuren Stunden aus dem Netz laufen; die Deckung läuft jetzt wie versprochen weiter.
- **Verlorener Schaltbefehl wird wiederholt** — kam ein Befehl nicht beim Gerät an (z. B. Tarif-Heizstab auf 0 am Ende des günstigen Fensters, Rücknahme bei „Manuell“, SG-Ready aus), galt er trotzdem als geschrieben und der Heizstab lief weiter aus dem Netz; jetzt sendet SEA ihn erneut.
- **Feste Wörter an einer Stelle** — Tarifart, Regelstufe, Führungsstufe, Batterie-Schritt, Heizkörperart, Kreis-Nutzung, Zirkulation und Ladebefehl sind benannte Konstanten; ein Test hält die Tabellen und Auswahllisten dazu gleich. Keine sichtbare Änderung.
- **Steuerart eines Geräts gilt wirklich** — SEA steuerte ein Gerät über die zuerst eingetragene Entität, auch wenn danach auf „Sollwert“ umgestellt oder „keine“ gewählt war; jetzt zählt die gewählte Steuerart, „keine“ steuert nichts (die alte Auswahl bleibt für ein Zurückwechseln gespeichert).
- **Wärme speichern nach Neustart zurückgegeben** — speicherte ein Raum gerade Wärme über Komfort und SEA ließ ihn nach einem Neustart los (Absenkung aus, Manuell, nur beobachten), blieb er bis zu 2 K zu warm; jetzt bekommt er seine Komforttemperatur zurück. Die Raum-Zustände sind benannte Konstanten.
- **Wärmeauswertung in Bausteinen** — die Wärme je Ebene und ihre Begründungstexte sind in einzeln geprüfte Teile zerlegt, die Auflösung Haus/Kreis/Wohnung/Raum ist eine Klasse mit benannten Durchgängen; die Ergebnisse sind unverändert.
- **Heizung aufgeräumt** — Raster und Grenzen eines Sollwerts, „hält SEA ihn noch?“ und die Beschreibung eines Heizkreises gibt es je einmal; die Heizkreis-Führung ist in kleine Schritte geteilt; die Plan-Spur der Kreise nennt den Grund der Führung statt eines eigenen; die Raumabsenkung spricht den Speicher direkt an (eine Umbenennung kann die Abstimmung mit den Kreisen nicht mehr still abschalten).
- **Heizungskarten verlässlicher** — die Karte „Heizkreis-Führung“ bleibt nach Änderungen auf Vorgaben gefüllt; Urlaub auf Heute und in der Karte kommt vom Server und warnt, wenn die Absenkung aus ist; vom Server korrigierte Werte erscheinen sofort; Warmwasser zurück auf Heizung wird wieder beobachtet; der Stand zeigt den wirklich geschriebenen Sollwert; Einheiten bleiben am Handy beim Feld, die Hilfe ist dort erreichbar.
- **Heizungsauswertung genauer** — steht ein Wärmezähler über den Beginn des Zeitraums still, bekommt der erste Tag nicht mehr die doppelte Wärme; die Heizersparnis rechnet ohne Außenfühler mit der Wetterprognose, zählt Wochenplan-Räume, die SEA im Urlaub hält, und nutzt dieselbe Bedarfsformel und Arbeitszahl wie die Lastprognose; Zählerstände bleiben 14 Monate für die Warmwasser-Monate.
- **Heizkreis-Führung: Aufheizen ist kein Mangel** — ein Raum gilt erst als zu kalt, wenn er bei offenem Ventil eine halbe Stunde nicht wärmer wird; die 14-Tage-Empfehlung vergisst am Monatsersten nichts mehr; „folgt den Räumen“ lernt nicht mit; ein leerer Mindest-Vorlauf gilt als 25 °C und springt nicht mit der Außentemperatur; eine anderswo geänderte Steilheit lässt neu lernen; Übernehmen prüft, ob die Empfehlung noch gilt.
- **Räume: Absenkung und Urlaub verlässlicher** — die Aufheizrate lernt nur aus Aufheizen bis Komfort; begonnenes Vorheizen hält in jedem Raum und über Neustarts; Urlaub endet überall zur Komfortzeit der Wohnung; die frühe Rückkehr wird auch mit Räumen ohne Personen erkannt; Thermostate bekommen Werte in ihren Grenzen und Schritten; Heizkreise warten nach einem Neustart auf die erste Raumentscheidung; Vorheizen rechnet mit der eigenen Heizkurve; die Lastprognose zieht im Urlaub nur bis zum geplanten Vorheizbeginn ab.
- **Heizkreis-Führung lernt auch mit Warmwasser-Kreis** — die Heizungsauswertung wurde bei einem Warmwasser-Kreis nie behalten: die Führung meldete täglich „Raumbedarf noch nicht geladen“ und senkte nicht ab, die Analysen rechneten jedes Mal neu; zu kurz versorgte Räume stehen jetzt mit Namen und Temperatur im Stand.
- **Temperaturabsenkung übersichtlicher** — die Karte ist in Klappkarten gegliedert (Allgemein, Urlaub für alle, Heizkreise, je Wohnung); Abreise und Rückkehr stehen mit Tag und Uhrzeit je auf einer Zeile, die Hinweise sichtbar statt nur als Tooltip; Datumsfelder sehen aus wie die übrigen Felder.
- **Heizkreis-Führung: Testlauf und Kurven-Empfehlung** — „beobachten“ zeigt jetzt, wie weit „führen“ Tag für Tag absenken würde (vorher nur ein Schritt); auf Heute kommen Vorschlag und Empfehlung für die eigene Heizkurve (anheben, andere Steilheit oder absenken) als Hinweis mit Knopf zum Übernehmen; fehlen Daten, sagt der Stand, ob Wettervorhersage oder Raumtemperaturen.
- **PV-Prognose eine Stunde früher, wie sie gemeint ist** — Forecast.Solar meldet die Energie der Stunde, die an einem Zeitpunkt endet; SEA las sie als die Stunde danach (am Nachmittag bis 1 kW Prognose bei Dunkelheit); die gespeicherten Prognosen werden einmal mitverschoben, die Korrektur lernt sofort richtig.
- **Prüfbank mit den echten Reglerwerten** — die Simulation (Testbank und Analysen, die Tage nachfahren) lief fest mit 0,2 statt der ausgelieferten 0,35/0,8; alle Pflicht-Prüfungen bestehen mit den echten Werten.
- **Gespeicherte Simulationstage veralten nicht mehr unbemerkt** — welche Module ein simulierter Tag nutzt, ergibt sich jetzt aus dem Code selbst (vorher fehlten zehn, u. a. die Takt-Erkennung); die Regelung greift nicht mehr auf die Analyse-Schicht zu.
- **Fehler im Protokoll mit Ort** — Fehler der Regelung und der Hintergrund-Rechnungen stehen beim ersten Mal und dann stündlich mit Ablauf im Protokoll, Plan-Fehler als Warnung statt nur im Debug.
- **Aufräumen** — die Einstellung des 2026 abgelösten Batterie-Optimierers entfällt; Simulations-Kopien lesen nichts mehr von der Platte; eine fehlgeschlagene Datenbank-Erweiterung wird gemeldet statt verschluckt.
- **Vorheizen ohne Preis nicht mehr nachts aus dem Netz** — eine Stunde ohne Preis gilt als Durchschnittspreis statt als so billig wie Sonnenstrom; ein überwiegend sonniges Vorheizfenster heizt bei Wolken nicht aus Akku und Netz weiter.
- **Preis-Entität: nach der Prognose kein Preis** — Stunden nach dem Ende der Preisprognose bekommen nicht mehr den aktuellen Preis (die Nacht sah sonst so billig aus wie der Mittag).
- **Zielprüfung ohne Uhrzeit-Sprung** — der Wert einer gespeicherten kWh richtet sich nach dem Tagespreis, nicht nach dem Preis der Prüf-Uhrzeit (bei HT/NT sprang er um 22 Uhr); steht „Heizstab vor Akku“ in der Liste, bleiben die Vorschläge für Auto und Wärmepumpe erhalten.
- **Urlaub in der Lastprognose nicht doppelt** — was die bisherigen Urlaubstage im gelernten Verbrauch schon zeigen, wird nicht noch einmal abgezogen.
- **Wolken sind keine taktende Last** — an einer Wolkenkante schwankt der errechnete Hausverbrauch kurz mit der PV; das zählt nicht mehr als Backofen-Takt (vorher bis zu 2 kW Netzbezug für Minuten).
- **Eigene Regeln ohne Netzsensor** — fällt der Netzsensor aus, setzen Regeln auf Netz oder Überschuss aus, statt mit 0 W zu schalten.
- **Tarifvergleich: Tage und Monat passen zusammen** — der Akku-Endstand wird verrechnet (HT/NT war über die Oktobertage 11 % zu teuer), „günstig“ gilt je Tag statt je Monat; die eigene Tarifzeile zeigt den echten Netzbezug und die echte Autarkie.
- **Nachregeln ohne Netzladen gemessen** — Zeiten, in denen der Akku gezielt aus dem Netz lädt oder ins Netz entlädt, zählen nicht mehr als „langsames Nachregeln“ (Oktober 0,19 → 0,38).
- **Wärmezähler, der stillsteht** — holt er danach auf, wird die Wärme auf die Stunden verteilt, in denen er stand (kein 0-kWh-Tag mit Doppeltag danach); holt er nicht auf, gelten diese Tage als unbekannt. Die Hauskennlinie wird damit wieder berechnet.
- **Heizungsersparnis nur aus SEAs Absenkungen** — SEA schreibt mit, wann es einen Raum abgesenkt hält; Absenkungen von Hand, vom Thermostat selbst oder in Wohnungen ohne Personen zählen nicht mehr.
- **Nacht-Ergebnisse werden wieder gespeichert** — seit 03.10. wurde kein Tag mehr festgeschrieben (die Suche begann 400 Tage zurück und gab vor den ersten Messwerten auf); die Analysen rechneten deshalb alles aus den Rohdaten.
- **Gäste-Wohnung nach dem Urlaub warm** — eine Wohnung ohne eingetragene Personen bekommt nach Urlaubsende einmal ihre Komforttemperatur zurück, statt auf der Urlaubstemperatur zu bleiben.
- **Backup mit alten Reglerwerten** — ein Backup von vor 0.15 stellt die alten Standards 0,2/0,6 jetzt auch auf 0,35/0,8 um.
- **Akku folgt dem Überschuss schneller** — Regler hoch 0,2 → 0,35, Abbau 0,6 → 0,8 (alte Standards werden einmal umgestellt, eigene Werte bleiben); an echten September-Tagen halbiert sich die Einspeisung bei freiem Akku, der Netzbezug beim Laden sinkt auf ein Drittel.
- **„Ohne Steuerung“ mit Systemgrenze** — der Vergleichsakku regelt so schnell nach wie der echte (aus den Daten gemessen); das Nachregeln zählt nicht mehr gegen SEA (September −4,26 → −1,20 €), das ⓘ zeigt den Anteil.
- **Heizstab nie mehr automatisch vor den Akku** — im September stellte die Zielprüfung mittags fast täglich auf „Heizstab vor Akku“, der Akku wurde dann oft nicht voll (Hauptgrund für „Ohne Steuerung“ −4,26 €); eine selbst eingestellte Reihenfolge bleibt.
- **Vergleich schneller** — die drei Vergleiche kommen in einer Abfrage aus einem Durchgang durch die Daten (vorher drei gleichzeitig), eine wiederholte Abfrage kommt 10 Minuten lang sofort.
- **Analysen ohne alte Zahlen** — beim Wechsel des Zeitraums leeren sich die Karten sofort („wird berechnet …“), statt bis zur Antwort die Werte des vorigen Zeitraums zu zeigen; ein nicht berechneter Vergleich wird wiederholt und sagt es („nicht berechnet“, Erneut berechnen) statt „–“.
- **Analysen ohne Journal, Vergleich mit Heizung** — „SEA-Einsparung aus Entscheidungen“ entfällt (buchte den Akku-Eigenverbrauch als SEA-Ersparnis); der Vergleich bekommt die Zeile „Ohne Heizungsabsenkung (geschätzt)“; ⓘ bei „Ohne Steuerung“ zeigt, woher ein Minus kommt; verschobene Energie und Akku-Endstand werden genauer verrechnet, der Mehrverlust des echten Akkus geht nicht zu SEAs Lasten; abgeschlossene Tage kommen aus den Nacht-Ergebnissen, die Heizungs-Auswertung übersteht einen Neustart.
- **Urlaub endet nicht mehr beim Start** — „früher zurück“ zählt erst, wenn die Wohnung im Urlaub schon weg war; ein Urlaub ab 0:00 endete nach 15 Minuten, weil noch alle zuhause waren.
- **Tabellen mit Spaltenhilfe bündig** — die ⓘ sitzt in der Überschrift; vorher rutschten die Werte der Heizungs-Tabellen (und aller Tabellen mit ⓘ) eine Spalte daneben.
- **Seiten sofort nach dem Start** — der Webserver startet vor den Rechnungen, regelmäßige Abfragen stauen sich nicht mehr; „Vorgaben“ wartet nicht mehr auf das Zählen des Verlaufs, „Status“ übernimmt die Batterie-Gesundheit aus der Messung beim Start; die Heizungs-Auswertung sagt „wird berechnet“ statt eine Verbindung zu belegen; langsame Abfragen stehen im Protokoll; „Heute“ sagt, wenn der Tagesplan noch berechnet wird; das Protokoll nennt in den ersten Minuten, was den Server aufhält.
- **Eigener Wochenplan am Thermostat** — Wohnungen/Räume, deren Thermostate selbst nach Plan schalten (z. B. FRITZ!DECT), steuert SEA nur im Urlaub; zur Rückkehr gilt die höhere der beiden Plantemperaturen vor dem Urlaub.
- **Urlaub je Wohnung** — mehrere Urlaube je Wohnung mit Abreise- und Rückkehrzeit, „Urlaub für alle Wohnungen“ als Schnelltaste; Urlaubstemperatur per Pfeil ab Eco, nie unter dem Frostschutz; Warmwasser optional nur, solange alle Wohnungen gleichzeitig im Urlaub sind; früher zurück beendet den Urlaub; Heizkreise richten sich nach all ihren Wohnungen; „Heute“ kündigt den Urlaub an; die Hausverbrauchs-Prognose rechnet mit der eingesparten Heizenergie.
- **„Anlage“ statt „Komponenten“** — die Karte mit Netz, PV, Speicher, Geräten heißt jetzt „Anlage“; die Fahrzeuge stehen darin als eigener Eintrag direkt unter den Wallboxen (Zähler eine Ebene tiefer).
- **Planfenster mit Herkunft** — jedes Fenster sagt, wie viel Watt aus PV, Batterie und Netz kommen; Batterie, Auto und Wärmepumpe richten sich nach ihrem Anteil. Die Zielprüfung rechnet auf dem Tag des Plans.
- **Ein Tagesplan** — die alte Faustregel-Tagesplanung entfällt; Warnungen, „kein Fenster für die Anhebung“, geplante Anhebungs-Balken im Verlauf und die Einsparprognose kommen aus dem Lauf des Plans.
- **Heute = der Plan** — Diagramm, Fenster und Briefing zeigen den Lauf genau des Plans, der gerade gilt (neu gerechnet mit jedem Plan, nicht nach eigener Uhr).
- **Plan in Viertelstunden** — Plan, Ausblick und Zielprüfung rechnen mit derselben Prognose im 15-Minuten-Raster der Uhr (PV zur Stundenmitte, Börsenpreis je Viertelstunde, Jetzt-Wert aus der Live-Bilanz ohne SEAs eigene Lasten).
- **Ein Zuhause je Wert** — Anhebung/Netzbezug-Decken folgen ihren Einträgen in der Prioritätenliste; Batterie-Unterstützung nur noch Ja/Nein; Leistungszahl nur an der Wärmepumpe; „Vorzeichen umkehren“ nur am Netz (alte Werte werden übernommen).
- **Weniger Last auf dem Pi** — die Batterie-Gesundheit wird höchstens stündlich neu aus dem Verlauf gerechnet, die Einstellungen je Seitenaufruf einmal geladen; HT/NT, Ladestand mehrerer Batterien und Uhrzeiten nach je einer Regel.
- **Auto** — ohne eingetragene Kapazität plant SEA mit der Vorgabe (vorher kein Ladeplan); Ausblick und Zielprüfung rechnen mit den Ladeverlusten und der kleineren Leistung von Wallbox und Auto.
- **Heizstab an der Steckdose** — bekommt in Ausblick und Zielprüfung seinen Speicher (heizte dort endlos).
- **Ausblick = Tagesplan** — beide rechnen mit derselben Hauslast-Prognose; Planfenster werden mit den dynamischen Preisen bewertet; „Speicher +50 %“ vergrößert bei mehreren Batterien die eine um ihre eigene Größe.
- **Solarprognose** — ein Fehler beim Abruf beendet die Aktualisierung nicht mehr bis zum Neustart.
- **Oberfläche aus einem Guss** — Entitätszeilen, Hilfe-Fenster, Auto- und Maschinenknöpfe kommen je aus einem Baustein; „Automatisch laden“ steht unter Heute jetzt auch nach „Sofort laden“.
- **Batterie „Wechselrichter regelt selbst“** — der Automatik-Modus ist jetzt einstellbar (Häkchen oder Entität).
- **Aufgeräumt** — die alte globale Strategie-Auswahl und weitere ausgemusterte Einstellungen entfallen; der Live-Ladestand mehrerer Batterien wird mit der gemessenen Kapazität gewichtet; Neuplanung nur noch für Einstellungen, die es gibt.
- **Anzeige bei Sensor-Ausfall** — Fluss, Sankey, Kacheln und Überschuss zeigen „–“ statt eines erfundenen Hausverbrauchs; die Kacheln sagen Netzbezug/Einspeisung und Batterie lädt/entlädt statt eines Vorzeichens.
- **Energiebilanz Heute** — dieselben kWh wie unter Analysen (vom Server aus den Rohdaten, mit Batterie geladen/entladen).
- **Verlauf** — Batterie mit umgekehrtem Vorzeichen richtig herum; Zeitmarken nach der Zeitumstellung richtig; „Heute“/„jetzt“ folgen der Uhr; Strategie-Zeiten mit Datum in Mehrtagesansichten; Gerätefarben wie überall.
- **Geld** — negative Journal-Zeilen rot; der Ziel-Vorschlag nennt die Ersparnis auf der Stromrechnung (sonst „bewertet … besser“); Ø-Preis im Plan = Kosten ÷ bezogene kWh; kein „−−“ bei negativer Einspeisung; „Fest = Ist-Kosten“ korrigiert.
- **Hilfe** — ⓘ auch bei Fahrzeugen, Strategie-Regeln und Tabellenköpfen; die Bedeutung von „fertig bis/nicht vor“ sichtbar.
- **Priorität WP-Anhebung ↔ Batterie** — die Liste entscheidet: eine Wärmepumpe über der Batterie bekommt deren Überschuss, eine Batterie darüber behält ihren Laderaum; Batterie-Unterstützung nur für Kreise über ihr.
- **Sensor-Ausfall** — getrennte Bezug/Einspeisung oder eine von mehreren PV-Anlagen unlesbar gilt als unbekannt statt 0 W (ein schlafender Wechselrichter nachts bleibt 0 W).
- **Auto** — die Ladegrenze steht nur noch am Fahrzeug (die alte 99-%-Grenze der Wallbox entfällt); Ladeverluste einstellbar (Vorgabe 10 %), die Frist rechnet mit ihnen.
- **Tarif** — ein Gerät nach seinem spätesten Start läuft auch im günstigen Fenster trotz Budget; das Fristfenster reicht über Mitternacht; Börsenpreis ohne Entität zählt als Preisquelle; eine einzige Regel „günstig jetzt“ (live wie im Ausblick, mit Einheiten).
- **Zyklenkosten** — je Batterie einstellbar, Vorgabe 0 ct; Planer und Regelung rechnen mit demselben Wert.
- **Plan** — eine teure Stunde entlädt nur den Netzbezug, nicht den ganzen Hausverbrauch.
- **Ausblick & Zielprüfung** — dynamische Preise immer dabei, nur Heizstäbe zählen als Wärme, kW-Verläufe richtig gelesen, alle Batteriebänke im Speicherwert.
- **Analysen** — unbekannte Netz-/PV-Werte werden übersprungen statt als 0 gezählt; gespeicherte Tage zu ihren echten Zeiten bepreist; Batterie-Kapazität ohne Lücken-Fehler.
- **Zeitumstellung** — Vorheizen, Heizstab-Tagesmenge, Tagesausblick und Batteriepflege rechnen mit der echten Uhr.
- **Robustheit** — Messwerte mit Komma gelesen, unbekannter Ladestand löst keinen Geld-Wächter aus, kein versteckter Import-Kreis mehr.
- **Zirkulation** — beim Haus angeben (ständig, Zeitfenster, Entität oder keine): die gemessene Warmwasser-Temperatur zählt dann, wenn das Wasser wirklich so gezapft wird.
- **Pufferspeicher** — Inhalt und Fühler an der Wärmepumpe: der Ausblick rechnet die Anhebung der Heizkreise über den Puffer; ein Verdichter, Warmwasser zuerst.
- **Simulation der Anhebung** — jeder Kreis mit seinem eigenen Sollwert, nur das Warmwasser mit Speichermodell, die Leistung der Wärmepumpe als Summe ihrer Kreise.
- **Laufende Wasserzähler** — eigener Maßstab: kleine Ausreißer, Nullstände und ein Zählertausch zählen nicht mehr als Verbrauch.
- **Übernahme der Wärmepumpen-Kreise** — eine einzige, verliert keine Werte mehr (gleicher Sollwert, zwei Kreise auf einem Sollwert, ohne Wohnungen); eine Simulation schreibt nie die echte Konfiguration.
- **Weniger Last auf dem Pi** — Monatszähler nur bei Änderung gespeichert, abgeschlossene Warmwasser-Monate gemerkt statt alle 3 Stunden neu gelesen.
- **Oberfläche** — Namen statt Kennungen beim ersten Öffnen, Wärmepumpen-Karte aktuell, Neuladen nur einmal je Version, Warmwasser nicht in Führung und Raumauswahl, ⓘ-Hilfe auch in Vorgaben und Dialogen, Status-Seite mit den Kreis-Entitäten.
- **Nach einem Update** lädt eine offene SEA-Seite sich selbst neu (sie zeigte sonst die alte Oberfläche mit den neuen Daten).
- **Warmwasserbereiter** — ein Kreis mit einem Warmwasserbereiter als Sollwert ist immer Art Warmwasser; ein Heizkreis, der den Sollwert eines Karten-Kreises schon besaß, übernimmt dessen Art.
- **Warmwasser-Temperatur** — gemessen zählt je Tag der Wert, den das Wasser mindestens 6 Stunden erreicht, statt des Monatsmittels mit der Abkühlung im Stillstand; die Verluste fallen nicht mehr zu hoch aus.
- **Laufende Wasserzähler** — rechnen mit denselben Zählerregeln wie die Wärmezähler; ein kurzer Ausreißer zählt nicht mehr als ganzer Zählerstand.
- **Ein Heizkreis-Begriff** — alle Kreise, auch die Warmwasserbereitung, werden unter Heizung angelegt (Art Heizung/Warmwasser); die Kreise der Wärmepumpen-Karte wurden einmal dorthin übernommen.
- **Einheitliche Dialoge und sichtbare Hilfe** — alle Dialoge über ein Gerüst (× schließt immer richtig), gleiche Listen und Quellen-Wahl, ⓘ an jeder Beschriftung mit Hilfe (auch am Handy), Konflikte rot, Einheiten hinter dem Feld.
- **Heizungsanalyse sparsamer** — rechnet nur bei geänderter Struktur neu, nie mehrfach gleichzeitig; Warmwasser wird gemerkt; Fehler einmal gemeldet statt ständig.
- **Heizung geprüft und berichtigt** — Monats-/Wasserzähler robust gegen kurze Nullen, Korrekturen und Tage ohne Verbrauch; Grenzen für Heizkurve und Raumtemperaturen; Dialoge schließen richtig, Eingaben bleiben beim Speichern erhalten.
- **Warm-/Kaltwassertemperatur gemessen** — je eine Entität oder ein fester Wert; je Monat gemittelt, beim Kaltwasser aus den Tagestiefstwerten (Rohrfühler).
- **Zähler, die täglich oder monatlich melden** — je Wärmezähler wählbar (z. B. Messdienst-Werte); sie zählen für den Tag bzw. Monat davor, mit Hinweis bei falscher Einstellung.
- **Warmwasser je Monat** — WW-Wärme der Wärmepumpe gegen die Warmwasserzähler der Wohnungen: Verluste von Speicher und Zirkulation und der Anteil je Wohnung.
- **Taktende Last** — bei einem im Minutentakt schaltenden Gerät (Backofen) lädt die Batterie ruhig mit dem mittleren Überschuss, statt jedem Sprung hinterherzulaufen.
- **Eine Karte zur Zeit** — eine geöffnete Karte schließt die anderen derselben Ebene; F1/? springt zum Hilfetext der geöffneten Karte.
- **Ausgeliefert als Kompilat** — das Image enthält den Regelkern nur noch als Maschinencode; jeder Bau testet die kompilierte Fassung vollständig, bevor er ausgeliefert wird.
- **Ohne Lizenz gibt SEA die Geräte zurück** — eine Stunde lang zurück, wie das Haus ohne SEA läuft (PV frei, Sollwerte 0, Lasten aus, Steckdosen/Wallbox an, Heizung und Räume zurück), dann Hände weg.
- **30 Tage Probezeit** — eine neue Anlage steuert ohne Schlüssel; gesperrt nennt „Heute“, was SEA in den letzten Tagen gespart hätte.
- **Lizenz-Ablauf angekündigt** — ein befristeter Schlüssel nennt sein Ende 14 Tage vorher auf „Heute“; abgelaufen sagt der Hinweis, seit wann.
- **Lizenzierung aktiv** — SEA steuert nur mit gültigem Lizenzschlüssel (an den Raspberry Pi gebunden, Eingabe unter Einrichtung → Lizenz); ohne Schlüssel zeichnet es weiter auf und zeigt alles an.

## 0.14.1

### Haus, Wohnungen & Räume
- **Haus, Wohnungen, Räume, Thermostate** — eine Hierarchie für Heizung und Absenkung; die Absenk-Gruppen werden übernommen.
- **Mehrere Thermostate je Raum** — eine Entscheidung je Raum an alle Heizkörper.
- **Wärmezähler auf jeder Ebene** — auch mehrere je Ebene (addieren sich), Rest des Zählers darüber oder Summe darunter; Kennzahlen je Ebene.
- **Wärmezähler je Heizkreis** — Haus → Heizkreis → Raum; gemessene Kreiswärme wird anteilig auf die Räume verteilt; die Heizungs-Karte ist das Haus, darin Heizkreise und Wohnungen.
- **Heizkörper-Normleistung** — Wärme in Watt, Schätzung je Raum ohne Zähler, nötige Vorlauftemperatur je Raum.
- **Raumsoll des Heizkreises aus einer Klima-Entität** — dann gilt deren Solltemperatur.
- **Ein Heizkreis-Begriff** — Anhebung, Abwesenheits-Absenkung und Führung am Heizkreis unter Heizung; Wärmepumpen-Kreise mit gleichem Sollwert werden übernommen.
- **Heizung gegliedert wie Komponenten** — „Heizung“ mit den Hausangaben, darin die Karten „Heizkreise“ und „Wohnungen“.
- **Heizung als Klappkarten** — Heizkreise und Haus wie die Komponenten; Wohnungen, Räume und Thermostate darin aufklappbar.
- **Wohnungen und Räume umsortieren** — ▲▼ in der Kopfzeile ihrer Klappkarte.
- **Wärmequelle als Dialog** — je Ebene eine Zeile „Wärme“; der Dialog zeigt nur die passende Auswahl, eine Wohnung an einem gemessenen Heizkreis ist dessen Rest statt des Hauszählers.
- **Heizkreis als Summe seiner Räume** — so kann der andere Kreis der Rest des Hauszählers sein; Normleistung 0 = kein Heizkörper; Räume ohne Thermostat heizen wie ihr Kreis.
- **Fußbodenheizung nach Fläche** — ohne Normleistung teilt sich die gemessene Kreiswärme nach Fläche × Heizzeit × Übertemperatur; Beschriftung „Anteil am Heizkreis“ / „Wärme des Heizkreises“.
- **Fußbodenheizung teilt auch ohne Raumtemperatur** — Räume nur mit Ventil oder ganz ohne Angabe bekommen ihren Flächenanteil; mehrere Wohnungen als Rest eines Kreises teilen ihn nach ihren Räumen.
- **Rest mehrerer Heizkreise** — eine Wohnung an Heizkörpern und Fußbodenheizung ist der Rest dieser Kreise, nicht des Hauszählers; der Dialog nennt sonst den Grund.
- **Normleistung klar benannt** — Bezugspunkt 75/65/20 °C (EN 442) steht am Feld; ein anderer Punkt ist immer eintragbar.
- **Wohnfläche zeigt die Summe darunter** — grau im leeren Feld; ein eigener Wert neben einer anderen Summe nennt sie.
- **Heizzustand je Raum** — „Ventil offen · heizt“ / „Ventil zu“, ohne Ventil „heizt“ / „heizt nicht“, auch ohne Raumtemperatur; „1 Raum“ / „3 Räume“.
- **Offen/zu-Ventile richtig gezählt** — jede Öffnung zählt mit (vorher nur die letzte: Taktventile zu hoch).
- **Stellventil als Ventil-Entität** — HA-`valve` (offen/zu) wählbar, gezählt wird die Zeit offen; dazu Öffnung in % oder Ein/Aus.
- **Heizkreise: „Kreis für“ Heizung/Warmwasser; Personen-Regel überall gleich** — Simulation nimmt die passende Arbeitszahl; eine Regel für die Personen eines Raums (eigene, sonst die der Wohnung) überall gleich; SG-Relais nach Neustart einmal zurückgesetzt; gelernte Raster und SG-Merker entfernter Entitäten werden aufgeräumt.
- **Heizung: Einrichtung und Zähler robuster** — gelernte Aufheizrate bleibt beim Speichern; mehrere Wohnungen als Rest des Hauses werden genannt; Heizkreis-Löschen fragt nach; ein falscher Zählerwert verfälscht keinen Tag mehr.
- **21 °C statt 20 °C** — angenommene Raumtemperatur, wo kein Raumwert vorliegt.

### Heizung steuern
- **Heizkreis-Führung** — SEA verschiebt das Raumsoll des Heizkreises: beobachten, den Räumen folgen oder vorsichtig lernend tiefer (bessere Leistungszahl der Wärmepumpe).
- **Heizkreis-Führung sicherer** — eigene Schreibungen nie als Handänderung, „aus“ und entfernte Kreise stellen zurück, Lernen nur aus wirksamer Absenkung, nie über die eigene Kurve.
- **Heizkreis-Führung als eigene Strategie** — mit eigenem Schalter, unabhängig von „PV-Überschuss“ (vorher schrieb sie nur mit diesem).
- **Heizkreise unter Vorgaben** — Absenkung und Führung je Kreis in ihren Strategie-Karten; ein Speichern unter Einrichtung überschreibt keine Vorgaben mehr.
- **Heizkreis-Spur auf „Heute“** — zeigt, wann ein geführter Kreis tiefer oder höher läuft (blass = nur Vorschlag).
- **„Manuell“ ruht auch die Absenkung** — Räume und Heizkreise bekommen einmal ihren eigenen Wert zurück.
- **Absenkung ausschalten stellt Räume zurück** — abgesenkte Räume bekommen einmal ihre Komforttemperatur, wie die Heizkreise.
- **Heizkreis folgt den Räumen richtig** — ein Raum auf Komfort hält den Kreis oben (vorher reichte ein abgesenkter Raum).
- **Anhebung je Speicher in der Prioritätenliste** — Warmwasser und jeder Heizkreis mit eigener Stelle, eigenem Häkchen und eigener Batterie-Unterstützung; die eigene Karte entfällt.
- **Anhebung bei Überschuss lesbar** — die Zahl ist die Anhebung in K (keine Priorität); Erklärung in eigener Zeile, gleich in Heizung und Wärmepumpe.
- **Heizung schreibt verlässlicher** — Sollwerte auf dem Raster des Geräts (gerundete Werte gelten nicht mehr als Handänderung); Kreis-Absenkung nach den Personen seiner Räume; gehaltene Thermostate bekommen auch nach Neustart oder Entfernen ihren Komfort zurück; SG-Ready lässt selbst geschaltete Relais in Ruhe; Mindest-Vorlauf gilt auch beim Folgen.
- **Arbeitszahlen der Wärmepumpe per Stift** — Warmwasser und Heizung je als fester Wert oder aus einer oder mehreren Entitäten (Kaskade: Mittelwert); Heizkreis-Anhebung in Plan und Ausblick mit der Jahresarbeitszahl Heizung.
- **Verlauf ordnet richtig zu** — Absenkung und Führung erscheinen nicht mehr als „WP-Anhebung“; eine Absenkung zählt nicht mehr als Anhebungs-Einsparung.

### Wärmezähler & Heizungsanalyse
- **Wärmezähler: Rücksprung = Neustart mit Offset** — fortlaufende, Monats- und Tageszähler; springt ein Wert zurück, zählt der Zähler vom letzten Stand als Offset weiter (auch Tages- und Stundenzähler, grob meldend, über Mitternacht); falsche Werte, auch mehrere hintereinander, und ein Sprung nach einem flachen Tag zählen nichts.
- **Wärmezähler robust gegen Ausreißer und seltene Meldungen** — stündlich oder grob meldende Zähler zählen voll, auch über Mitternacht; falsche Werte, Tausch und Ausreißer zählen nichts; Hinweise nennen den passenden neuen Zähler und bei Elektroheizungen die fehlende Heizzeit.
- **Heizungsanalyse nennt die echte Ursache** — Rest geht an die offene Wohnung (Reihenfolge egal); Heiztage, Raumhinweise, fehlender Vorlauf, Zähler ohne Werte oder mit unbekannter Einheit; „3 K aufheizen“ mit dem Heiz-Vorlauf; neue Fühler und Arbeitszahl sofort; Einheit „kwh“ erkannt; Tabellen auf dem Handy wischbar.
- **Analyse nennt, was der Heizungsaufteilung fehlt** — welche Räume ohne Normleistung, zwei angekreuzte Rest-Kreise; summierter Kreis in der Analyse; 0-W-Räume ohne Anteil.
- **Analyse sagt, wenn die Außentemperatur fehlt** — mit dem Weg zur Einstellung (Einrichtung → Wetter).
- **Neuer Wärmezähler: Analyse sagt, dass der erste ganze Tag noch fehlt** — statt nur „keine Wärmemenge“.
- **Analyse nennt fehlende Wohnfläche** — „im Heizkreis fehlt die Wohnfläche bei: Bad“; zwei Rechenfehler bei Wohnungen an mehreren Kreisen behoben.
- **Raum-Hinweise einheitlich** — eine Ursache, eine Meldung: zu wenig Verlauf (mit den Lücken), keine Raumtemperatur, Außentemperatur nicht eingerichtet.
- **Energieklasse als Richtwert** — Heizwärme im typischen Jahr aus der Kennlinie, je m² und als Klasse; mit Wärmepumpe auch als Strom (÷ Leistungszahl).
- **Analysen in zwei Bereichen** — „Energie & Kosten“ mit dem Zeitraum, „Heizung & Gebäude“ mit eigenem Zeitraum (30/90 Tage, Heizperiode).
- **Analysen als Klappkarten** — jede Karte außer „Zeitraum“ klappt und bleibt im Browser gemerkt; „Räume & Wärmeverlust“ mit klappbaren Teilen.

### Auto & Laden
- **Mindest-Ladestand immer durchgesetzt** — in jeder Stufe außer „Manuell“; der Hinweis nennt den echten Grund statt „früher anstecken“.
- **„Laden beenden“ endet mit dem Abstecken** — und Wallbox-Zustände wie „SuspendedEV“ zählen als angesteckt (das Auto lud sonst nie zum Mindestwert).
- **Sofort laden fragt den End-Ladestand** — dort endet das Laden, bis abgesteckt oder „Automatisch laden“.
- **Sofort laden sicherer; Strom-Klasse mit Jahresarbeitszahl Heizung** — Fenster warnt bei Ziel unter Ladestand/Minimum; ohne Stecker-Erkennung übernimmt SEA am Ziel wieder; Heute zeigt „Laden beendet“ mit „Automatisch laden“.

### PV & Batterie
- **PV-Begrenzung neu** — Obergrenze aus Hausverbrauch, Netzbezug, Deckel und Batterie-Spielraum: viel weniger verschenkte PV; der Einspeise-Deckel wirkt jetzt auch ohne steuerbare Batterie, nur mit der Leistungsgrenze des Wechselrichters.
- **Hinweis zur gesetzlichen Einspeisegrenze** — die muss der Wechselrichter selbst halten; SEA reagiert dafür zu langsam.
- **Leere Batterie wird nicht mehr zum Entladen aufgefordert** — „Aktuell“ zeigt bei der Batterie, was wirklich fließt.

### Bedienung & Hilfe
- **Online-Hilfe mit F1 und ?** — Hilfe springt zur angeklickten Karte, Dokumentation durchgehend verlinkt mit Bildern einer Beispielanlage; Seite links bündig auf weißem Grund wie der Smart Configurator.
- **Verlauf: Kurven in allen Plots ein-/ausblendbar** — Klick auf den Legenden-Eintrag auch bei „Weitere Messgrößen“ und Strompreis; Auswahl bleibt gespeichert.
- **Vorgaben merken sich offene Karten** — Ziel, Grenzen, Strategien & Regeln, jede Strategie und Regel bleiben im Browser auf- oder zugeklappt.

## 0.14.0

### Heizung beobachten
- **Heizkreise und Räume einrichten, beobachten und verstehen** — je Raum Auskühl- und Aufheizzeit, Wind- und Sonneneinfluss, Estrich-Verzögerung; Energiekennlinie mit Wärmeverlust des Hauses und Heizlast (Analysen).

### Heizung schalten
- **Vorausschauend vorheizen** — je Absenk-Gruppe zuschaltbar: Vorheizbeginn aus Raummodell, Außentemperatur-Prognose und Vorlauf; tägliche Absenkung nur in flinken Räumen; offenes Fenster = Frostschutz.
- **Urlaub** — von–bis: alle Räume abgesenkt, auch Fußbodenheizung, rechtzeitig zur Rückkehr wieder warm.
- **Räume als Wärmespeicher** — bei PV-Überschuss oder günstigem Strom träge Räume bis zu 2 K über Komfort heizen, wenn sie die Wärme bald brauchen.
- **Räume im Tagesplan** — eigene Spur je Raum: abgesenkt, Vorheizen, Wärme speichern, Urlaub, Fenster offen.

## 0.13.2

- **Wetterprognose und eigene Messung** — Außentemperatur und Wind aus einer HA-Wetter-Entität, gegen den eigenen Fühler (z. B. Smart Nature) geprüft und geeicht; Karte „Wetter“ unter Status.

## 0.13.1

### PV-Prognose

- **Die PV-Prognose wird geprüft und geeicht** — Morgenprognose gegen Messung je Stunde, Korrektur je Tagesstunde ab 7 Tagen, Güte in der PV-Karte unter Status; abschaltbar.
- **Netzladen rechnet vorsichtig mit der Sonne** — „füllt die Sonne den Speicher?“ nimmt einen gemessenen schwachen Tag an statt der vollen Prognose.
- **Prognose im evcc-Format lesbar** (z. B. von Solar Forecast ML).
- **Nach einem Neustart gilt die PV-Prognose-Entität sofort** — vorher erst mit ihrer nächsten Änderung (bis dahin plante SEA mit der HA-Prognose).

### Einspeise-Deckel

- **Die PV-Leistungsgrenze wird laufend gelesen** — der Einspeise-Deckel rechnete nach dem Verbinden mit einem eingefrorenen Wert.
- **Ist das Einspeise-Limit aus, gibt SEA seine PV-Begrenzung frei** (auch nach einem Neustart) — sie blieb auf dem letzten Wert stehen.
- **Der Ausblick zeigt die Abregelung durch den Einspeise-Deckel.**
- **Kein negativer PV-Grenzwert mehr** — über dem Deckel ohne PV-Erzeugung schrieb SEA jeden Zyklus einen negativen Wert.

## 0.13.0

- **Die Beta-Zählung beginnt mit jeder neuen Version bei 0.**

## 0.12.0

### Plan, Ausblick & Prognose

- **Der Ausblick folgt keinem veralteten Plan mehr**, dem die Regelung selbst nicht mehr folgt (Planung über eine Stunde gestört).
- **Die angebrochene Stunde wird mit ihrem eigenen Hausverbrauch geplant** (gemessen, letzte 15 min) statt mit dem der nächsten; der Ausblick zählt SEAs laufende Geräte in der ersten Stunde nicht mehr doppelt.
- **Der Batterieplan rechnet nicht mehr mit Entladung ins Netzlade-Fenster eines Autos ohne Batterie-Unterstützung.**
- **Das Briefing nennt die Stromkosten der nächsten 16 Stunden statt „heute“** — gerechnet wurde schon immer über den Planungszeitraum.
- **Die letzte Planstunde zählt wieder eine ganze Stunde** — vorher nur 15 min, der Rest der Stunde fehlte der Planung.
- **Eine laufende Maschine behält im Plan ihren Rest-Lauf** — vorher wurde sie alle 15 min als ganzer neuer Lauf eingeplant (Phantom-Lauf, „Plan geändert“ mitten im Lauf).
- **Liegt die Batterie schon unter der Notstrom-Reserve, ist nicht mehr jede Variante unzulässig** — gewertet wird nur ein Absinken, das die Variante selbst verursacht.
- **Die Simulation kennt jedes Auto an seiner Wallbox mit echtem Ladestand und Anwesenheit** — vorher galt jede weitere Wallbox als belegt mit 40 %, und mit zwei Autos war jede Variante unzulässig.
- **Ausblick und Zielprüfung kaufen keinen Netzstrom nach Preis-Schwelle, den die echte Regelung auslässt** — die Simulation kannte die Prognose nicht, mit der die Regelung „füllt die Sonne ohnehin“ prüft.
- **Ausblick und Zielprüfung rechnen mit derselben PV-Prognose und denselben Preisen wie der Plan** — gewählte Entität zuerst, Stundenmittel zur Stundenmitte (die PV lief eine halbe Stunde vor), Preis je Schritt auch bei HT/NT und Preis-Entität.
- **Der Batterieplan rechnet nur mit dem Überschuss, den vorgezogene Fenster übrig lassen** — erzwungene Fenster und Sonnenfenster von Geräten über der Batterie in der Liste.
- **Verbrauchsprognose und Spar-Gutschrift zählen nur Lasten als SEAs, die SEA selbst eingeschaltet hat** — ein von Hand oder vom Thermostat betriebener Heizstab fehlte in der Prognose (9,6 statt 13,1 kWh am Tag).
- **Die Tagesziel-Prüfung berücksichtigt jedes anwesende Auto** — vorher zählte nur das erste Fahrzeug der Liste, auch wenn es weg war.
- **Geplante Fenster teilen sich den Sonnenüberschuss** — Auto und Wärmepumpe wurden auf denselben Überschuss gelegt, den schon eine Maschine nutzt.
- **Ein abgelaufener übernommener Plan wird verworfen** — danach meldete „Assistiert“ dauerhaft „Plan geändert“, obwohl SEA ohne Plan regelte.
- **Ein vom Plan gestarteter Verbraucher nennt als Grund „Start im geplanten Fenster“** — vorher hieß es auch bei Festpreis „günstiger Tarif“.
- **Simulationen vergangener Tage übernehmen keine heutigen Handeingriff-Sperren oder laufenden Anhebungen mehr.**
- **„Assistiert“ meldet „Plan geändert“ nicht mehr bei Fenstern, die nur durch die Viertelstunden-Neuplanung gewandert sind.**
- **Ein Planschritt rechnet bei Viertelstunden-Börsenpreisen mit dem Mittel seiner Viertelstunden** — er nahm nur die erste, günstig und teuer konnten sich vertauschen.
- **Im Plan sinkt der Ladestand auch in Ruhe-Schritten, wenn die Batterie das Haus deckt** — spätere Schritte rechneten mit einem zu vollen Akku.
- **Bei „Autarkie“ lädt auch ein vorher übernommener Plan nicht mehr günstig aus dem Netz** (Batterie und Wärmepumpen-Vorheizen).
- **Der Planer rechnet mit der Notstrom-Reserve** — er kannte nur die Entlade-Untergrenze und plante darunter.
- **Der Fahrplan liegt wieder auf seinen Stunden** — jeder Schritt trug die Daten der Folgestunde (bis zu 1 h zu früh: Laden im letzten HT-Abschnitt, Maschine vor der Sonne).
- **Börsenpreise im Viertelstundentakt gelten nur für ihre Viertelstunde** — nach dem Ende der Reihe galt der letzte Preis noch eine Stunde.
- **Planungs-Details** — Auto-Ladefenster unter dem Bezugs-Deckel mit der möglichen Leistung, kein WP-Vorheizfenster ohne aktive Anhebung, bei „Autarkie“ kein Vorheizen aus dem Netz, Maschinenfenster nennen ihre Energiequelle.
- **Auch ohne steuerbare Hausbatterie gibt es einen Plan für Auto und Maschinen** — vorher gar keinen, und das Auto lud am spätesten Start zu jedem Preis.
- **Der Ausblick rechnet in „Automatisch“ mit dem Plan, dem die Regelung folgt** — die Simulation verwarf ihn im ersten Schritt.
- **Der Plan behält nachmittags die Nacht** — der Horizont endete beim Sonnenuntergang, und das Auto lud am teuren Nachmittag statt in der günstigen Nacht.
- **In günstigen Stunden hält der Plan den Akku für die teuren zurück** — die billige Nachtlast lief sonst mit Verlust über den Akku, der dafür vorher geladen wurde.
- **Ohne PV-Prognose wird kein Plan mehr ausgeführt, ein veralteter Plan verfällt nach einer Stunde, und eine geänderte Vorgabe plant sofort neu** — vorher galt fehlende Sonne als „keine Sonne“ und der alte Plan lief bis zu 15 min weiter.
- **Die Verbrauchsprognose zählt SEAs eigene Lasten nicht mehr mit** — ein gestriger Heizstab-Lauf am Mittag ließ den Plan heute weniger Überschuss erwarten.
- **Dynamischer Tarif: eine verstummte Preis-Entität gilt nach einer Stunde als unbekannt** — vorher galt ihr letzter Preis unbegrenzt weiter, z. B. ein negativer.
- **Planung rechnet mit der gemessenen nutzbaren Batteriekapazität** — sobald genug Lade-/Entladeabschnitte vorliegen (statt der eingetragenen); die Status-Seite sagt, mit welcher Kapazität gerechnet wird.
- **Börsentarif ohne Preis-Entität: der Planer sieht die Stundenpreise** — vorher plante er mit einem einzigen Preis für den ganzen Tag; ein Börsenpreis gilt außerdem nur noch für seine Stunde statt nach einem Abruffehler unbegrenzt.

### Batterie

- **Fällt eine Hälfte des Batterie-Sollwertpaars aus, wird die andere nicht mehr jede Runde mitgeschrieben.**
- **Netzladen nach Preis-Schwelle mit Riegel und „Halten“** — einmal bis zum Netzlade-Ziel, danach versorgt das günstige Netz das Haus und die Batterie bleibt voll (vorher 126 Richtungswechsel in einer Nacht); unter Autarkie hält auch ein übernommener Plan nicht.
- **Eine Batterie, die schon zeigt, was SEA verlangt, friert die Regelung nicht mehr ein; Lade- und Entlade-Sollwert gehen gemeinsam an die Batterie** — statt alle 10–20 s versetzt (800 → rund 100 enge Zugriffe am Tag).
- **Ohne Ladestand-Messwert entlädt SEA die Batterie nicht unter die Reserve** — vorher deckte sie das Haus bis 0 %.
- **Netzlade-Ziel begrenzt nur das Laden aus dem Netz** — mit Sonnenstrom lädt die Batterie bis voll (vorher hörte sie auch bei Sonne am Netzlade-Ziel auf, der Rest wurde eingespeist).
- **Eine Batterie, die wieder antwortet, gilt nicht mehr als „folgt nicht“** — die Markierung blieb nach einer stillen Phase stehen.
- **Mehrere Batteriebänke decken das Haus und halten den Bezugs-Deckel gemeinsam** — mit einer zuständigen Bank stand die zweite ungenutzt daneben (2 kWh/h Bezug, Deckel um 1,5 kW überschritten).
- **Der Sättigungs-Deckel der Batterie sinkt nicht mehr mit SEAs eigenen Absenkungen** — nach Wolke oder Nacht lud sie nur 150 W je 5 min nach (Morgen: 2,2 kWh Einspeisung statt 0,2).
- **Ein Planschritt bricht das Nachladen auf die Entlade-Untergrenze nicht mehr ab, und ein langsam meldender Netzzähler gilt nicht als eingefroren.**
- **Stoppt die Batterie nahe voll von selbst, friert die Regelung nicht mehr ein** — nach 5 min Schweigen gilt ihr letzter Wert, bei Netzbezug wird auch im Halten abgeworfen (Wolke: 12 statt rund 800 Wh Bezug).
- **Eine gesättigte Batterie über dem Heizstab gibt den Überschuss wirklich weiter** — ihr Deckel liegt beim Gemessenen statt 150 W darüber (bis 1,1 kWh/h Einspeisung); mehr Leistung wird alle 5 min schrittweise angeboten statt den Heizstab minutenlang zu verdrängen.
- **Auch die geplante und die Schwellen-Entladung decken das ladende Auto nicht mehr** — bisher ließ nur die Netzbezug-Deckung das Auto aus.
- **Geplantes und Tarif-Netzladen kommt bei „Batterie deckt Netzbezug“ wieder durch** — die Deckung entlud stattdessen die Batterie, die laden sollte.
- **Eine Reserve wird in einem Zug nachgeladen statt in vielen kurzen Ladestößen** — Nachladen beginnt 2 % unter der Reserve und läuft bis zu ihr.
- **Die Notstrom-Reserve gilt auch, wenn nur Tarif oder eigene Regeln laufen** — vorher konnte eine Tarif-Entladung oder eine Regel die Batterie unter die Reserve fahren.
- **Bei längerem Schreibintervall der Batterie reagieren Abbau und Deckung genauso schnell** — bei 30 s dauerte ein Wolken- oder Lastwechsel dreimal so lange und kostete entsprechend mehr Netzstrom.
- **Die Batterie deckt auch kleine Grundlasten** — unter 200 W Netzbezug blieb sie nachts stehen; eine laufende Deckung hört erst unter 50 W auf. Dabei behoben: die Regel „PV deckt das Haus“ sah die PV-Leistung nie.
- **Ziel „Autarkie maximieren“ lädt die Batterie nie im günstigen Tarif aus dem Netz** — auch nicht über die Netzlade-Schwelle (nur die Notstrom-Reserve wird nachgeladen); das automatische Umstellen misst den Gewinn dann in kWh statt in Euro. Hilfe, Strategie-Info und Dokumentation sagen es.
- **Tarif-Schwellen: „Entladen ab X ct“ deckt nur noch das Haus, „Netzladen bis Y ct“ kauft nicht, was die Sonne bringt** — vorher entlud die Batterie mit voller Leistung ins Netz und lud nachts auf 100 %, auch wenn es sich nach Verlusten nicht lohnte.
- **Eine ruhende Batterie friert die Regelung nicht mehr ein** — meldet sie unverändert 0 W, galt ihr Wert nach 5 Minuten als veraltet; morgens starteten dann weder Akku noch Heizstab und die PV ging ins Netz.
- **Tarif-Laden und -Entladen der Batterie wirkt auch bei ausgeschaltetem PV-Überschuss**; mehrere Batterien teilen sich die geplante Hausdeckung, statt sich gegenseitig aufzuschaukeln.
- **Ein alter Lade- oder Entlade-Sollwert bleibt nicht mehr stehen** — z. B. in „Manuell“ lud die Batterie mit dem Mittagswert abends aus dem Netz; SEA nimmt nicht mehr beanspruchte Sollwerte auf 0 zurück.
- **Mehrere Batterien: die Hausdeckung nutzt die Batterie mit „Netzbezug decken“** und wechselt zur nächsten, wenn eine an ihrer Untergrenze ist; Batterien im Automatik-Modus bekommen keine Befehle mehr.
- **Batteriepflege lädt zuerst mit Sonne** — am Pflegetag wird die Ladegrenze aufgehoben; aus dem Netz geladen wird erst ab 15 Uhr und nicht in teuren Stunden, statt ab Mitternacht mit voller Leistung.
- **Geplante Entladung deckt das Haus statt mit voller Leistung einzuspeisen** — im Automatik-Modus lief ein Entlade-Abschnitt mit maximaler Leistung; die Tarif-Zwangsentladung bleibt unverändert.
- **Mehrere Batterien: jede wird nach ihrer eigenen Leistung geregelt** — vorher rechnete jede Bank mit der Summe aller Bänke; das konnte beide auf volle Ladeleistung treiben und Netzstrom ziehen.

### Bezugs- & Einspeise-Deckel

- **Fristen unter einem Bezugs-Deckel mit Zeitfenster rechnen mit dem niedrigsten Deckel bis zur Frist** — vorher fehlten ab Fensterbeginn bis zu 17,6 kWh.
- **Unter dem Bezugs-Deckel startet ein nicht unterbrechbares Programm nur, wenn die Batterie den Deckel die ganze Laufzeit halten kann** — sonst Warnung; ohne eingetragene Kapazität bleibt es bei der Leistungsprüfung.
- **Der Einspeise-Deckel hält auch, wenn die Batterie nahe voll drosselt und nach Wolken** — gezählt wird, was die Batterie wirklich nimmt; die PV-Begrenzung öffnet schrittweise entlang der Erzeugung (über einen Tag 14–41 statt 460–530 Wh über dem Deckel, ein Zehntel der Schreibvorgänge).
- **Eine fällige Last, die der Bezugs-Deckel nicht anlaufen lässt, blockiert das Abschalten anderer Lasten nicht mehr** — eine Pumpe lief sonst stundenlang aus dem Netz weiter.
- **Netzladen der Batterie bleibt unter dem Bezugs-Deckel** — es lädt nur, was darunter passt; das Hin und Her zwischen Laden und Entladen ist weg.
- **Der Bezugs-Deckel ist jetzt eine harte Grenze** — reicht die Batterie nicht, drosselt SEA Wallbox und Heizstab oder schaltet sie nicht ein; Fristen planen mit der Leistung unter dem Deckel. Ist eine Frist nur mit Überschreiten zu halten, gewinnt der Deckel und SEA warnt (auch per Ansage).
- **Einspeise-Limit wirkt auch in „Manuell“ und bei ausgeschaltetem PV-Überschuss.**
- **Einspeise-Limit hält, statt zu pendeln** — die Batterie lädt die aktuelle Leistung plus den Überschuss über dem Limit; die PV-Abregelung öffnet schrittweise statt schlagartig.

### Maschinen, Auto & Wärme

- **Planer und Ausführung rechnen den Rest einer pausierten Maschine gleich; eine alte Sicherung verbirgt keinen offenen Wiederherstellungs-Hinweis.**
- **Eine unterbrechbare Maschine lässt sich nach dem Start wieder pausieren** — ihr Rest wird neu eingeplant, nur durchlaufende Programme behalten den festen Rest-Lauf.
- **Lade-Buttons nur an Wallboxen, die SEA schalten kann; eine alte Zeile mit Text-Preis leert keine Analyse mehr.**
- **Die Steckdosen-Fernbedienung schaltet nur noch verschiebbare Maschinen**; eine Liste statt eines Objekts beim Gerätespeichern gibt eine Fehlermeldung statt eines Serverfehlers.
- **Der Teil-Sonnen-Start einer Maschine schaut bis zum spätesten Start voraus** — eine Wäsche für morgen Mittag startete heute mit 65 % Sonne, weil morgen jenseits der 16 h lag.
- **Eine Wallbox mit Mindeststrom taktet nicht mehr** — mindestens 3 min Laufzeit und 2 min Pause, kein Hochdrehen während das Auto anläuft, SEAs eigener Anlauf gilt nicht als Störung; Netzbezug wird nicht mehr als Überschuss an Batterie und Heizstab verteilt.
- **Das Ladefenster des Plans lädt das Auto nur bis zum Mindest-Ladestand aus dem Netz, auch an einer nur schaltbaren Wallbox** — ein Sonnenfenster erzwingt nichts, „Assistiert“ braucht die Netz-Erlaubnis.
- **Eine Fertig-Zeit hinter dem Planungshorizont startet die Maschine nicht mehr sofort aus dem Netz** — eingeplant wird nur ein Fenster, das wirklich etwas bringt; sonst startet die Maschine bei Sonne oder spätestens zur Frist.
- **Ein Heizstab unter voller Batterie nimmt bei langsamem Batterie-Schreibintervall wieder den ganzen Überschuss** — er blieb rund 20 % darunter, der Rest ging ins Netz.
- **Ein Sonnen-Ladefenster zwingt das Auto bei Wolken nicht mehr ans Netz** — dort entscheidet der Überschuss; volle Leistung erst ab dem spätesten Start.
- **Ein Heizstab im günstigen Tarif-Fenster läuft wieder durch** — die Leerlauf-Freigabe setzte ihn zwischen zwei Tarif-Entscheidungen auf 0; Regel-Sollwerte bleiben stehen.
- **Ein wegen der Sonne geplantes WP-Vorheizfenster hält die Anhebung nicht mehr ohne Sonne** — bei zu sonniger Prognose lief sie sonst aus Akku und Netz.
- **In „Assistiert“ lädt ein übernommener Plan das Auto nur mit Netzlade-Erlaubnis aus dem Netz** — wie in der Hilfe beschrieben.
- **Eine übergebene Maschine startet bei Teil-Sonne, wenn bis zur Frist nichts Besseres kommt** — ab etwa 60 % Sonne im sonnigsten Fenster statt später ganz aus dem Netz.
- **Das Auto lädt nicht mehr aus der Hausbatterie, und der Ladeplan wählt sein Fenster nach Kosten** — ohne Batterie-Unterstützung deckt die Batterie nur das Haus; ein sonniges Planfenster lädt ab Minimum mit Überschuss obendrauf, volle Leistung erst ab dem spätesten Start.
- **Heizstab und Wallbox behalten ihren Sollwert nicht mehr, wenn die Überschuss-Regelung aus ist** — SEA nimmt seinen eigenen Wert einmal zurück, einen von Hand gesetzten nicht.
- **Eine an SEA übergebene Maschine läuft in jeder Kontroll-Stufe** — in „Manuell“ oder bei ausgeschaltetem PV-Überschuss wurde „verschoben“ angesagt, gestartet aber nie.
- **Ein Verbraucher, der nichts abnimmt, blockiert die nachrangigen nicht mehr** — ein volles, angestecktes Auto, ein abgeschalteter Heizstab oder eine fast volle Batterie bekamen weiter Leistung zugeteilt, während der Überschuss ins Netz ging.
- **Heizstab-Stufen schalten mit Hysterese** und zählen die Tagesenergie aus der gemessenen Leistung; eigene Regeln sehen in der Simulation den Preis der simulierten Stunde.
- **Maschinen: „nicht vor“ lässt sich wieder einstellen** — die Uhrzeit wurde als „fertig bis“ gespeichert.
- **SG-Ready pendelt nicht mehr und kehrt in den Normalbetrieb zurück** — ein Zustand gilt mindestens 10 Minuten, die eigene Leistung der Wärmepumpe zählt mit, und ohne aktive Strategie bleiben die Relais nicht auf Sperre oder Zwang stehen.
- **Maschine ohne gelerntes Profil wird rechtzeitig fertig** — der späteste Start rechnet mit der längsten bekannten Programmdauer (sonst 2 h) statt zur Fertig-Zeit zu starten.
- **SG-Ready-Sperre nur noch in echten Spitzenstunden und nie bei PV-Überschuss** — bei HT/NT war die Wärmepumpe den ganzen Hochtarif-Tag gesperrt.
- **Rücknahme von WP-Anhebung und Absenkung kommt sicher an** — endete sie in den ersten 5 Minuten oder scheiterte der Schreibbefehl, blieb der Sollwert angehoben.
- **Fertig-Zeiten stimmen auch in der Nacht der Zeitumstellung** — „fertig bis 07:00“ wurde dort zu 08:00 oder 06:00.
- **Tarifsteuerung lässt am Gerät gestartete Maschinen in Ruhe** — sie schaltete einen solchen Lauf in teuren Stunden ab und meldete danach fälschlich „verschoben“.
- **Maschine: kein erzwungener Sofort-Start mehr, wenn die Frist erst morgen ist** — „fertig bis 07:00“ um 08:00 übergeben startete die Maschine sofort statt am nächsten Morgen.
- **Wallbox: „Sofort laden“ und fällige Mindest-Ladung mit voller Leistung** — vorher mit Minimalstrom; „Netz erlaubt“ ist jetzt eine Untergrenze, der PV-Überschuss darf mehr laden.
- **Absenkung überschreibt eine Hand-Einstellung nicht mehr** — SEA setzt die Temperatur nur noch beim Gehen, Heimkommen oder Vorheizen, statt alle zwei Minuten auf den Komfortwert zurück.
- **Keine falsche „verschoben“-Meldung mehr nach dem Ende eines Auftrags** — endete ein Auftrag, während SEA die Steckdose pausiert hatte, und kam das Wiedereinschalten nicht binnen 90 s an, wurde die Maschine erneut übernommen.

### Handeingriffe & Kontroll-Stufen

- **Die „Rückgängig“-Sperre bis Mitternacht hält bei Geräte-Einstellungen; nur echte Vorgaben heben sie auf** — eine geänderte Fertig-Zeit erreicht auch einen schon übergebenen Auftrag; `{}` an die Fahrzeug-Schnittstelle löscht keine Fahrzeuge mehr.
- **„Heizstab voll an“ von Hand zählt als Handeingriff** — das Hochstellen auf das Geräte-Maximum wurde bisher übergangen.
- **Eine Stelle für „was SEA welchem Gerät gesagt hat“** — Bezugs-Deckel sieht laufende Lasten und alle Heizstufen, Tarif-Heizstab wird freigegeben, ELWA heizt in „Manuell“ nicht weiter, Handeingriff an Tarif-Geräten wird erkannt.
- **„Automatisch“ stellt Handänderungen an Reihenfolge, Teilnahme oder Lade-Vorrang nicht mehr sofort zurück** — sie gelten wie eine übernommene Variante bis Mitternacht.
- **Ein laufender Handeingriff übersteht einen Neustart** — SEA schaltete das Gerät danach sofort zurück.
- **Handeingriffe werden auch an Stufen-Heizstäben und an Lasten mit Batterie-Unterstützung erkannt.**
- **„Rückgängig“ stellt jetzt genau zurück, was die automatische Anpassung geändert hat** — auch Auto, Wärmepumpe, Heizstab und Lade-Vorrang; nur einmal; Meldungen verdrängen den Knopf nicht mehr und verlängern die Mindestpause nicht; eine geänderte Vorgabe hebt die Sperre auf.
- **Handeingriffe an geregelten Lasten werden jetzt erkannt** — gegen SEAs eigene Werte der letzten Minute statt gegen den Zeitpunkt des letzten Schreibens; nur ein Hochsetzen zählt; kein Fehlalarm bei selbst endenden Programmen; Wallbox-Knöpfe gelten immer.
- **Handeingriffe an Heizstab, Schaltlasten oder Wallbox-Ladestrom haben eine Stunde Vorrang** — SEA schaltet ein von Hand eingeschaltetes Gerät nicht mehr sofort zurück und meldet den Eingriff.
- **Eine automatische Anpassung lässt sich mit „Rückgängig“ zurücknehmen und bleibt es bis Mitternacht** — auch eine selbst übernommene Variante stellt SEA heute nicht mehr um.

### Messwerte, Home Assistant & Robustheit

- **Simulationen und Planbau rechnen auf einem eingefrorenen Schnappschuss der Anlage** — sie brachen sonst gelegentlich ab, wenn sich Einstellungen gerade änderten.
- **Ohne Netzwert startet ein fälliger Verbraucher trotzdem** (Frist, Tarif-/Planfenster, übergebene Maschine) — das Abschalten der Überschuss-Lasten verhinderte seit beta.171 auch fällige Starts.
- **Getrennte Netzsensoren (Bezug/Einspeisung) frieren die Regelung nicht mehr ein** — der ruhende Bezugs-Sensor galt beim Einspeisen als veraltet.
- **Fehlt der Netz- oder Batteriewert länger als eine Minute, schaltet SEA seine eigenen Überschuss-Verbraucher ab** — vorher liefen Heizstab und Batterieladung aus dem Netz weiter; Hilfe: Absenkung „bei Abwesenheit“ statt „nach Zeitplan“.
- **Ein Lesefehler in der Verlaufs-Datenbank lässt keinen offenen Cursor zurück.**
- **Beim Beenden wird der Regel-Zustand gespeichert** — sonst gingen bis zu 5 Minuten (Energiezähler, Sperren, Plan) verloren.
- **Der Regelzyklus wartet nicht mehr auf den Planbau** — der Plan wird im Hintergrund gebaut und übernommen, sobald er fertig ist; der Wärmepumpen-Wirkungsgrad wird dafür vorab gelesen (kein Abbruch bei gleichzeitiger Einstellungsänderung).
- **Weniger Last je HA-Ereignis und kein endloses Warten auf die HA-Begrüßung** — die Liste der beobachteten Entitäten wird zwischengespeichert, der Verbindungsaufbau ist begrenzt.
- **Langsam meldende Batteriesensoren bremsen die Regelung nicht mehr** — ist der Messwert älter als der letzte Sollwert, rechnet SEA mit dem Sollwert, bis ein neuer Wert kommt.
- **Ein eingefrorener Netzwert lässt die Batterie nicht mehr ins Netz entladen** — antwortet der Netzwert nicht mehr auf die eigene Entladung, gilt er als unbekannt.
- **Prognose bremst die Regelung nicht mehr** — die Verbrauchsprognose rechnet außerhalb der Ereignisschleife, die Genauigkeitsprüfung nur noch für die Anzeige.
- **Nach einem Neuverbinden mit Home Assistant stimmen die Live-Werte sofort** — z. B. galt ein in der Zwischenzeit abgestecktes Auto bis zur nächsten Änderung als angesteckt.
- **Ein ausgefallener Netz- oder Batteriezähler wird als „unbekannt“ aufgezeichnet, nicht als 0 W** — sonst entstand eine negative Hauslast in Prognose und Tageswerten.
- **Entscheidungs-Verlauf schreibt nur bei echten Änderungen** — eine wechselnde Leistungsangabe im Grund schrieb jeden Takt eine Zeile.
- **Sprachansagen laufen neben der Regelung** — eine hängende Ansage hält die Regelung nicht mehr auf.
- **Verbindung zu Home Assistant stabiler** — eine ruhige Verbindung wurde nach rund 80 s grundlos getrennt; scheitert der Erstabruf, verbindet SEA neu, statt ohne Zustandsmeldungen weiterzulaufen.
- **Ausgefallener Netz- oder Batteriezähler: SEA regelt nicht auf einen erfundenen Wert** — vorher hielt die Signal-Glättung den letzten Wert; die Batterie konnte so ins Netz entladen. Jetzt halten die Lasten, die Batterie deckt nicht.
- **Weniger Schreiblast auf der SD-Karte** — eine laufende Maschine schrieb ihren Fortschritt alle 10 s in die Einstellungen und jeden Recorder-Takt in die Datenbank; alte Einstellungs-Stände werden jetzt mit der Aufbewahrungsfrist aufgeräumt.
- **Eigene Regeln setzen bei einem nicht verfügbaren Sensor aus** — vorher galt sein Wert als 0, sodass z. B. „Speicher < 40 → Heizstab an“ bei einem ausgefallenen Sensor schaltete.
- **Ein Text statt einer Zahl bei „max. Starts“ legt die Regelung nicht mehr still** — z. B. „3.0“ aus einem Backup ließ jeden Regelzyklus scheitern; der Wert wird jetzt gelesen und beim Einspielen bereinigt.

### Analysen & Verlauf

- **Vergleichsbericht: wer zum laufenden Zeitraum zurückwechselt, bekommt danach keinen anderen mehr nachgeschoben**; „days: Infinity“ führt nicht mehr zu einem Serverfehler.
- **Lange Verlaufszeiträume mitteln nach Zeit statt nach Messpunkten** — eine Minute Heizstab pro Stunde erschien vorher als 1000 W statt 50 W.
- **Der Entscheidungs-Export hält die Regelung nicht mehr an** — lange Zeiträume werden im Hintergrund aufbereitet (90 Tage: 2 s Stillstand → unter 0,1 s).
- **Prognose-Check vergleicht Gleiches: „erreicht“ zählt nur die eingeplanten Maschinen und die Warmwasser-Anhebung** — Auto auf Sonne und Direktstarts sagt der Plan nie voraus; ältere Tage ohne getrennten Anteil entfallen.
- **Der Verlauf über Woche/Monat/Jahr lädt die Gerätehistorie ausgedünnt und außerhalb der Regelung** — vorher Punkt für Punkt, auf dem Pi sekundenlang.
- **Analysen › Investition zeigt immer das Ergebnis des gewählten Zeitraums** — ein während einer laufenden Rechnung gewählter Zeitraum wurde verworfen; ein Startfehler wird gemeldet.
- **Lange Analysen (Jahr) halten die Regelung nicht mehr an** — sie geben alle paar tausend Zeilen ab (7 s → 0,03 s Stillstand); die kompakten Zeilen laufen wieder schnell durch.
- **Die Analysen brauchen rund ein Viertel des Speichers** — die Rohdaten liegen kompakt statt als Zeilen-Objekte im Speicher (90 Tage: 20 statt 91 MB je Anfrage).
- **Analysen: Energiebilanz rechnet Kosten über denselben Zeitraum wie die kWh**; fehlen nachts die Börsenpreise, wird der Tag später gespeichert statt dauerhaft mit Ersatzpreisen.
- **Analysen: Ersparnis ist überall positiv** — die Investitionstabelle zeigte sie als negatives Δ; „keine Verlaufsdaten“ beim CSV-Export kommt als Hinweis statt als Dialog.
- **Verlauf: „Mein Tarif“ folgt in der Zukunft der Preisprognose** — vorher lief die Linie flach weiter; Ausblick und Planer lesen Viertelstundenpreise jetzt genauso.
- **Analysen: ein vergangener Zeitraum zählt nicht mehr den Folgetag mit** — beim Zurückblättern kam der Tag danach aus den gespeicherten Tageswerten dazu.
- **Verlauf: Prognosen in der Farbe ihrer Messreihe** — gestrichelt, ohne eigenen Legenden-Eintrag; nur eine Prognose ohne passende Messreihe behält Farbe und Eintrag.
- **Analysen: unverständlicher Gutschrift-Hinweis unter den Vergleichsszenarien entfernt** — die Gutschriften bleiben in „Ohne Steuerung“ eingerechnet.

### Einstellungen, Sicherung & Schnittstelle

- **Eine spätere Einstellungs-Wiederherstellung wird nicht mehr durch eine alte Quittierung verborgen.**
- **Nach beschädigten Einstellungen keine leere Tagessicherung mehr, und der Hinweis bleibt bis zum Quittieren** — Sicherungen werden ganz oder gar nicht geschrieben.
- **Aufbewahrung „0“ heißt wieder „Standard“** — seit beta.120 wurde daraus 1 Tag, und die nächtliche Bereinigung löschte den Verlauf bis auf den letzten Tag.
- **Nach einem Ladefehler speichert die Einrichtung nichts** — das Speichern des ganzen Formulars hätte sonst Sprachausgabe und Signal-Sync überschrieben.
- **Aus dem Backup wiederhergestellte Einstellungen werden sofort gespeichert** — ein Neustart davor lief still mit Werkseinstellungen.
- **Verbraucher-Einstellungen lehnen „unendlich“ ab** — ein solcher Wert machte die Einstellungen für den Browser unlesbar.
- **Die Web-Schnittstelle weist ungültige Eingaben ab** — kein JSON-Objekt, NaN/Unendlich oder eine unbekannte Wallbox ergeben eine klare Fehlermeldung statt Absturz oder gespeichertem Unsinn.
- **Eine beschädigte Einstellungsdatei wird beiseitegelegt und das neueste Backup geladen** — vorher liefen still die Werkseinstellungen und überschrieben die Datei; Hinweis auf „Heute“.
- **Kleinere Datenkorrekturen** — ein leeres NT-Fenster gilt überall als „kein NT“; Zeilen ohne Preis werden mit dem Tarif ihrer Uhrzeit bewertet; Tage der Zeitumstellung haben 23/25 Stunden; alte Rohdaten werden bis Mitternacht gelöscht; der Börsenpreis-Speicher wächst nicht mehr; ein geleertes Datenbank-Feld fällt nicht mehr auf /data zurück.
- **Tarif aus dem Energy-Dashboard wird einmalig übernommen**, solange der Tarif noch auf den Werksvorgaben steht; der Hinweis erscheint nur dann.
- **Daten robuster** — ein fehlerhaftes Backup kann SEA nicht mehr in eine Endlos-Neuverbindung bringen; der Ausblick startet eine leere Batterie bei 0 % statt 50 %; ein Tippfehler im Jahr der Preisgrafik blockiert den Server nicht mehr; Aufzeichnungslücken werden in den Tages-Simulationen nicht mehr mit den letzten Werten gefüllt.
- **Ohne Lizenzschlüssel öffnet die App weiter** — statt einer Sperrseite, die auch das Eingabefeld für den Schlüssel verbarg; „Heute“ meldet, dass SEA nicht steuert.
- **Backup und Einstellungsdatei werden auf Typen geprüft** — z. B. ein Preis „30,5“ als Text ließ alle Analysen scheitern; Werte werden jetzt umgewandelt oder fallen auf die Vorgabe zurück.
- **Ein eingespieltes Backup behält die Standardwerte** — was ein älteres Backup nicht enthielt (z. B. der ganze Tarif), fehlte bis zum Neustart; das abgeschaffte Ziel „Eigenverbrauch“ wird auch beim Einspielen auf „Kosten“ gesetzt.

### Oberfläche, Hilfe & Texte

- **Begriffe vereinheitlicht (Bezugs-Deckel, HA-Energie-Dashboard), totes Gerätefeld entfernt, ARCHITEKTUR zum Maschinen-Auftrag aktualisiert.**
- **Preis-Schwellen erklärt, wie sie wirken** — Netzladen-Schwelle ist ein Höchstpreis (geladen wird nur, wenn es sich lohnt), Entladen deckt nur das Haus (Entscheidung).
- **Hilfe: Beim Bezugs-Deckel darf die Batterie auch dem ladenden Auto helfen**, besonders bei einer nur schaltbaren Wallbox (Entscheidung).
- **Hilfe zu „Autarkie“ nennt auch das Nachladen der Entlade-Untergrenze** (Entscheidung: bleibt so).
- **Kleinigkeiten in der Oberfläche** — „50 %“ mit Leerzeichen, Vorlaufzeit mit Komma, deutsches Schlusszeichen, „–“ statt „ W“ bei leerem Wert, Regel-ID sicher im Klick-Handler.
- **Die Karte „Fahrzeuge“ steht neben „Komponenten“ statt darin.**
- **„Plan übernehmen“ und „Sofort laden“ melden, warum sie nicht gingen** — vorher kam keine Rückmeldung.
- **Hinweis zu „Automatisch“ nennt auch die Schwelle unter Autarkie (0,3 kWh)**; veraltete Code-Beschreibungen und ARCHITEKTUR §8.7 angeglichen.
- **Einheitliche Begriffe für Ladestände** — „Ladestand“ statt „SoC“ in Gründen und Verlauf, beim Fahrzeug „Mindest-“ und „Höchst-Ladestand“, bei der Batterie „Netzlade-Ziel“ und „Ladegrenze“; Verweise korrigiert.
- **Server-Texte und Ansagen mit Dezimalkomma** — Hinweise, Gründe auf „Aktuell“ und Maschinen-Ansagen sagten „1.5 kWh“.
- **Die Entitäten-Auswahl hebt die anderen Entitäten desselben Geräts nach oben, und die Lizenz-Meldung bleibt stehen** — der Hinweis wurde nie gelesen bzw. die Meldung sofort gelöscht.
- **Hilfe und Texte vereinheitlicht** — Pflichten-Liste überall gleich, übergebene Maschinen und Assistiert-Plan richtig beschrieben, „Bezugs-/Einspeise-Deckel“, „Batteriekapazität“ und „HA-Energie-Dashboard“ durchgängig, Klarname in der Testansage.
- **Texte aus Home Assistant werden in der Oberfläche überall maskiert, Zahlen deutsch formatiert** — Zustände, Einheiten, Diagnosewerte; „Verlaufs-Datenbank“ statt „History-DB“.
- **Die Sprachansage eines Vorschlags endet ihren Satz wieder mit Punkt** — der Satzpunkt wurde mit zum Komma.
- **UI-Texte bereinigt** — Tarif-Status mit Komma und „ct“, Batteriepflege nur noch an einer Stelle, Fehler-Meldungen 6 s sichtbar, „Hinweis ausblenden“ meldet Fehler, Verweise auf Vorgaben und „Plan für heute“ korrigiert, kaputter Satz repariert.
- **Hilfe: Temperatur-Absenkung und übergebene Maschinen-Aufträge laufen auch in „Manuell“** — als angeordnete Pflichten aufgeführt.
- **Tarif-Laden und eigene Regeln zeigen ihre Strategie an, Plan-Netzladen heißt „Netzladen (Plan)“** — und die Plan-Änderungsmeldung verspricht keinen „günstigeren“ Plan mehr, den SEA nicht verglichen hat.
- **Oberfläche: letzte Review-Punkte** — der Haken „Prognose von Home Assistant“ springt nicht mehr zurück; die Flussanzeige meldet Einspeisung statt „Netzbezug 0 W“; Rückfrage vor dem Entfernen von Thermostaten und Zeitfenstern; Tarif-Speichern meldet sich unten wie alles andere; einheitliche Strategienamen, unpersönliche Ansprache und weniger Fachbegriffe (z. B. „Zustand“ statt SoH).
- **„Netzbezug decken“ und die Tarif-Teilnahme werden am Gerät eingestellt** — die Strategiekarten zeigen sie nur noch an (mit Zahnrad zum Gerät); Batterie und Fahrzeug haben keine doppelten Felder mehr.
- **Begriffe und Verweise** — „Reserve“ nur noch für die Notstrom-Reserve, „Kontroll-Stufe“ statt „Autonomie“, Karte „Geräte und Auto“, Hinweise nennen die echte Betriebsart und den richtigen Ort; Knöpfe einheitlich groß geschrieben.
- **Handy: Ziel und Kontroll-Stufe werden nicht mehr abgeschnitten**; „Neu planen“, „Alternativen prüfen“ und „Beheben“ melden Fehler, statt sie zu verschlucken.
- **Eingaben gehen beim Speichern nicht mehr verloren** — Einrichtung und Tarife überschreiben das Feld nicht, in dem gerade getippt wird; schnelles Umschalten des Zeitraums in Verlauf und Analysen zeigt nie eine verspätete alte Antwort.
- **Heute: der Eigenverbrauch-Balken zeigt wieder den Anteil** — er zeigte nach der Begriffs-Vereinheitlichung die kWh-Zahl als Prozent (z. B. 4 %).
- **Status: eine Batteriekapazität statt zwei** — die Karte zeigt die nachts gemessene Kapazität, mit der die Planung rechnet, statt daneben eine Live-Schätzung über ein anderes Zeitfenster (10,8 vs. 11,0 kWh).
- **Strategiefarben verwechseln sich nicht mehr mit Gerätefarben** — z. B. war „Dyn. Tarif“ genau das Auto-Blau und „WP-Anhebung“ fast das Batterie-Orange.
- **Notstrom-Reserve und Lade-Frist des Autos werden nur noch unter Vorgaben eingestellt** — Batterie- und Fahrzeugkarte zeigen den Wert mit Link dorthin.
- **„Stromkosten heute“ heißt jetzt „Stromkosten nächste 16 h“** — die Kacheln sind eine Vorausschau, abends schon mit dem nächsten Morgen.
- **Texte aufgeräumt** — Verweise auf umbenannte Seiten und Schalter stimmen wieder, Fachbegriffe (Sankey, Baselines, operativ, Knoten/Kinder) sind durch Alltagssprache ersetzt, lange Hilfen gekürzt; Personen und Ansage-Geräte erscheinen mit Namen statt Entitäts-ID.
- **Status: keine roten Entitäts-Zähler mehr in den Kartentiteln**, und „PV-Anlage (PV-Anlage)“ heißt nur noch „PV-Anlage“.
- **Ein Wort je Sache** — überall „Ladestand“ statt SoC/Ladezustand, „Notstrom-Reserve“ (gesamt) und „Entlade-Untergrenze“ (je Batterie), „Batteriepflege“, „Autarkie“ und „Eigenverbrauch“.
- **Eigene Regeln stehen in ihrer Strategiekarte** — nicht gespeicherte Änderungen gehen beim Speichern anderer Einstellungen nicht mehr verloren, und vor dem Verlassen der Seite kommt eine Warnung.
- **Hinweis-Knöpfe wie „Netzstrom erlauben“ funktionieren wieder** — auch bei Titeln mit Anführungszeichen oder Apostroph.
- **Offenes Geräte-Popup: Scrollen blättert die Seite darunter nicht mehr um**; die wirkungslose Zeile „Experten-Einstellungen: sichtbar“ ist entfernt.
- **„gespeichert“ erscheint nur noch, wenn der Server das Speichern bestätigt** — sonst steht „Nicht gespeichert“ mit Grund da; auch Schalter und Fahrzeuge melden sich jetzt einheitlich unten.
- **Rückfrage vor dem Entfernen** von Geräten, Heizkreisen, Fahrzeugen, Absenk-Gruppen und Regeln.
- **Klarere Knöpfe** — „Auftrag zurücknehmen“ heißt jetzt „ohne SEA einschalten“ (es schaltet die Steckdose ein), „Freigeben“ heißt jetzt „Übernahme aufheben“.
- **Ausgeblendete Hinweise bleiben ausgeblendet** — Hinweise wie „Kostet gerade Geld“ oder „Netz-Messung unplausibel“ kamen nach dem Neuladen zurück; sie bleiben jetzt 14 Tage weg.
- **Flussdiagramm: fehlender Messwert als „–“ statt „0 W“** — liefert der Netz- oder Batteriesensor nichts, zeigen Netz, Batterie und Haus einen Strich und die Statuszeile „Messwert fehlt“.
- **Zahnrad an einer Strategie öffnet das Gerät sichtbar** — der Abschnitt „Komponenten“ wird mit aufgeklappt und die Seite scrollt erst nach dem Laden zum Gerät.
- **Nach einem Update keine veralteten Styles mehr** — die Dateien der Oberfläche werden am Inhalt erkannt; vorher öffnete sich z. B. die Strategie-Info links unten.
- **Vorgaben: Maschinen-Einstellungen rechtsbündig** — „fertig bis/nicht vor“, Uhrzeit und „an SEA übergeben“ sitzen wie die übrigen Vorgaben am rechten Rand, auch wenn sie umbrechen.
- **Oberfläche: Farben und wiederkehrende Abstände an einer Stelle** — Ansichten nutzen gemeinsame Farbwerte und Klassen statt eigener Werte; sichtbar bleibt alles gleich.
- **Zahlen überall mit Dezimalkomma** — Preis-Tooltip im Plan, Tarif-Übersicht, Ladestände, Autarkie, Wirkungsgrad und rund 40 weitere Stellen zeigten noch „23.5 ct/kWh“ oder „null %“.
- **Gerätenamen mit „&“ oder „<“ werden überall richtig angezeigt** — Vorgaben, Einrichtung, Verlaufs-Legende und Flussdiagramm setzten Namen noch roh ins HTML.

### Intern

- **Tages-Testbank:** ganze Tage mit realistischen Sensoren (Takt, Versatz, nur bei Änderung, Rauschen), sonnen-Batterie und my-PV-Heizstab; feste Regeln für jede Regel-Änderung.
- **Verwaiste Oberflächen-Helfer entfernt** (Strategie-Namen aus der alten Ablaufanzeige, Strategie-Abzeichen, Experten-Umschalter ohne Wirkung).
- **Toten Pfad „Maschine einplanen“ (/api/plan/queue) entfernt** — er wurde nicht mehr aufgerufen und hätte ein gelerntes Programmprofil verkürzt.
- **Aufgeräumt** — ungenutzte Analyse-Endpunkte und tote Anzeige-Funktionen entfernt, fehlendes Tag in der Lizenzkarte ergänzt.
- **Regel-Engine und Web-Schnittstelle in Themenmodule aufgeteilt** — Planer und Regler, Maschinen-Aufträge, Eingangsdaten, Plan-Seite und die Handler je Seitenbereich in eigenen Dateien; die gespeicherten Tages-Simulationen werden einmal neu gerechnet.
- **Altes Verbraucher-Modell entfernt** — die „verwalteten Verbraucher“ (nach Entität, ohne Editor) und acht ungenutzte Schnittstellen sind weg; die Verbraucher-Hierarchie zeigt nur noch eingerichtete Geräte statt aller gefundenen Schalter.
- **Store in Themenmodule aufgeteilt** — Einstellungen, Laufzustand, Preise, Live-Zustand, Einrichtung und Verlaufs-Datenbank in eigenen Dateien; ohne Änderung für die Bedienung.

## 0.11.0

### Plan & Regelung

- **Der Plan führt jetzt Batterie, verschiebbare Geräte und das Auto (nur im Automatik-Modus)** — statt myopisch aus dem Momentanwert zu entscheiden, gibt der vorausschauende Plan der bestehenden Regelung ihre Stellgröße vor: die Batterie ihren Modus (Netzladen / gezieltes Entladen / Überschuss folgen), ein verschiebbares Gerät sein geplantes Lauffenster, das Auto sein günstigstes Ladefenster (die Wallbox lädt dann darin, nötigenfalls aus dem Netz, bis zum Mindest-Ladestand vor der Abfahrt). Die reaktive Regelung selbst (Modulation, Bank-Aufteilung, Reserve, Schwellen, Schreibtakt, SoC-unbekannt-Schutz) bleibt unverändert; in „assistiert"/„manuell" entscheidet weiter die reaktive Regelung und der Plan ist nur ein Vorschlag.
- **Prognose und Plan rechnen jetzt mit allen steuerbaren Batterien** — bisher sah der Planer nur die erste; jetzt bildet er einen virtuellen Puffer aus allen von SEA gesteuerten Bänken (summierte Kapazität/Leistung, kapazitätsgewichteter Ladestand), und die Prognose-Simulation führt jede Bank einzeln (eine volle Bank lädt nicht weiter, während eine andere lädt). Eine Batterie im Automatikmodus (eigener „Automatik"-Schalter oder ganz ohne Stellgröße) wird von SEA nicht angesteuert und in der Prognose als selbstverwaltende Hintergrundlast geführt (deckt Überschuss/Defizit selbst), statt als untätig zu gelten; die Anhebe-Reserve der Solltemperatur berücksichtigt jetzt ebenfalls alle steuerbaren Bänke gemeinsam.
- **Assistierter Modus: Plan übernehmen** — statt bei jedem vorausschauenden Abweichen einzeln zuzustimmen, übernimmt man den Tagesplan einmal; er wird dann eingefroren ausgeführt. SEA plant weiter alle 15 min, meldet einen günstigeren Plan (einmalige Benachrichtigung) und bietet ihn zur Übernahme an; im Ausblick gibt es dafür „Plan übernehmen" / „Neuen Plan übernehmen" / „Freigeben". Im Automatik-Modus folgt SEA dem Plan still ohne Nachfragen.
- **„Eigenverbrauch" ist als Ziel entfallen** — es fällt bei normaler (niedriger) Einspeisevergütung ohnehin mit „Kosten" zusammen; es bleiben die zwei greifbaren Ziele **Kosten** und **Autarkie**.
- **Die Wärmepumpe wird jetzt kostenbasiert vorausgeplant** — der Planer legt das Vorheiz-Fenster ins *günstigste* Fenster nach gestaffelten Grenzkosten (PV-Überschuss zum Einspeisewert, Rest zum Netzpreis) geteilt durch den COP, und heizt nur vor, wenn das echtes On-Demand-Heizen aus dem Netz unterbietet. (Pro kWh Wärme dominiert die WP dank COP ohnehin den Heizstab; der Heizstab bleibt die reaktive, feinregelnde Ergänzung für kleinen Überschuss.)
- **Die Wärmepumpe in der Prognose berücksichtigt jetzt den echten Speicherzustand** — der Ausblick-Zeitraffer modelliert den Wärmespeicher der WP mit seiner tatsächlichen Starttemperatur (aus dem Verlauf) und heizt nur noch, solange Temperatur-Reserve zum angehobenen Ziel besteht. Ist der Speicher schon warm, erscheint keine „Wärme" mehr in der Spur, die es real nicht gibt.
- **Die WP-Anhebung wird nachts nicht mehr aus der Batterie gestartet** — die Option „Batterie darf die Wärmepumpe mittragen" hat den Boost auch ohne PV gestartet (rund um die Uhr), weil die Batterie-Unterstützung schon als Auslöser zählte — das zog den Akku leer, um nachts Wasser zu heizen. Jetzt wird die Batterie-Unterstützung nur bei tatsächlichem PV-Überschuss angerechnet (tagsüber, wenn sie eine wolkige Lücke überbrücken kann); nachts (PV = 0) startet der Boost so nicht mehr.
- **Kein 5-Stunden-Phantom mehr bei der Wärmepumpen-Anhebung im Ausblick** — lässt sich die Speichergröße der WP nicht aus der History schätzen (die WP-Leistung mischt Raumheizung und Warmwasser, das passt schlecht zusammen), bekam der simulierte Warmwasser-Speicher gar kein Modell und die Anhebung lief im Ausblick stundenlang durch (~20 kWh in den Tank). Jetzt fällt die Simulation auf einen Standard-Warmwasserspeicher (~200 L) zurück, sodass die Anhebung nach realistischer Aufheizzeit **sättigt** (Größenordnung 15 min) statt den ganzen Überschuss-Zeitraum zu belegen.
- **Der Planungshorizont ist auf 16 Stunden begrenzt** — darüber hinaus ist die Prognose zu unsicher; ein Fenster so weit voraus verschiebt sich ohnehin oder wird näher am Termin neu gesetzt. Ausblick, Planer, Zielprüfung und das Prognose-Diagramm schauen jetzt höchstens so weit.
- **Auto sofort laden / Laden beenden** — unter *Verhalten → Vorgaben & Grenzen* gibt es beim Fahrzeug jetzt Knöpfe: „Sofort laden" lädt umgehend (nötigenfalls aus dem Netz) bis zum Mindest-Ladestand — oder, wenn der schon erreicht ist, bis zum Maximal-Ladestand — und stoppt dann; „Laden beenden" hält das Laden an; „Automatik" gibt die Kontrolle wieder an SEA. Der Zielwert wird beim Drücken festgehalten.
- **Planer rechnet den Batterie-Ladestand mit Verlusten** — Fahrplan, „Füllt die Sonne den Speicher ohnehin?“, Zeitpunkt „voll“ und die Zeitleiste nutzen den gemessenen Wirkungsgrad, wie die Vorausschau; vorher plante der Planer eine verlustfreie Batterie.
- **Batterie-Wirkungsgrad wird gemessen und überall gleich verwendet** — SEA bestimmt den Gesamtwirkungsgrad Laden/Entladen aus vollständigen Zyklen der eigenen Batterie und zeigt ihn auf der Status-Seite an. Vorher rechneten fünf Stellen mit fünf Werten (81–100 %); die Simulation für Tagesplan und Vorausschau kannte gar keine Batterieverluste.
- **Kein Netzladen mehr bei unbekanntem Batterie-Ladestand** — meldete der SoC-Sensor nichts, las der Planer das als 0 % und plante in jeder günstigen Stunde volles Laden aus dem Netz, das in der Automatik auch ausgeführt wurde. Jetzt entfällt dann nur der Batterie-Fahrplan; die Batterie folgt dem Überschuss, Geräte werden weiter eingeplant.
- **Altes Ziel „Eigenverbrauch“ wird beim Laden auf „Kosten“ umgestellt** — das Backend plante bereits auf Kosten, die Oberfläche zeigte aber noch „Eigenverbrauch“ an.
- **Gespeichertes „unterbrechbar: leer“ gilt als „an“** — Regelung und Einrichtungs-Anzeige lasen den Wert verschieden; jetzt beide wie „nicht gesetzt“.
- **Vorausschau rechnet ohne eingetragenen COP mit 3,0 statt 2,5** — derselbe Wert wie die Analysen.

### Plan für heute & Ausblick

- **Plan-Begruendungen sprechen jetzt ueber die Zukunft** — die Balken im „Plan fuer heute" nutzten die Erklaertexte des Verlaufs und behaupteten damit ueber den kommenden Abend „Die Batterie hat den Netzbezug gedeckt". Ein Plan nennt eine Absicht, die auch scheitern kann: „Die Batterie soll den Netzbezug decken — so weit ihr Ladestand reicht."
- **Plan fuer heute: Geraete erscheinen nur, wenn sie laufen oder eingeplant sind** — eine Maschine, die niemand beladen hat, wurde im simulierten Tag irgendwann eingeschaltet und dadurch als geplanter Lauf gezeichnet. Gezeigt wird jetzt nur, was einen Auftrag hat (Direktstart oder Disposition).
- **Balken-Beschriftungen laufen nicht mehr ueber den Balken hinaus**; lange Geraetenamen werden gekuerzt, der volle Name steht im Tooltip. Die Batterie-Spur heisst jetzt „Batterieladung" bzw. „Batteriedeckung" statt „laedt"/„deckt".
- **Plan fuer heute: Hinweis unter der Legende entschlackt** — statt eines Absatzes ueber Speicher in grauer Karte steht dort nur noch „Klick auf einen Balken zeigt sein Warum.", als schlichte Zeile. „Block" heisst auch im Verlauf jetzt „Balken".
- **Abends verschwand die PV-Prognose, obwohl sie vorhanden war** — die Pruefung verlangte einen Prognosewert fuer mindestens die HAELFTE der naechsten 16 Stunden. Eine Sonnenprognose fuehrt aber nur die Stunden mit Sonne auf und laesst die Nacht weg; ab dem spaeten Nachmittag besteht der Horizont ueberwiegend aus Nacht, die Bedingung war also nicht mehr erfuellbar. SEA meldete dann 'Es fehlt eine verwertbare PV-Prognose' und forderte zur Einrichtung von etwas auf, das laengst eingerichtet war. Massgeblich ist jetzt, ob die Prognose ueberhaupt in den Horizont hineinreicht; fehlende Nachtstunden gelten als 'keine Sonne' (0 W), wie sie ohnehin schon weiterverarbeitet wurden. Eine veraltete Prognose wird weiterhin abgelehnt.
- **Plan fuer heute: Waschmaschine/Trockner nicht mehr als Tagesbalken** — im Ausblick hatte ein Schaltgeraet ueberhaupt nur dann ein Programmende, wenn ein Auftrag mit gelernter Laufzeit vorlag. Eine selbstbeendende Maschine wird von der Steuerung aber nie abgeschaltet (in Wirklichkeit faellt ihre Leistung von allein, im Modell nicht) - sie zog in der Vorausschau bis ueber Mitternacht weiter und wurde als durchgehender Balken gezeichnet, ihre Energie ging in die Prognosezahlen ein. Jedes Geraet hat jetzt ein Programmende: Restzeit des Auftrags, sonst gelerntes Profil, sonst zwei Stunden. Warmwasser bleibt ausgenommen, dort bestimmt das Speichermodell die Laufzeit.

### Schaltbare Maschinen & Aufträge

- **Schaltbare Maschinen: Steuerung kehrt den Auslöser um (Stufe 1)** — SEA verschiebt einen an der Maschine gestarteten Lauf nicht mehr automatisch. Ein Direktstart (Steckdose ein) wird nur noch **beobachtet** (läuft/Ende erkannt, für die Fertig-Meldung), SEA fasst den Schalter nicht an. Wer verschieben will, **schaltet die Steckdose aus** — SEA übernimmt dann die Maschine als gemanagten Auftrag (Frist verpflichtend) und disponiert im Fenster. Die Fertig-Meldung kommt in **jedem** Fall; Verschiebungs-/Start-Ansagen nur bei gemanagten Läufen. (Weitere Stufen: Einschalten im Fenster + Buttons als Steckdosen-Fernbedienung.)
- **Schaltbare Maschinen: Steckdose bleibt nach dem Lauf an, und die Buttons sind eine Steckdosen-Fernbedienung (Stufe 2+4)** — nach einem von SEA gesteuerten Durchlauf schaltet SEA die Steckdose wieder ein (Maschine ist direkt einsatzbereit). Die Buttons auf „Heute" und unter Vorgaben schalten jetzt die Steckdose: **an SEA übergeben** = aus (SEA übernimmt + verschiebt bis zur Fertig-Zeit), **sofort starten** = ein, **Auftrag zurücknehmen** = ein + Auftrag verwerfen. Ein laufender, direkt gestarteter Lauf kann so per Knopf noch an SEA übergeben werden.
- **Aufschiebbare Aktionen mit Sofort-Start direkt im „Plan für heute"** — je verschiebbarer Aktion (Waschmaschine, Trockner …) und je anwesendem Fahrzeug eine Karte mit Button: „jetzt starten" bzw. „sofort laden" (und „Auftrag zurücknehmen" / „Laden beenden"), ohne dafür in die Verhalten-Einstellungen wechseln zu müssen. Nutzt dieselben Backends wie die Vorgaben-Karte.
- **Keine Verschiebe-Meldung mehr fuer eine Maschine, die niemand beladen hat** — eine Steckdose, die kurz als „nicht verfuegbar" gemeldet wird oder beim Start von SEA schon aus war, galt als Uebergabe: SEA legte einen Auftrag an, sagte „verschoben" an und schaltete die Maschine im guenstigen Fenster ein. Als Uebergabe zaehlt jetzt nur ein tatsaechliches Ausschalten (vorher eingeschaltet gesehen, 90 Sekunden aus), eine Geste ergibt genau einen Auftrag, und die Schaltflaeche „an SEA uebergeben" wirkt weiterhin sofort.
- **Abgelaufener Auftrag hält keine Maschine mehr im Tagesplan** — Tagesplan und Vorausschau lasen die Auftragsliste ungefiltert, ein überfälliger Auftrag blieb dort stehen, bis ein neuer kam.

### Analysen & Einsparung

- **Neue Analyseart „Jahresübersicht" — wie deine Anlage tatsächlich lief** — unter *Verhalten → Analysen* fasst sie bis zu einem Jahr zusammen (Stromkosten und Autarkie je Tarifmodell), **summiert aus nachts vorberechneten Tagessimulationen** statt den ganzen Zeitraum neu zu rechnen — dadurch auch über lange Zeiträume schnell. SEA simuliert jeden abgeschlossenen Tag einmalig nachts (03:00) unter den damals aktiven Einstellungen und legt das Ergebnis kompakt ab (überlebt die Rohdaten-Aufbewahrung); der erste Aufruf holt fehlende Tage nach. Dieselben Tage werden je Tarifmodell (Fest, HT/NT) nur neu bepreist — dynamische Tarife sind hier noch nicht enthalten.
- **Die Jahresübersicht rechnet feste Investitionen übers Jahr durch** — der Nacht-Job simuliert jeden Tag zusätzlich mit **Batterie +50 %/+100 %**, **PV +50 %/+100 %** und **beidem zusammen (+100 %/+100 %)** und legt sie im Cache ab; die Karte zeigt darunter die Ersparnis je Option im Zeitraum und aufs Jahr hochgerechnet (unter deinem Tarif bewertet, ohne Anschaffungskosten) — über ein ganzes Jahr, aus dem Cache statt neu gerechnet.
- **Die Jahresübersicht zeigt bei dynamischem Tarif die echten dynamischen Kosten** — der Tages-Cache speichert jetzt auch die tatsächlich aufgezeichneten Preise, sodass die Spalte „Dynamisch" die realen Kosten deines Börsentarifs summiert (statt zu fehlen), neben den Vergleichswerten für Fest und HT/NT.
- **Dynamische (Börsen-)Tarife verschieben jetzt auch in der Simulation** — bisher wurde ein dynamischer Tarif in Analyse/Ausblick nur nachbepreist, aber die simulierte Regelung reagierte nicht darauf (der Sim-Klon hatte kein Preissignal). Jetzt bekommt die Simulation die Preisreihe pro Schritt (aufgezeichnete bzw. Prognose-/Börsenpreise), sodass die echte Regelung im Zeitraffer in die günstigen Fenster verschiebt — Rückblick, Investitions-Analyse, Jahresübersicht und Ausblick rechnen dynamische Tarife damit verhaltensecht statt als Untergrenze.
- **Die Analyse-Seite ist auf drei Karten mit einem gemeinsamen Zeitraum zusammengeführt** — *Einsparung* (gegen eine Vergleichs-Baseline), *Tarifvergleich* (Kosten & Autarkie je Tarifmodell) und *Investition* (Batterie/PV-Stufen) teilen sich jetzt denselben Zeitraum-Selektor (Tag/Woche/Monat/Jahr); Tarifvergleich und Investition kommen aus dem Tages-Cache. Die alten Analysearten „Rückblick" (Einstellungs-Vergleich) und „Vorschau" (die 24-h-Vorschau gibt es weiter als Ausblick-Seite) sowie die separate „Investition"-Analyse entfallen.
- **Die Analyse-Seite hat einen gemeinsamen Zeitraum-Selektor (wie Verläufe) und die Einsparung ist eine Baseline-Tabelle** — oben eine Zeitraum-Karte (Tag/Woche/Monat/Jahr = rollend rückwärts, „bis jetzt" = datumsgenau bis heute/diese Woche/…, ◀ ▶ blättert ganze Zeiträume, dazu die effektive Datumsspanne) — derselbe Code wie auf der Verläufe-Seite. „Einsparung durch Optimierung" zeigt jetzt **alle drei Baselines als Tabelle** (Kosten + Ersparnis vs. Ist, Info-Knopf je Zeile) statt eines Auswahlmenüs; Tarifvergleich und Investition teilen sich denselben Zeitraum. Im Tarifvergleich zeigt die Zeile deines **eigenen** Tarifs die realen Ist-Kosten (markiert), die anderen sind Vergleichsrechnungen.
- **Drei klar benannte Einsparungs-Baselines** — der Vergleich der Einsparung lässt sich jetzt gegen **Ohne Anlage** (weder PV noch Speicher → Gesamtwert der Anlage), **Ohne Speicher** (PV, kein Speicher → Wert von Speicher+Steuerung) oder neu **Ohne Steuerung** (PV + dein Speicher, aber dumm im Eigenverbrauch → isoliert den Wert der SEA-Steuerung allein) rechnen.
- **Der Tarifvergleich passt jetzt zu den Ist-Kosten und zeigt immer alle Tarifmodelle** — statt einer Re-Simulation (die auf der reinen Grundlast rechnete und zu niedrige Kosten zeigte) wird jetzt der **tatsächlich aufgezeichnete Netzbezug** unter jedem Tarifmodell neu bewertet. Die Zeile deines **eigenen** Tarifs zeigt die realen Ist-Kosten (markiert), die übrigen Modelle sind Vergleichsrechnungen — und werden **immer** angeboten (auch ohne eigenen HT/NT- oder dynamischen Vertrag). HT/NT und dynamisch nutzen deinen Speicher zur Arbitrage (laden wenn günstig, entladen wenn teuer), dynamisch verschiebt zusätzlich verschiebbare Geräte ins günstigste Tagesfenster; ohne echte Börsen-Historie dient ein Tag/Nacht/Spitzen-Modell als Näherung. Modelliert mit deiner echten Batterieleistung.
- **Tag- und Wochen-Werte der Einsparung/Tarifvergleiche stimmen jetzt überein** — die Gegenrechnungs-Batterie („Ohne Steuerung" und die Tarifmodelle) startet am Fensteranfang mit dem **tatsächlich aufgezeichneten Ladestand** statt leer. Vorher startete jedes Fenster mit leerem Akku, sodass Einzeltage den dummen Speicher jeden Morgen künstlich bestraften — die Summe der 7 Tage widersprach dem Wochenwert. Jetzt beginnt jedes Fenster (Tag/Woche/Monat) beim realen Füllstand.
- **Die Vergleichsszenarien rechnen jetzt mit realistischem Wirkungsgrad und denselben Batteriegrenzen wie die echte Anlage** — Umrichter 90 % je Richtung (81 % Roundtrip statt vorher zu optimistischen 90 %) und der konfigurierte Notreserve-SoC als Entlade-Boden gelten jetzt auch für „Ohne Steuerung" und die Tarifmodelle. Vorher war der dumme Speicher systematisch zu gut (verlustfrei, bis 0 % entladbar), was den Vorteil der Steuerung kleinrechnete.
- **„Ohne Steuerung" schreibt SEA jetzt eine Senken-Gutschrift gut** — Überschuss, den SEA bei vollem Speicher in Warmwasser (Heizstab/ELWA) statt in den Export lenkt, wird der Baseline als entgangene Einspeisung plus Wärmepumpen-Ersatzstrom (Preis/COP) angelastet. So wird dieser SEA-Nutzen sichtbar, den ein reiner Batterie-Vergleich verschluckt. Dafür wird die überschuss-gedeckte Senken-Leistung neu je Snapshot aufgezeichnet (wirkt nur für ab jetzt aufgezeichnete Zeiträume).
- **„Ohne Steuerung" schreibt jetzt auch eine Lastverschiebungs-Gutschrift gut** — Überschuss, den SEA in eine verschobene Last lenkt (Waschmaschine ins PV-Fenster, EV in die Sonnenstunden), wird der Baseline als entgangene Einspeisung plus Netzbezug zur natürlichen Zeit angelastet (Preis − Einspeisung). Zusammen mit der Senken-Gutschrift wird so SEAs Optimierung sichtbar, die ein reiner Batterie-Vergleich strukturell verschluckt (neu je Snapshot aufgezeichnet, wirkt ab jetzt).
- **Neue Karte „SEA-Einsparung aus Entscheidungen"** — was SEAs Eingriffe im Moment ihrer Ausführung eingespart haben, je Art (Speicher-Eigenverbrauch, Überschuss→Wärme, Lastverschiebung), mit dem echten Preis/PV des Augenblicks aus den aufgezeichneten Ist-Werten verbucht. Kein simulierter Batterie-Walk → stabil gegen Aufzeichnungslücken (die den rekonstruierten Baseline-Vergleich 30-fach schwanken ließen). Speicheranteil wirkt rückwirkend, Wärme/Verschiebung ab jetzt.
- **Prognose-Check: geplant vs. realisiert** — SEA schreibt beim Tagesplan die erwartete Einsparung mit (PV-eingeplante Aufgaben × Rate je Art, mit dem Preis des geplanten Fensters) und stellt sie rückblickend dem tatsächlich Erreichten (Ledger) gegenüber: „prognostiziert X, realisiert Y, Trefferquote Z %". Die Prognose beruhte auf der PV-Vorhersage — so wird ehrlich sichtbar, ob sie eingetreten ist. Buchung einmal je Tag (erste Festlegung zählt).
- **Der Prognose-Check bewertet jetzt auch den WW-Boost** — die Warmwasser-Anhebung (Wärmepumpe läuft früh auf Überschuss, um Wärme zu speichern) zählt als Zeit-Verschiebung von WP-Strom ins PV-Fenster (Preis − Einspeisung), zusätzlich zu den verschobenen Geräten. Alle Plan-Aktionen werden einheitlich als Verschiebung bewertet (der resistive COP-Fall bleibt der reaktiven ELWA-Senke im Ledger vorbehalten).
- **Der WW-Boost steht jetzt auch im realisierten Ledger** — die Warmwasser-Anhebung (Wärmepumpe läuft früh auf Überschuss) wird je Snapshot als überschuss-gedeckte WP-Leistung aufgezeichnet und als eigene Zeile „Warmwasser-Anhebung" (Preis − Einspeisung) in „SEA-Einsparung aus Entscheidungen" gebucht — symmetrisch zum Prognose-Check. Zählt nur bei aktivem Boost, je Wärmepumpe einmal.
- **Analyse zeigt kleine Beträge Cent-genau** — Ist-Kosten, Baseline-Kosten und Tarifvergleich runden erst ab 100 EUR auf ganze Euro; darunter (Tages-/Wochenkosten) auf Cent. Ein 0,63-EUR-Tag erschien vorher als '1 EUR' und sah nach einer Diskrepanz zum Dashboard aus.
- **Naechtlich: Baselines und Tarifmodelle je Tag dauerhaft festschreiben** — diese Karten rechnen die Anlage nach (Batterie-Walk mit Begrenzung an Kapazitaet, Reserve und Wechselrichterleistung) und sind daher aus einer aufgeraeumten oder verdichteten Historie NICHT rekonstruierbar: gemessen an einem echten 6-Tage-Export liegt der Wert 'Ohne Steuerung' bei Stundenaufloesung 31 % und bei Tagesaufloesung 400 % daneben. Der Nachtlauf berechnet sie jetzt je abgeschlossenem Tag bei voller Aufloesung und legt sie in der neuen Tabelle day_metrics ab, die das Aufraeumen ueberlebt. Erster Schreibvorgang gilt (ein spaeterer Lauf ueber geloeschte Rohdaten kann einen guten Wert nicht verschlechtern). Abrufbar ueber /api/day-metrics; vermerkt wird auch, ob die dynamische Zeile aus echten Boersenpreisen stammt.
- **Analysen greifen auf die festgeschriebenen Tageswerte zurueck** — fehlen fuer einen Tag im Zeitraum die Rohdaten (aufgeraeumt oder spaeter verdichtet), ergaenzen Baselines, Tarifvergleich und Journal ihn aus day_metrics statt ihn stillschweigend wegzulassen. Tage mit Rohdaten werden dabei nie doppelt gezaehlt; die Autarkie wird aus den summierten Energien neu berechnet statt Prozentwerte zu mitteln. Die Energiebilanz nennt, wie viele Tage aus dem Speicher kamen.
- **Investition: Hinweis, solange die Hochrechnung auf einer Jahreszeit beruht** — die Spalte „hochgerechnet" rechnet Ersparnis durch Tage mal 365; mit erst wenigen Monaten Aufzeichnung ist das eine Jahreszeit und kein Jahr, was mehr PV und einen groesseren Speicher zu gut aussehen laesst. Unter 330 aufgezeichneten Tagen steht das jetzt als Warnung an der Karte.
- **Investitionsrechnung: eine größere Batterie wird nicht mehr nebenbei „regelbar“** — ohne eingetragene Batterieleistung rechnete die Variante mit geregelten 3,3 kW × Faktor, die Basis mit ungeregelter Batterie; der Unterschied ging fälschlich auf die Investition. Eine Annahme für unbekannte Batterieleistung in allen Rechnungen.
- **Analysen: eine Differenz von null erscheint nicht mehr als Ersparnis** — „−0,00 €“ (grün) wird zu „0,00 €“ (neutral); ein fehlender Tarifbetrag steht als „–“ statt „0,00 €“.
- **Lange Auswertungen rechnen nicht mehr endlos** — der Zwischenspeicher der Tages-Simulationen wurde bisher bei JEDER Code-Änderung verworfen, auch bei einer bloß umformulierten Erklärung; die nächste Monats- oder Jahresauswertung rechnete dann bis zu 400 Tage neu, während jemand wartete. Der Fingerabdruck beachtet jetzt nur noch das Verhalten, eine Auswertung füllt nur noch den gewählten Zeitraum und höchstens 25 Sekunden lang, nennt die noch offenen Tage und überlässt den Rest dem nächtlichen Lauf.
- **Analysen: ganze Kalendereinheiten heissen jetzt beim Namen** — ein voller Monat steht als „Januar 2026", ein volles Jahr als „2026" statt als Datumsbereich. Rollende Fenster („bis jetzt") bleiben ein Bereich, denn sie ueberschreiten die Grenze bewusst.
- **Analysen: Zeitraum-Angabe nennt nur noch dann zwei Daten, wenn der Zeitraum wirklich ueber die Datumsgrenze geht** — ein einzelner Kalendertag stand als „09.08.2026 – 09.08.2026" da. Jetzt: „heute" fuer den laufenden Tag, sonst das blosse Datum; ein Bereich nur bei mehreren Tagen oder beim rollenden 24-Stunden-Fenster.
- **Zeitraum-Auswahl in Verlauf und Analysen bedeutet jetzt dasselbe** — Tag/Woche/Monat/Jahr sind auf beiden Seiten datumsgenau, „bis jetzt" rollt den gewaehlten Umfang rueckwaerts bis zum aktuellen Moment. Bisher war es in den Analysen genau umgekehrt, derselbe Knopf lieferte also verschiedene Zeitraeume. Doku angepasst.
- **Baseline-Erklaerungen ueberarbeitet** — klarer gegliedert, und die Senken-Rechnung war falsch beschrieben: Der Baseline wird der Waermepumpen-Ersatzstrom ABZUEGLICH der Einspeiseverguetung angelastet (Preis/COP − Einspeisung), nicht beides addiert.
- **Analysen: Energiebilanz steht jetzt oben**, direkt unter der Zeitauswahl; die Zeile „Messpunkte" entfaellt.

### Fluss, Verlauf & Status

- **Mehrere Batterien werden einzeln angezeigt** — sind mehrere Speicher konfiguriert, hängt im Flussdiagramm jede Bank als aufklappbares Kind unter einem gemeinsamen Batterie-Knoten, dessen SoC jetzt **kapazitätsgewichtet** ist (eine kleine Bank bei 20 % neben einer großen bei 80 % ergibt nicht mehr „50 %"); das Sankey-Diagramm zeigt eigene Lade-/Entlade-Flüsse je Bank und die „Aktuell"-Karte den SoC jeder Batterie getrennt.
- **Mehrere Batterie-Bänke fächern jetzt nebeneinander auf** — am Desktop hängt die letzte Bank genau unter dem „Batterie"-Knoten, die weiteren stufen nach links; so verlässt jede Bank-Flusslinie den Knoten in eigenem Winkel und ist unterscheidbar (statt alle senkrecht übereinander). Zudem beginnt die erste Bank tiefer, damit die SoC-Zeile des Batterie-Knotens selbst frei steht; am Handy bleibt der senkrechte Stapel.
- **Mehrere PV-Anlagen lassen sich im Flussdiagramm aufklappen** — sind mehrere PV-Anlagen konfiguriert, wird der „PV"-Knoten mit „+" zum Elternknoten: jede Anlage erscheint als Kind mit eigener Leistung, am Desktop horizontal aufgefächert (letzte genau unter dem Knoten, weitere nach links) — mit nur einer Beschriftungszeile, da eine PV-Anlage keinen Ladestand hat. Der „Haus"-Knoten rückt dabei automatisch so weit nach unten, dass die Anlagenreihe darüber Platz hat.
- **Ausgeklappte Kind-Knoten im Flussdiagramm überlappen nicht mehr** — der Zeilenabstand richtet sich jetzt nach der zweiten Beschriftungszeile (dem Ladestand), sodass die „SoC …"-Zeile einer Batterie-Bank bzw. eines Autos nicht mehr in den Kreis des nächsten Kindes läuft (sichtbar bei zwei Speichern oder zwei Fahrzeugen).
- **Fluss/Sankey: ein Elternknoten wird nie kleiner als seine Kinder gezeigt** — Geraetemeter kommen asynchron; ein Kind, das gerade hochgefahren ist (ELWA auf 2,8 kW), konnte hoeher als sein Eltern-Meter (Heizung 901 W) lesen und den Elternknoten kleiner als sein eigenes Kind zeichnen. Der Elternknoten wird jetzt auf mindestens die Summe seiner Kinder geklammert; die Netz-Bilanz bleibt korrekt (der Bezug ist eine frisch gemessene Quelle, der Rest klammert bei 0).
- **Fluss-Darstellung auf dem Telefon als kompakter Stern** — PV über dem Haus, Netz links, Batterie rechts davon, die Verbraucher in zwei Spalten darunter; aufgeklappte PV-Anlagen und Speicher schieben nur das nach unten, was unter ihnen liegt. Die Web-Ansicht bleibt unverändert.
- **Die Verlaufsseite zeigt jetzt die prognostizierten Ladestände und Speichertemperaturen** — neben den aufgezeichneten Kurven laufen gestrichelt die Vorausschau für Batterie- und Auto-Ladestand sowie für Warmwasser- und Wärmepumpen-Speicher weiter, sodass „reicht der Ladestand?" bzw. „wird das Wasser warm genug?" direkt an der Linie ablesbar ist (aus derselben Ausblick-Simulation, die auch den Plan erzeugt).
- **Verlauf: Strategie-Streifen liegt wieder unter der richtigen Uhrzeit** — der Streifen hatte eine breitere linke Spalte fuer die Namen als das Diagramm darueber und war dadurch gegen dessen Zeitachse verschoben; ein Balken erschien bis zu rund anderthalb Stunden zu spaet (die angezeigte Uhrzeit war korrekt, die Position nicht). Beide nutzen jetzt dieselbe Achse, die Spurnamen stehen ueber ihrer Spur und werden nicht mehr abgeschnitten.
- **Fahrzeug-Ladestand wird live wieder aktuell angezeigt** — Fahrzeuge liegen in den Einstellungen und nicht in der Komponenten-Konfiguration, deshalb fehlten ihre Entitaeten in der Liste der beobachteten Entitaeten. Ihre Zustandsaenderungen wurden verworfen, und jeder Live-Zugriff fiel auf den HA-Schnappschuss zurueck, der nur beim Verbinden geholt wird. Der Verlauf stimmte deshalb, waehrend Heute (Diagramm und Kachel 'Aktuell') und Vorgaben den Ladestand seit dem App-Start eingefroren zeigten.
- **Jede Batterie-Karte auf der Status-Seite zeigt jetzt ihren geschätzten SoH / die nutzbare Kapazität** — aus den aufgezeichneten Lade-/Entlade-Energien und dem SoC-Hub je Batterie (neue Per-Batterie-Aufzeichnung), Median über saubere Segmente, im Verhältnis zur eingestellten Nennkapazität.

### Meldungen & Durchsagen

- **Durchsagen kommen jetzt, wenn das Ereignis eintritt** — sie wurden erst beim Abruf durch die geoeffnete App ausgesprochen, sammelten sich bei geschlossener App an und kamen dann alle auf einmal. Der Agent spricht sie jetzt selbst aus; was laenger als 30 Minuten gewartet hat, entfaellt statt verspaetet nachgereicht zu werden, und bei Rueckstau gewinnen die NEUESTEN Meldungen statt der aeltesten.
- **„Heute" zeigt nur noch Meldungen von heute** — Anpassungen und Geraete-Meldungen (z. B. „Durchlauf beendet") wurden nach Anzahl gehalten, nicht nach Alter, und standen deshalb auch am naechsten Morgen noch da. Die Ein-Stunden-Sperre der Automatik sieht weiterhin die vollstaendige Liste, sonst waere eine Umstellung um 23:40 Uhr um 00:10 Uhr wieder freigegeben.
- **Nachts keine Benachrichtigungen** — proaktive Ansagen/Push-Meldungen (Plan geändert, Gerät gestartet, Vorschlag) bleiben zwischen 22:00 und 07:00 stumm; sie stehen weiter unter „Heute". Ein manueller Sprachtest funktioniert weiterhin.
- **Planänderungen mehr als 4 Stunden in der Zukunft lösen keine Meldung mehr aus** — der assistierte Modus meldet einen geänderten Plan nur noch, wenn sich in den nächsten 4 Stunden etwas ändert; weiter entfernte Fenster verschieben sich ohnehin oder werden näher am Termin neu gesetzt.

### Oberfläche

- **Menue neu geordnet und umbenannt** — Reihenfolge jetzt Heute, Vorgaben (frueher „Verhalten"), Verlauf, Status, Analysen, Einrichtung, Dokumentation (frueher „Handbuch"); eigene monochrome Icons fuer Dokumentation und Vorgaben (Klemmbrett statt Blitz).
- **Kopfzeile wie im Smart Configurator** — das rote Band ist in beiden Ansichten 70 Pixel hoch (vorher 68 breit / 52 schmal), und der Titel im schmalen Zustand steht im selben Grau (#c8c8c8) statt in Weiß.
- **Eine Farbe je Gerät in allen Ansichten** — die Batterie ist überall orange (ihr Ladestand petrol), Wärme rot, das Auto blau; jedes andere Gerät hat in Fluss-Bild, Tagesplan und Verlauf dieselbe Farbe. Vorher hatte die Batterie drei Farben, und vier Paletten vergaben Batterie-Orange oder PV-Gelb auch an Waschmaschinen.
- **Einheitliche Zahlenformate in der ganzen Oberfläche** — Dezimalkomma, Tausenderpunkt, echtes Minus und „–“ für fehlende Werte überall (vorher u. a. „-1.3 kW“ neben „9,1 kWh“, fehlende Beträge als „0,00 €“ oder „+0,00 €“).
- **Einheitliche Hinweiskästen und Status-Plaketten** — eine Farbe je Bedeutung (Fehler, Achtung, Hinweis, erledigt; aktiv, verfügbar, nicht verfügbar …); vorher u. a. drei Orangetöne für „Achtung“ und „nicht verfügbar“ je nach Seite grau oder beige.
- **Kartenränder wieder in den früheren Farben** — Rot für Fehler, Orange für Warnungen, Gold für „Plan geändert“.
- **Jedes Ziel hat überall denselben Namen** — „Kosten minimieren“ / „Autarkie maximieren“ auch im Hinweis nach einer automatischen Anpassung (dort stand bisher „Möglichst wenig Geld ausgeben“).
- **Gerätenamen und Fehlertexte werden vollständig maskiert** — ein „<“ in einem Home-Assistant-Namen oder in einer Fehlermeldung wurde als HTML gelesen und verschwand oder veränderte die Seite.
- **Keine Anlagen-Interna mehr in den Geraetetexten** — auf „Aktuell" stand hinter der Entladung eine Klammer mit Rohwerten („[geregelt (grid=50 own=1039 cap=0)]"). Dort steht jetzt nur noch, welche Regel greift: „Entladung 1070 W, geregelt". Die Rohwerte bleiben erhalten, sie gehen ins Diagnose-Protokoll.
- **Einrichtung: richtiges Symbol** in der Seitenueberschrift (Werkzeug wie im Menue statt Sonne).

### Dokumentation

- **Neu: eingebettete Dokumentation** — eine verstaendliche Anleitung direkt in der App (Seitenleiste -> Dokumentation, neben dem Menue eingebettet statt in neuem Tab) mit Inhaltsverzeichnis, Querverweisen und Diagrammen: was SEA macht, Einrichtung Schritt fuer Schritt, Planung/Prognose/Simulation/Analysen und die Bedienung der schaltbaren Maschinen. Sachlicher Stil im Layout der Habitron-Dokumentation, mit wenig Fachbegriffen; ohne redundante Kopfzeile (App-Header + Titel genuegen).
- **Dokumentation: Strategien, Prioritaeten und Steuerungsstufen erklaert** — was die einzelnen Strategien tun, wie die Prioritaetenliste Ueberschuss und Abschaltung regelt und wie der Planer je Stufe damit umgeht (Automatisch folgt dem laufend neu gerechneten Plan, Assistiert nur einem bestaetigten, Regelbasiert keinem; Pflichten laufen immer).
- **Dokumentation: geschaltete und geregelte Verbraucher** — neues Kapitel zur Unterscheidung (Waschmaschine/Waeschetrockner geschaltet, Wallbox/Batterie geregelt) samt Startprinzip grosser geschalteter Verbraucher: Einschalten erst, wenn PV-Ueberschuss plus Batterie-Unterstuetzung die volle Leistung decken, Budgetvergabe nach Prioritaet, Notstrom-Reserve als Untergrenze.
- **Rand-Navigation auch auf der Doku-Seite** — „ueber den Rand scrollen wechselt die Seite" greift jetzt auch auf der eingebetteten Dokumentation (das isolierte iframe fing die Scroll-Geste vorher ab; oben/unten anstossen blaettert nun zur Nachbar-Seite).
- **Dokumentation nachgezogen** — Kapitel „Fehlerbehebung / FAQ" entfaellt (12 Kapitel); zwei Punkte daraus sind erhalten geblieben: warum die Analysen andere Kosten zeigen als die Vorausschau auf „Heute" (jetzt in Kap. 11) und dass SEA allen Nutzern offensteht, nicht nur Administratoren (Kap. 2). Neu beschrieben: Haushaltsgeraete erscheinen im Plan nur, wenn sie laufen oder eingeplant sind, und die Begruendungen dort sind als Absicht formuliert; die naechtlich dauerhaft festgeschriebenen Tagesergebnisse und der Rueckgriff darauf, wenn Rohdaten fehlen.

### Intern

- **Interne Aufräumarbeiten (Review B/C)** — Gerätekonfiguration, Schlüssel und Ersatzwerte an je einer Stelle; Auswertungen, Ereignisse und der frühere Advisor in eigenen Modulen; ohne Änderung für die Bedienung.
- **Simulationen schreiben nicht mehr ins Protokoll** — sie fahren die echte Regelung, deshalb standen erfundene Batterie-Warnungen und Gerätemeldungen im Add-on-Log und verdeckten die wirklichen Ereignisse.
- **JS/CSS werden mit Versions-Query ausgeliefert (Cache-Busting)** — die Asset-URLs in index.html tragen jetzt `?v=<Version>`, sodass Cache-Schichten, die `no-cache` ignorieren (HA-Ingress, mobiler Webview), nach einem Update kein altes Bundle mehr ausliefern können. Löst, dass ein Handy die neue Oberfläche zeigt und ein anderes die alte.

## 0.10.10

- **Die „Jetzt"-Zeile im Tagesplan zeigt die tatsächlich laufende Strategie** (dieselbe wie in der „Aktuell"-Karte) statt der eventuell veralteten Prognose-Öffnung — kein „Batterie deckt Netzbezug" mehr, während gerade massiv PV-Überschuss eingespeist wird.
- **„Plan für heute" beginnt jetzt konsequent bei „jetzt"** — die Grafik und die Liste „Geplante Fenster" blenden den bereits vergangenen Teil der (bis zu 15 min alten) Prognose aus, sodass beide dieselben, noch anstehenden Fenster zeigen; bereits beendete Fenster verschwinden aus der Liste.
- **Die Energiefluss-Karte hat den Fluss/Sankey-Umschalter jetzt oben rechts in der Überschrift** und darunter eine eigene Statuszeile „PV-Überschuss: xx kW" bzw. „Netzbezug: yy kW" — vorher überlappten sich Umschalter und Wert auf dem Handy.
- **Das „Jetzt"-Briefing nennt die aktuelle Strategie beim Namen** (z. B. „Batteriedeckung") statt der rohen Aktion „deckt" — und sagt „seit HH:MM" für einen bereits gemessenen Beginn statt „voraussichtlich ab", wenn die Zeit nicht mehr in der Zukunft liegt; die doppelte Zeile entfällt.
- **Die Ausblick-Grafik ist am Desktop jetzt zeitlich gestreckt und horizontal scrollbar** — über die Bildlaufleiste oder Umschalt+Mausrad; das normale (senkrechte) Mausrad scrollt weiter die Seite. Die Streckung wirkt nur waagerecht (Höhe/Y-Achse unverändert), und die seitliche Scroll-Position bleibt beim 5-Sekunden-Neuaufbau erhalten.
- **Die Ende-Erkennung verschiebbarer Geräte greift erst unter 1/4 der Start-Schwelle** (statt 1/2) — so kann der Start-Schwellwert sicher über den Standby der Maschine gelegt werden, ohne dass Spül-/Weichphasen (die knapp unter der halben Schwelle liegen) fälschlich als „fertig" gelesen werden; der angezeigte Ende-Text und die berechnete Leistung passen sich automatisch an.
- **Die Auftrags-Ereignisse verschiebbarer Geräte erscheinen jetzt im CSV-Export** — Start erkannt/übernommen, verschoben, läuft und beendet (mit Zeitstempel/Grund) stehen in der Sektion „Steuer-Entscheidungen", nicht mehr nur in den Benachrichtigungen.
- **Die Strategiespur im Ausblick zeigt jetzt die echte operative Strategie** — abgeleitet aus demselben Code wie die Strategieseite (nicht mehr aus einer eigenen Heuristik), dadurch lückenlos, überlappungsfrei und deckungsgleich mit „Aktuell"; der ELWA-Heizbetrieb erscheint korrekt unter „PV-Überschuss" statt fälschlich neben „Eigenverbrauch".
- **Strategie-Namen und -Farben kommen aus einer einzigen Quelle** — Ausblick, Verlauf-Streifen, „Aktuell"-Karte und Strategiekarten greifen auf dieselbe Tabelle zu, sodass eine Strategie überall gleich heißt und gefärbt ist.
- **Bei Festtarif verstummt die Tarif-Lastverschiebung** — SEA regelt, plant und warnt tarifgetrieben nur noch, wenn die Strategie aktiviert ist **und** ein echter Preisunterschied besteht; die 236 irreführenden „Tarif-Netzladen — kein günstiges Fenster"-Meldungen bei Festtarif entfallen.
- **Der CSV-Export enthält jetzt auch die Steuer-Entscheidungen** — Gründe und Schaltungen (z. B. „Steckdose → AN — Deadline") mit Zeitstempel, passend zum gewählten Zeitraum, als eigene Sektion neben den Messwerten.
- **Verschiebbare Verbraucher haben im Ausblick eine eigene „Geräte"-Spur** — Waschmaschine & Co. getrennt von Wärme (ELWA/WP), je Gerät ein eigener Blauton und ein Tooltip; sie erscheinen nur noch für ihre geplante, gelernte Dauer statt als Dauerlast über den ganzen Tag.

## 0.10.9

- **Meldungen sagen jetzt den Tag dazu, wenn eine Uhrzeit erst morgen gilt** — „Fertig bis morgen, 11:00" statt eines scheinbar schon vergangenen „Fertig bis 11:00"; nach Mitternacht aktualisiert sich der Hinweis von selbst auf die bloße Uhrzeit.

## 0.10.8

- **„Fertig bis" ist jetzt eine harte Grenze** — SEA legt das Waschfenster so, dass die Maschine spätestens zur genannten Zeit fertig ist; die Sonne darf es nur nach vorne ziehen, nie darüber hinaus. Reicht die Zeit nicht, sagt der Plan das ehrlich, statt heimlich zu überziehen.
- **SEA unterstellt jetzt das längste bisher gesehene Programm** einer Maschine — ein kurzer Waschgang überschreibt das gelernte Profil nicht mehr nach unten, damit die Planung eine lange Kochwäsche nicht zu optimistisch einplant.

## 0.10.7

- **Ein klarer Maschinenstart wird jetzt sofort übernommen** — läuft die Leistung auf ein Vielfaches der Schwelle, gilt der Start ohne Wartezeit; nur ein Wackler knapp über der Schwelle muss erst eine Minute halten, damit ein Standby-Zucken keinen Auftrag „0,0 kWh" mehr auslöst.
- **Das Programmende wird jetzt fünf statt drei Minuten abgewartet** — robuster, wenn die Erkennungsschwelle höher steht; am Ende bleibt die Steckdose an, SEA schließt nur den Auftrag und meldet ihn.

## 0.10.6

- **Das Frontend ist entflochten** — das CSS liegt jetzt in `app.css`, das JavaScript in neun thematischen Dateien unter `web/ui/`; `index.html` schrumpft von 5.393 auf 376 Zeilen. Kein Verhaltensunterschied: reine Umverteilung, byte-genau geprüft.

## 0.10.5

- **Die PV-Prognose-Quelle ist jetzt eine sichtbare Entscheidung** — eine Checkbox für die Prognose von Home Assistant statt eines leeren Feldes, dessen Leere die eigentliche Einstellung war.
- **Daneben steht, welche Quelle tatsächlich greift** und wie viele Prognosepunkte ankommen — fehlt die Prognose ganz, sagt SEA das, statt den Tag stillschweigend nicht vorauszuplanen.

## 0.10.4

- **Überall steht jetzt der Name, den Home Assistant anzeigt** — nicht mehr die Entity-ID; die ID steht im Tooltip, wenn du sie brauchst.
- **Hat ein Gerät schon eine Entität, stehen die übrigen Entitäten desselben Geräts beim nächsten Auswählen ganz oben** — der Energiezähler direkt nach dem Leistungssensor, ohne Suchen.
- **Entitäten werden überall mit demselben Stift-Knopf gewählt und geändert** — der letzte Text-Knopf bei den Thermostaten ist weg.
- **Der Einstellungs-Editor für Verbraucher, den man gar nicht öffnen konnte, ist entfernt** — samt zehn Feldern, die gespeichert, aber von nichts gelesen wurden.

## 0.10.3

- **SEA fragt jetzt, WANN die Sonne kommt, nicht nur wie viel** — bisher konnte eine günstige Nacht ausgelassen werden, weil die Sonne des Folgetags den Speicher rechnerisch füllt; die teure Abendspitze dazwischen wurde dann aus dem Netz bezahlt.
- **Der Prognose-Optimierer lädt die Batterie nicht mehr bei jeder noch so kleinen Preisspanne** — sie muss jetzt die Wandlungsverluste und den Zyklenverschleiß tragen, genau wie der Wächter es nachträglich schon immer nachgerechnet hat.
- **Ein Gerät, dem Sonnenstrom zu schade ist, kann trotzdem eine sehr günstige Netzstunde nutzen** — bisher entschied darüber eine einzige Bedingung.
- **Beim Freimachen von Leistung für ein wichtigeres Gerät zählt nur noch, was SEA wirklich abschalten kann** — ein geregelter Heizstab zählt jetzt mit, ein fremdes Fahrzeug an derselben Wallbox nicht mehr.
- **Bei langsam beschriebenen Aktoren bleibt der Rest des Überschusses für die nächste Last übrig** — bisher wurde der ganze Topf geleert, auch wenn die Batterie nur einen Teil davon nehmen konnte.
- **Der gespeicherte Strom wird danach bewertet, was er später einspart** — nicht danach, was er beim Laden gekostet hat.
- **Ein wiederhergestelltes Backup wird nicht mehr blind geglaubt** — negative Werte wie eine Mindestlaufzeit von −18 Minuten kamen bisher ungeprüft zurück und kehrten den Schutz um, den sie eigentlich bilden.
- **Beim Wiederherstellen werden Einstellungen für nicht mehr vorhandene Geräte entfernt.**
- **Die Wärmepumpen-Leistung wurde ohne Einheit gelesen** — meldet der Sensor in kW (deiner tut das), kam 2,8 statt 2800 an: jede Sollwert-Anhebung zählte als zusätzlicher Verdichterstart und endete zu früh.
- **Im Modus „Automatisch" prüft SEA jetzt wirklich alle 15 Minuten** — bisher nur, solange jemand die Oberfläche offen hatte.
- **„Notstrom-Reserve" aus nimmt nicht mehr die harten Lade-Grenzen mit** — die Reserve-Untergrenze und die SoC-Obergrenze gelten immer, abschaltbar ist nur das aktive Nachladen.
- **„Batterie deckt Netzbezug" schaltet den Bezugs-Deckel nicht mehr still ab** — wer beides konfiguriert, bekommt jetzt auch beides.
- **Eine Maschine ohne eingetragene Nennleistung startet nicht mehr bei fast jedem Überschuss** — SEA nimmt, was sie im letzten Durchlauf wirklich gezogen hat.
- **Gestufte Geräte halten jetzt auch eine Frist aus einem Auftrag ein** und laufen ohne Auftrag nicht mehr los.
- **Deine eigenen Regeln erscheinen als Strategie** — bisher war ausgerechnet das Selbstgeschriebene auf der Strategien-Seite unsichtbar.
- **Eine Regel und die Regelung sind sich jetzt einig, ob eine Entität an ist** — bei Steckern wie „plugged_in" widersprachen sie sich.
- **Uhrzeiten mit Sekunden („22:00:00") brechen die Regelung nicht mehr ab.**

## 0.10.1

- **„Geplante Fenster" und das Diagramm darüber zeigen jetzt dieselbe Rechnung** — bisher stammten sie aus zwei getrennten Vorausberechnungen und konnten sich widersprechen.
- **„Plan für heute" folgt einem Eingriff sofort** — bisher zeigte die Karte nach einer Änderung bis zu 15 Minuten lang noch den alten Tag; auch ein geänderter Tarif rechnet die Vorschau jetzt neu.
- **Neu je Gerät: „Wert je kWh"** — damit entscheidet SEA nicht nur, wer zuerst drankommt, sondern auch, ob sich eine Stunde für dieses Gerät überhaupt lohnt; leer lassen ändert nichts.
- **Ein Gerät, dem eine kWh weniger wert ist als die Einspeisevergütung, nimmt den Sonnenstrom nicht mehr** — die Energie verdient im Netz mehr; ein laufendes Gerät wird davon nicht unterbrochen.
- **Haben alle beteiligten Geräte einen Wert, entscheidet er die Reihenfolge** statt der eingetragenen Rangzahl; gemischt bleibt es bei deiner Liste.
- **Beim Aufklappen auf dem Handy wird nicht mehr zu viel Platz frei gelassen** — es waren 38 Pixel je Zeile zu viel.
- **Eine günstige Stunde gilt nicht mehr für alle Geräte gleich** — dieselbe Stunde kann fürs Warmwasser lohnen und fürs Auto zu teuer sein.
- **Fahrzeuge haben jetzt eine eigene Entität für die Ladeleistung** — hängen zwei Autos an einer Wallbox, wurde die Leistung bisher dem erstbesten zugeschrieben; der Gast lud, angezeigt wurde es beim eigenen Auto.
- **Alle angesteckten Fahrzeuge werden im Flussdiagramm gezeigt**, jedes mit eigenem Ladestand und eigener Leistung.
- **Ein Verbraucher, der einen anderen als Elternteil hat, lässt sich jetzt auch dann aufklappen, wenn er das einzige Kind ist** — bisher brauchte ein Knoten mindestens zwei Kinder, um ein „+" zu bekommen.
- **Auf dem Handy wird beim Aufklappen wieder der passende Platz freigemacht** — die nächste Zeile rutschte dem Fahrzeug bisher auf den Kreis.
- **„Sonnenstrom und günstige Stunden nutzen" nutzt die günstigen Stunden jetzt wirklich** — die zweite Hälfte der Einstellung blieb bisher wirkungslos, im Winter also die ganze Saison.
- **In einer günstigen Stunde starten nicht mehr alle Geräte gleichzeitig** — SEA verteilt die Leistung des Hausanschlusses nach deiner Prioritätenliste; ein Gerät mit Frist geht vor.

## 0.10.0

- **SEA rechnet aus, wann das Auto spätestens laden muss** — aus der fehlenden Energie und der Ladeleistung statt aus einer eingetippten Uhrzeit; vorher wird nur freier Überschuss genutzt.
- **Reicht die Sonne für den Mindest-Ladestand nicht, sagt SEA es rechtzeitig** — mit der Menge, die offen bleibt, statt es am Ende festzustellen.
- **Widerspruch zwischen Ladeziel und Betriebsart wird sichtbar aufgelöst:** „Automatisch" setzt das Ziel durch, „Assistiert" bietet Netzstrom per Knopf an, sonst bleibt es beim Hinweis.
- **Die „PV-Schwelle" bei der Wallbox ist ohne Wirkung, sobald ein Mindest-Ladestand mit Uhrzeit hinterlegt ist** — das Feld sagt das jetzt, statt es stillschweigend zu sein.
- **SEA startet eine Maschine, die jemand befüllen muss, nur noch mit Auftrag.** Bisher schaltete die PV-Überschuss-Strategie die Waschmaschine ein, sobald Sonne da war — auch wenn keine Wäsche drin lag; jetzt ist ohne Auftrag Ruhe.
- **„Jetzt befüllt" plus Zeitrahmen je Maschine** stehen unter *Verhalten → Vorgaben & Grenzen* (früher „Anforderungen & Grenzen"; die Karte ist jetzt offen, statt zugeklappt): „ab" und „fertig bis" bleiben stehen, der Auftrag ist das Tägliche.
- **SEA erkennt den Start an der Maschine selbst** — über eine Ein/Aus-Entität (z. B. aus der Hersteller-Cloud) oder die Leistung der Messsteckdose ab einer Schwelle; einzustellen beim Gerät unter *Start erkennen*.
- **Wer am Gerät startet, gibt SEA einen Moment Zeit:** Direkt nach einem erkannten Start darf SEA die Maschine noch einmal abschalten und in ein günstiges Fenster legen — auch eine „nicht unterbrechbare". Läuft sie erst, wird sie nicht mehr angefasst.
- **„Fertig bis" wird nicht mehr eingetippt.** Der „späteste Start" ist beim Gerät entfallen — SEA rechnet ihn aus dem Zeitrahmen und der Laufdauer aus, die es aus dem Durchlauf gelernt hat.
- **„Max. Starts" zählt je Durchlauf statt je Tag** — drei Waschgänge sind drei Durchläufe, und der zweite erbt nicht mehr die Unterbrechungen des ersten. Zusammen mit „min. Auszeit" erscheint das Feld nur noch bei *unterbrechbar*, wo es überhaupt etwas bedeutet.
- **Sprachausgabe aufgeräumt:** Der Lautsprecher ist ein Strich-Symbol wie die übrigen Knöpfe (kein buntes Emoji) und steht jetzt immer direkt neben seiner Entität — der lange Entitätsname kürzt sich stattdessen ab. „Weitere Entität hinzufügen" hat ein +, keinen Stift, und der Erklärtext beginnt auf derselben Zeile wie die Überschrift.
- **Der Verlauf zeigt Ja/Nein-Größen wieder an** — „angesteckt", SG-Ready, Schalter. Sie fielen beim Einlesen der Historie stillschweigend heraus (ein Zustand „on" ist keine Zahl), deshalb stand im Verlauf „–", während dieselbe Entität auf der Status-Seite „an" zeigte. Sie erscheinen jetzt als Spur mit an/aus — und ein ausgefallener Sensor wird weiter als „keine Daten" gezeigt, nicht als „aus".
- **Das Auto hat jetzt zwei Werte statt einem:** einen **maximalen Ladezustand** beim Gerät (Batterieschutz — den überschreitet SEA nie, auch die Automatik nicht) und einen **Mindest-Ladezustand bis zu einer Zeit** unter *Vorgaben & Grenzen*. Mehr laden ist damit immer erlaubt und überschreibt keine Vorgabe mehr. Bestehende Einstellungen werden verhaltensneutral übernommen (der alte Ziel-Wert gilt zunächst als beides).
- **SEA ändert den Ladezustand des Autos nicht mehr selbst** — die Variante „Ziel-SoC auf 100 %" ist entfallen, weil Mehrladen ohnehin erlaubt ist.
- **Die Wärmepumpe darf sich beim Vorheizen von der Batterie helfen lassen** — das Häkchen „Batterie-Unterstützung" gibt es jetzt auch bei einer Wärmepumpe im Anhebungs-Modus. Es saß bisher nur bei schaltbaren Geräten, wodurch die Funktion für genau das Gerät unerreichbar war, für das sie gedacht ist.
- **Nichts ist mehr ausgeblendet.** Die Detail- und Regelungs-Einstellungen erscheinen für jeden, der die Einrichtung öffnet — wer eine Anlage verwaltet, muss auch sehen können, was daran eingestellt ist.
- **Auf dem Handy wird für ein ausgeklapptes Fahrzeug Platz geschaffen.** Die Höhe der Zeichenfläche zählte nur die Leistungs-Sensoren mit, nicht das Auto — sein Ladezustand wurde unten abgeschnitten.
- **Die Lade-Betriebsarten heißen jetzt nach ihren Quellen:** „Nur Sonnenstrom" · „Sonnenstrom und Batterie, kein Netzbezug" · „Sonnenstrom, Batterie und Netz". Die alten Namen verschwiegen genau das Unterscheidende — „immer laden" sagte nichts über die Batterie.
- **Netzladen endet, sobald der Mindest-Ladestand erreicht ist.** „Sonnenstrom, Batterie und Netz" verspricht, dass das Auto seinen Mindestwert rechtzeitig erreicht — nicht, dass SEA danach weiter Strom kauft. Darüber hinaus wird nur noch aus Überschuss und Batterie nachgeladen, bis zum maximalen Ladezustand. Ohne gesetzten Mindestwert bleibt es beim bisherigen „immer laden".
- **Und die dritte Betriebsart bezieht die Batterie jetzt wirklich ein.** Sie stand auf „ohne Batterie", während die Strategie „Batterie deckt Netzbezug" den Netzbezug des Autos ohnehin gedeckt hat — ein Versprechen, das SEA nicht halten konnte. Jetzt steht im Namen, was passiert.
- **Bei der Wärmepumpe entfällt der Umschalter „schalten / Sollwert".** Wärmepumpen nehmen Temperaturen, keine Watt — eine direkte Leistungssteuerung bieten sie praktisch nicht an. Stattdessen steht dort, was wirklich greift: die Anhebung an den Heizkreisen (und SG-Ready, falls verdrahtet).
- **Bei Wallbox, Heizstab, Wärmepumpe und Batterie heißt die Auswahl „Betriebsart"** statt „Gerätetyp" — dort sind es fertige Einstellungs-Pakete, kein Gerätetyp. „Gerätetyp" bleibt beim Verbraucher, wo es tatsächlich einer ist.
- **„Angepasst" ist überall wieder wählbar** und schaltet die Schalter frei, die die Voreinstellungen setzen (bei der Wallbox z. B. „Netzladen erlauben"). Bisher verschwand der Eintrag, sobald man eine Voreinstellung gewählt hatte — der Weg zurück war versperrt.
- **„Spätester Start" ist bei der Wallbox verschwunden** — die Frist kommt vom Fahrzeug („mindestens auf X % bis HH:MM" unter *Vorgaben & Grenzen*). An der Wallbox war das Feld ohnehin wirkungslos, sobald ein Fahrzeug verknüpft war.
- **Dabei zählt jetzt die Energie, nicht die Spitzenleistung:** SEA rechnet, was die Batterie über die *ganze* Laufzeit halten kann. Eine Batterie knapp über der Reserve liefert kurz 3 kW, aber keine 90 Minuten — vorher wurde genau das verwechselt.
- **Vorschläge dürfen die ganze Prioritätenliste umstellen** statt nur zweier fester Paare; alles, was ein Vorschlag nicht nennt, bleibt an seinem Platz.
- **Leistungen im kW-Bereich mit einer Nachkommastelle** („3,3 kW" statt „3,28 kW").
- **„Warmwasser über Wärmepumpe" lässt sich endlich übernehmen.** Die Variante stand mit ★ ganz oben und meldete trotzdem „nicht einstellbar" — SEA konnte sie rechnen, aber nicht umsetzen. Sie wird jetzt auf echte Einstellungen abgebildet: Der Heizstab nimmt nicht mehr am Überschuss teil, die Wärmepumpe rückt in der Prioritätenliste nach oben. Und der Weg zurück funktioniert auch (vorher wäre das Abschalten eine Einbahnstraße gewesen).
- **Die Meldung zur befüllten Maschine sagt jetzt, was wirklich passiert ist** — „läuft — am Gerät gestartet" oder „als beladen übernommen — Start verschoben". Bisher kam sie im Moment der Erkennung, also bevor SEA entschieden hatte, ob die Maschine laufen darf.
- **Jede befüllte Maschine hat genau eine Meldung.** „Als beladen übernommen" → „läuft" → „Durchlauf beendet" ersetzen einander, statt sich zu stapeln und sich zu widersprechen. Und wenn ein verschobener Auftrag später wirklich startet, sagt SEA das jetzt auch — vorher blieb „Start verschoben" stehen, während die Maschine schon lief.
- **Hinweise lassen sich wegklicken** (× oben rechts) — bei **allen** Meldungsarten (Plan-Hinweise, Money-Guard, Netz-Plausibilität, Konfigurations-Hinweise); vorher hatte nur eine davon das ×. Ein weggeklickter Hinweis bleibt weg, solange die Lage besteht — klärt sie sich und tritt später wieder auf, meldet er sich erneut.
- **Bei den Fahrzeugen steht der aktuelle Ladezustand** neben dem Ziel: „CLA 250+: Aktueller Ladezustand: 63 %" und rechts „Aufladen auf 80 % bis 07:00". Das Prozent-Feld ist breit genug für dreistellige Werte.
- **Im Automatik-Modus steht unter dem Plan „SEA hat angepasst"** — mit dem Zustand vorher und ohne „übernehmen"-Knopf (es gibt nichts mehr anzunehmen). In *regelbasiert* und *manuell* erscheint dort nichts mehr.
- **Das Fahrzeug ist im Flussdiagramm ein aufklappbares Kind seiner Wallbox** — über dasselbe „+" wie andere Unterebenen, mit seinem Ladezustand darunter.
- **„Plan für heute": Überschrift ohne Symbol** (keine andere Karte hat eines), drei Kacheln je Zeile statt Zeilenumbrüchen, und die Kennzahlen in derselben Größe wie bei *Aktuell*.
- **Die Lizenz-Karte unter Einrichtung ist immer sichtbar** und zeigt die Geräte-Seriennummer auch, wenn die Lizenzierung in dieser Version noch nicht aktiv ist — so lässt sich die Pi-Seriennummer schon jetzt ablesen (vorher erschien die Karte erst mit scharfer Lizenzprüfung).
- **Die Lizenz ist jetzt an den Raspberry Pi gebunden, nicht mehr an den Habitron-Router** — SEA läuft auf dem Pi, dessen Seriennummer (aus `/proc/cpuinfo`) ist sofort lesbar und übersteht ein Neu-Aufsetzen der SD-Karte. Die Lizenz-Karte zeigt sie als „Geräte-Seriennummer".
- **Ein Schlüssel ohne Seriennummer-Bindung (Wildcard) liest die Pi-Seriennummer gar nicht mehr ab** — so läuft eine Wildcard-Installation auch auf anderer Hardware (x86, VM), die keine solche Nummer hat.
- **Der Lizenz-Generator trägt eine 3-Buchstaben-Produktkennung** (Standard „SEA"): Ein Schlüssel gilt nur für das Produkt, dessen Kennung er trägt — dieselbe Signier-Datei kann so auch andere Produkte bedienen, ohne dass ein Schlüssel das falsche freischaltet. `tools/sign_license.py issue --product XYZ …`.
- **Zeitrahmen einer Maschine: ein Umschalter „fertig bis / nicht vor" und eine Zeit** statt zwei Feldern. „fertig bis" ist die Frist wie bisher; „nicht vor" ist jetzt eine **echte** Startsperre — vorher wurde „ab" nur für die Tag/Nacht-Unterscheidung herangezogen und hielt die Maschine gar nicht zurück.
- **Beide Zeiten meinen immer den nächsten Termin in der Zukunft.** „fertig bis 10:00" am Mittag eingestellt heißt: erst morgen um 10:00 fertig — die Maschine läuft dann morgen. Ein Tooltip sagt je nach Uhrzeit, was gerade gemeint ist.
- **Reicht die Zeit bis „fertig bis" voraussichtlich nicht, startet SEA trotzdem sofort** und sagt es — statt die Frist stillschweigend zu reißen.
- **SEA meldet Start und Ende eines Durchlaufs** — auf „Heute" und über die eingestellten Sprachausgabe-Entitäten („Waschmaschine: am Gerät gestartet. Fertig bis 18:00", „Durchlauf beendet. 1,2 kWh verbraucht").
- **Verlauf und „Plan für heute" fühlen sich jetzt gleich an.** Die „Operativen Strategien" im Verlauf werden von demselben Zeichner gemalt wie die Spuren im Plan — gleiche Höhe, gleiche Farben, gleiches Verhalten. Ein Klick auf einen Block erklärt, was die Strategie in dem Zeitraum gemacht hat (30 Sekunden sichtbar), genau wie im Plan.
- **Der PV-Ertrag liegt im Verlauf jetzt gelb hinter allem** — dieselbe amberfarbene Fläche wie im Plan.
- **Reicht der gewählte Zeitbereich in die Zukunft, ergänzt der Verlauf die Prognose** für PV und Hausverbrauch gestrichelt — und zwar lückenlos an die Messung anschließend (keine Lücke mehr zwischen „gemessen" und „prognostiziert"). Bisher gab es die Vorschau nur in „Heute".
- **Die senkrechte Achse im Plan sitzt weiter links** — die Spur-Beschriftung ist schmaler, dadurch bleibt mehr Platz fürs Diagramm.
- **Die Maschinen standen gar nicht in *Vorgaben & Grenzen*.** Die Karte suchte sie in der alten, entitäts-basierten Verbraucher-Liste, während der Haken „wird befüllt" beim eingerichteten Gerät landet — zwei Listen, die sich nie treffen. Damit war die Zeile immer leer und „jetzt befüllt" hätte auch nichts angelegt. Jetzt kommen beide aus derselben Quelle.
- **„Selbstbeendend" gibt es beim Verbraucher nicht mehr** — der Schalter ist für Hersteller-Programme da (Wärmepumpen-Boost, Quick Veto), wo SEAs „Aus" das Programm abwürgen würde. Eine Steckdose kennt so etwas nicht; „unterbrechbar: nein" sagt dort schon alles. Bei Wärmepumpe und Warmwasser bleibt er.
- **Und damit auch „Angepasst": Es erscheint nur noch, wo es wirklich etwas freischaltet** (oder wo die Einstellungen zu keinem Typ passen — dann ist es die ehrliche Anzeige). Beim Verbraucher sind Typ und die sichtbaren Schalter jetzt alles, was es gibt.
- **Die Schalter am Gerät erklären sich selbst.** Unter „unterbrechbar" und „selbstbeendend" steht jetzt in der Karte, was SEA im aktuellen Zustand tut („SEA darf den Durchlauf abschalten, sobald der Überschuss wegfällt — höchstens 2× je Durchlauf") statt eines Kürzels, das man erst deuten muss.
- **Das Ende eines Durchlaufs erkennt SEA an derselben Schwelle wie den Start** — nur andersherum: „Leistung länger als 3 Minuten unter 50 % der Start-Schwelle". Eine Einstellung, beide Richtungen; die Lücke dazwischen ist Absicht, denn eine Waschmaschine pendelt zwischen den Programmphasen um ihre Schwelle.
- **„Stopp bei" ist bei einer befüllten Maschine mit Leistungs-Sensor verschwunden** — dort war es unbrauchbar (man konnte kein „kleiner als" wählen, und kurze Pausen hätten den Durchlauf beendet). Stattdessen steht dort die Regel, die wirklich gilt. Mit einer Ein/Aus-Entität bleibt es: Ein Boolean kann „gestartet" heißen statt „läuft", dann weiß nur ein eigenes Fertig-Signal Bescheid — und das schließt den Auftrag jetzt auch wirklich.
- **„Leistung (an)" heißt jetzt „Nennleistung"** und der Hilfetext sagt, wozu der Wert dient: Er regelt nichts, er beantwortet nur „reicht der Überschuss zum Einschalten?" und „wie viel ist reserviert, bevor die nächste Priorität dran ist?".
- **Beim Verbraucher steht jetzt der Gerätetyp statt einer „Absicht": „Läuft ohne Benutzerstart" oder „Läuft mit Benutzerstart"** — die Geräte (Pool-Pumpe … / Waschmaschine …) stehen als Beispiele im Erklärtext. Das ist die einzige Frage, die SEA nicht selbst beantworten kann: dieselbe Steckdose trägt eine Pool-Pumpe oder eine Waschmaschine.
- **„Angepasst" lässt sich endlich wählen.** Es stand nur dann in der Liste, wenn es schon aktiv war — man kam also nie hin. Es schaltet jetzt die Experten-Schalter frei und speichert selbst nichts (der Typ ergibt sich aus den Schaltern, nicht umgekehrt).
- **„Unterbrechbar" gehört wieder dir** und ist immer sichtbar — auch bei der Waschmaschine. Es hängt an keinem Typ mehr, du kannst es also setzen, ohne den Gerätetyp zu verlieren; beim Benutzerstart-Typ ist „läuft durch" nur die Voreinstellung.
- **„Selbstbeendend" und „unterbrechbar" widersprechen sich nicht mehr:** Bei selbstbeendend schaltet SEA überhaupt nie ab, „unterbrechbar" hatte dort nie eine Wirkung — die Auswahl ist jetzt weg statt wirkungslos.
- **Die Absichten sagen, für welche Geräte sie gedacht sind** („Läuft ohne Zutun — Pool-Pumpe, Entfeuchter, Heizstab" gegenüber „Wird befüllt — Waschmaschine, Spülmaschine"), damit niemand eine Waschmaschine auf „läuft, wenn die Sonne reicht" stellt.
- **Negative Zahlen werden abgefangen.** „max. Starts = −1" hieß nicht „unbegrenzt", sondern: Die Last durfte nie starten. Die Felder lassen es nicht mehr zu, und SEA klemmt es auch serverseitig ab.
- **Bezeichnungen stehen bei mehrzeiligen Eingaben oben** (Start erkennen, Stopp bei) statt in der Mitte.
- **„Wird beladen" steht nur noch an einer Stelle** — in der Geräte-Frage „Was soll SEA damit tun?". Das rohe Häkchen unter *Erweitert – Zeiten & Grenzen* war dasselbe zweimal.
- **Die Auswahl der Geräte-Absicht ist nicht mehr eingequetscht** und zeigt den ganzen Text.
- **„Stopp bei" lässt sich wieder entfernen** — eine einmal gewählte Entität klebte für immer, es gab überhaupt keinen Löschen-Knopf. Sie steht jetzt bei den anderen Einrichtungs-Angaben unter *Erweitert – Zeiten & Grenzen*, und das Entfernen nimmt die Schwelle gleich mit.
- **Knopf „sofort starten"** neben „jetzt befüllt": SEA wartet dann nicht auf ein günstiges Fenster, sondern fährt die Maschine jetzt.
- **Auch die Tarif-Strategie startet keine leere Maschine mehr** — sie hatte dieselbe Lücke wie die PV-Strategie: ein günstiges Fenster war ihr Grund genug.
- **Eine Maschine, die wegen ihrer Frist laufen muss, wird nicht mehr abgeworfen.** Fristzwang und Netzbezugs-Abschaltung haben sich um sie gestritten — im Zweifel gewinnt die Frist.
- **Ohne Laufdaten wird der Auftrag nicht mehr abgelehnt:** SEA fährt die Maschine und lernt die Laufdauer in diesem Durchlauf; nur das Fenster im Plan fehlt beim ersten Mal.
- **Diagramme lassen sich auf dem Handy zeitlich schieben.** Statt einen ganzen Tag in die Handy-Breite zu quetschen, behält die Zeichnung ihre Breite und der Rahmen wird seitlich verschiebbar — im Plan wie im Verlauf, wo alle Diagramme (Leistung, Operative Strategien, Strompreis, Detail-Plots) gemeinsam schieben, damit sie dieselbe Zeit zeigen. Zwei Finger zoomen weiterhin die Zeitachse.
- **Der Ladestand von Batterie und Auto steht jetzt auch im Plan für heute** — gestrichelt, damit er sich von den gemessenen Leistungen unterscheidet; das Auto in eigener Farbe (blau), sonst wäre es mit der Strategie-Farbe verwechselbar gewesen.
- **Die Balken in den Spuren sind schlanker, „jetzt" kollidiert nicht mehr mit der kW-Beschriftung**, und die Spur-Beschriftung wird nicht mehr am linken Rand abgeschnitten.
- **Die Klick-Erklärung am Balken bleibt 30 Sekunden stehen.** Bisher hatte sie keine eigene Lebensdauer und wurde vom 5-Sekunden-Takt weggewischt.
- **Das Tagesplan-Diagramm ist deutlich größer und besser lesbar.** Es ist rund doppelt so hoch, die Spuren sind breiter (die Beschriftung darin passt jetzt hinein statt zu schrumpfen), und es hat Abstand zur Karte darüber.
- **Gleiche Größe, gleiche Farbe — im Plan wie im Verlauf.** PV ist überall bernsteinfarben, Verbrauch cyan, Ladestand petrol, der eigene Tarif blau. Nebenbei behoben: Im Verlauf hing die PV-Farbe an der Geräte-Reihenfolge — ein neues Gerät färbte sie um.
- **Neuer Modus „Automatisch — SEA adaptiert".** SEA prüft alle 15 Minuten, ob eine andere Einstellung dein Ziel besser erreicht — und stellt sie selbst um. Mit Bremsen: nur wenn es sich lohnt (ab 10 Cent am Tag), frühestens eine Stunde nach der letzten Umstellung, und nur was SEA wirklich einstellen kann. **Änderst du eine Vorgabe** (Auto-Frist, Ziel-Ladestand, Notreserve, Ziel), plant SEA sofort neu und darf auch sofort umstellen — die Sperrfrist schützt vor Zappeln, nicht vor dir. Jede Anpassung erscheint mit Uhrzeit und Begründung unter *Heute → Hinweise* und wird angesagt; rückgängig über „Alternativen prüfen".
- **Experten-Einstellungen waren für Administratoren unsichtbar.** SEA fragte Home Assistant nach einem `is_admin`-Feld, das die Benutzerliste gar nicht liefert — damit galt jeder als Nicht-Admin. Jetzt wird der Admin so bestimmt, wie HA es selbst tut (Besitzer oder aktives Mitglied der Administrator-Gruppe).
- **Der Plan sagt, warum eine Last darin fehlt.** Nimmt ein Gerät am PV-Überschuss teil, bekommt aber keine Spur, steht der Grund unter Hinweise: zu kurze Laufzeit für einen Balken (unter 10 Minuten werden weggelassen), kein Überschuss in der Prognose, Stopp-Bedingung erreicht, oder höher priorisierte Verbraucher nehmen alles. Bisher fehlte die Spur wortlos — und ein fehlender Balken lässt sich nicht anklicken.
- **Ziel und Autonomie stehen in der Kartenüberschrift** („Kosten · Automatisch") und auf *Heute* neben dem Plan — man sieht ohne Aufklappen, wonach SEA fährt. *Ziel & Kontrolle* und *Strategien & Regeln* starten zugeklappt, *Vorgaben & Grenzen* offen.
- **Testansage je Sprachausgabe-Entität:** Der Lautsprecher-Knopf neben der Entität sagt „Testansage" auf genau dieser an — damit sich „funktioniert der Lautsprecher?" klären lässt, bevor SEA etwas Wichtiges zu sagen hat.
- **Fußnote zur Bewertungszahl** in der Alternativen-Tabelle: was sie ist, warum der Batterie-Bestand mitzählt und warum sie kein Geldbetrag ist, den du zahlst.
- **„Plan für heute" klarer gegliedert:** Das Briefing beginnt mit der Überschrift **Jetzt** und listet jede Aussage als eigenen Punkt statt als Textblock. Die Kacheln sehen aus wie bei „Aktuell"; unter den Stromkosten stehen Bezug und Einspeisung je mit kWh **und** Euro. Die Bewertungszahl der Ziel-Prüfung wird nicht mehr angezeigt — sie ist ein Sortier-Kriterium, keine Aussage über deinen Tag, und hat mehr verwirrt als erklärt.
- **SEA sagt und schreibt jetzt dieselbe Zahl:** Auch im Briefing standen bisher die „erwarteten Kosten" der Bewertung; jetzt steht dort die Rechnung, die man mit kWh × Preis nachrechnen kann.
- **Die Karten unter „Verhalten" lassen sich einklappen** (Ziel & Kontrolle, Vorgaben & Grenzen, Strategien & Regeln) — der Zustand bleibt beim Ändern erhalten. Der Knopf heißt jetzt „Alternativen prüfen".
- **Hinweise verschwinden sofort, wenn das Problem behoben ist.** Sie wurden nur alle fünf Minuten geholt — eine korrigierte Entität blieb bis zu fünf Minuten lang angemahnt. Jetzt lädt SEA sie neu, sobald sich etwas ändert, das einen Hinweis auslösen oder beenden kann.
- **Jede Strategie hat eine Farbe — überall dieselbe.** Sie steht als farbiges Quadrat hinter dem Namen der Strategie und taucht damit erkennbar in den Spuren unter „Plan für heute" und im Streifen „Operative Strategien" wieder auf. (Bisher pflegten drei getrennte Farbtabellen dieselbe Sache — und widersprachen sich.)
- **Die Temperaturabsenkung sitzt jetzt in ihrer eigenen Strategie-Karte**, mit Farbe und den Gruppen direkt darin. Der Knopf dorthin zeigte seit der Menü-Neugliederung ins Leere.
- **Der Plan rechnet sich neu, wenn du ein Gerät ein- oder ausschaltest.** Bisher musste man „Neu planen" drücken — und sah nicht, wenn die Plan-Simulation scheiterte: Ein Fehler wurde als „wird gerade berechnet" ausgegeben, für immer. Jetzt sagt SEA, was schiefging.
- **Energiebilanz mit Preisen:** Hinter jeder Kilowattstunde steht, was sie gekostet hat. Bei HT/NT erscheinen zwei Zeilen (eine je Preis), bei dynamischem Tarif der mengengewichtete Durchschnitt.

- **Die Experten-Einstellungen folgen jetzt deinen Home-Assistant-Rechten.** Wer in HA Administrator ist, sieht sie — alle anderen nicht. Die Checkbox entfällt; SEA erkennt den angemeldeten Benutzer selbst. (Lässt sich der Benutzer ausnahmsweise nicht ermitteln, gilt weiter die Add-on-Option „expert", damit niemand plötzlich ohne seine Einstellungen dasteht.)

## 0.9.3

- **„Kosten heute" zeigte nicht die Stromkosten.** Die Kachel zeigte die Bewertungszahl, nach der die Ziel-Prüfung sortiert — die enthält zusätzlich den Batterie-Verschleiß und rechnet den abends noch gespeicherten Strom gegen (sonst wäre „Batterie leerfahren" immer die günstigste Variante). Jetzt steht dort die **Rechnung** (Bezug × Preis − Einspeisung × Vergütung, mit Ø-Preis), und die Bewertungszahl steht darunter offen aufgeschlüsselt.
- **„Leistung & Zuordnung" wieder einzeilig.** Radio, „Sensor" und die gewählte Entität stehen in einer Zeile, Stift und × rechtsbündig, das + darunter unter dem ×. (Das Popup hatte sich das Spalten-Layout der Komponenten-Seite geliehen, das dort gar nicht gilt — deshalb brach jede Zelle um.)
- **Bei der Einsparung sind die verwaisten Eingabefelder weg** (Speichergröße, PV-Leistung, Senkentyp, Fallback-Preise). Sie gehörten zu den entfernten Vergleichen; was sie konnten, macht die Investitions-Analyse mit der echten Regelung besser.
- **Dynamischer Tarif ohne Preis-Entität: SEA nimmt die Börse.** Ist „Dynamisch" gewählt, aber keine Entität hinterlegt, holt SEA stündlich die Day-Ahead-Preise und rechnet mit (Börsenpreis + dein Aufschlag) × MwSt — ein dynamischer Tarif funktioniert damit ohne Anbieter-Integration. Die Aufschlag-Felder stehen dann sichtbar dort, statt im Experten-Modus.
- **Die Analyse rechnet in jedem Tarifmodell.** Neue Karte: *Analyseart* (Rückblick/Vorschau/Investition), *Zeitraum* und *Stromtarif* (Fest / HT-NT / Dynamisch, deiner ist als „mein Tarif" markiert) — so lässt sich prüfen, ob sich ein anderes Tarifmodell rechnen würde. Erklärtext und Zeitraum-Auswahl folgen der Analyseart. Fehlen für ein Modell die Preise, sagt SEA das, statt zu raten.
- **Sprachausgabe auf mehreren Geräten gleichzeitig.** Die Entitäten werden wie überall über den Entitäten-Picker gewählt (mehrere = Ansage auf allen); ein stummes Gerät bringt die anderen nicht zum Schweigen.
- **PV-Prognose ohne Sonderfall.** Die gewählte Entität gilt — Forecast.Solar, Solcast oder andere, SEA erkennt das Format selbst. Nur wenn nichts gewählt ist, nimmt SEA die Solar-Prognose des HA-Energie-Dashboards.
- **Einrichtung aufgeräumt:** Komponenten sind wie die anderen Karten einklappbar; PV-Prognose und Sprachausgabe stehen untereinander im selben Zeilen-Layout wie die Komponenten; Tarife übernehmen Eingaben automatisch (kein Speichern-Knopf mehr).
- **Die Preis-Schwellen fürs Netzladen/Entladen stehen jetzt bei der Tarif-Strategie** (Verhalten) statt in der Tarif-Einrichtung — ein Tarif ist, was du zahlst, nicht was SEA damit tut.
- **Die Sparanalyse erklärt nur noch die beiden Vergleiche, die es gibt.**
- **Die Sprachausgabe meldet jetzt Entscheidungen, statt auf Knopfdruck vorzulesen.** Findet SEA im Modus „Assistiert" eine bessere Einstellung für heute, sagt es das über deine Voice-Entität — einmal je Vorschlag, nicht bei jeder Prüfung. Die Entität wird unter *Einrichtung → Allgemein* gewählt; die Vorlese-Knöpfe entfallen.
- **Seitenreihenfolge: Heute · Verlauf · Verhalten · Analyse · Status · Einrichtung.** „Geräte" heißt jetzt „Status" — es ist die Momentaufnahme aller Messwerte — und erscheint nur im Experten-Modus. Der Seitenwechsel per Scrollen folgt automatisch dem sichtbaren Menü.
- **„Ziel & Kontrolle" sachlicher und in sinnvoller Reihenfolge:** erst *Ziel* (Kosten minimieren / Autarkie maximieren / Eigenverbrauch maximieren), dann *Autonomie* (Assistiert/Regelbasiert/Manuell). Die Erklärung steht darunter, nicht im Auswahlfeld.
- **Anforderungen & Grenzen enthält nur noch echte Bedingungen.** Die Stopp-Temperatur des Heizstabs ist eine Gerätegrenze und steht bei der Komponente; die Notstrom-Reserve nennt jetzt die Batterie beim Namen.
- **Einsparung: nur noch die beiden aussagekräftigen Vergleiche** (PV-Volleinspeisung, Direkter Eigenverbrauch). Der Text der Analyse stimmt wieder: Sie fährt die echte Regelung über die ganze Anlage, nicht mehr nur Batterie und stärkste Last.
- **Kleinigkeit:** Das Zustands-Abzeichen bei „Netzanschluss-Grenzen" steht wieder bündig unter den anderen.

## 0.9.2

- **Größere Schrift im ganzen Fließtext.** Erklärungen, Beschriftungen, Knöpfe und Menü sind jetzt mindestens 14 px; auf dem Handy 12 px. Nur Diagramm-Beschriftungen und Abzeichen bleiben klein.
- **Weniger Kästen im Kasten.** Der Energiefluss trägt seine Überschrift jetzt selbst, ohne zweiten Rahmen darin — und heißt schlicht „Energiefluss". Die Energiebilanz heißt nur noch „Energiebilanz", denn die Seite heißt „Heute".
- **Alle Hinweise in einer Karte.** Money-Guard, Netz-Plausibilität, Konfigurations-Hinweise und neu auch die Meldungen der Tagesplanung („heute kein Fenster für die Anhebung") stehen zusammen unter „Hinweise" — jeder als eigene Karte. Die geplanten Fenster selbst bleiben beim Plan.
- **„Globale Strategie" und „Was-wäre-wenn" entfallen.** Beide sind überholt: Das Ziel („Worauf es dir heute ankommt") und die Ziel-Prüfung leisten dasselbe, nur genauer und mit deinen Anforderungen als harter Grenze.
- **Die Ziel-Prüfung sagt es, wenn nichts zu holen ist.** Kosten alle Varianten gleich viel, erscheint das als ein Satz statt als lange Liste mit sinnlosen „übernehmen"-Knöpfen.
- **Einrichtung aufgeräumt.** „Allgemein" steht oben (mit der Version), die Fahrzeuge sitzen bei den Komponenten, „Sicherung & Diagnose" ganz unten und übernimmt die Diagnose-Werte; die Karte „Status" entfällt.
- **Kontroll-Stufen kurz benannt:** Assistiert — SEA optimiert · Regelbasiert — SEA steuert · Manuell — SEA überwacht.
- **Seitenwechsel per Scrollen folgt wieder dem Menü.** Die Reihenfolge zeigte noch auf Seiten, die es nicht mehr gibt.

## 0.9.1

- **Sechs Menüpunkte statt neun, klar getrennt.** *Heute* (was läuft + der Plan), *Verhalten* (Ziel, Kontroll-Stufe, Anforderungen, Strategien, Temperaturabsenkung), *Geräte*, *Analyse* (Einsparung + Investition), *Verlauf* und *Einrichtung* (Komponenten, Fahrzeuge, Tarife, Grundeinstellungen). Was zusammengehört, steht jetzt beieinander — und jede Einstellung hat genau einen Ort, damit nichts mehr auseinanderlaufen kann.
- **Einheitliches Karten-Design auf allen Seiten.** Jeder Block sitzt in einer Karte mit roter Überschrift und schwarzem Inhalt; der Energiefluss hat endlich eine eigene Überschrift bekommen. Hinweise stehen ohne Rahmen darum, dafür jeder einzeln als Karte — Money-Guard und Netz-Plausibilität inbegriffen, sie gehören dazu.

## 0.9.0

- **Du bestimmst, wie viel SEA selbst macht.** Neu auf „Heute": *Assistiert* (SEA prüft von sich aus, ob eine andere Einstellung dein Ziel besser erreicht, und schlägt sie vor), *Regelbasiert* (wie bisher: SEA regelt nach deinen Einstellungen) oder *Manuell* (SEA schaut nur zu und zeichnet auf). Die Umschaltung fasst deine Einstellungen nicht an — zurückschalten stellt alles wieder her. Pflichten laufen in jeder Stufe weiter: Notreserve, Einspeise-Deckel, Zellpflege, das Zurückstellen angehobener Sollwerte und die Netzdeckung deiner Batterie.

## 0.8.9

- **Ein ausgefallener Leistungssensor bremst die Regelung nicht mehr aus.** SEA hat einen Sensor, der „nicht verfügbar" meldet, bisher als „0 Watt" gelesen und das Gerät deshalb dauerhaft mit nur rund einem Fünftel des Überschusses angesteuert, während der Rest ins Netz ging. Jetzt unterscheidet SEA „das Gerät ist aus" von „ich sehe das Gerät nicht", regelt in dem Fall auf dem quittierten Sollwert weiter und sagt es in der Warum-Zeile und als Hinweis auf „Heute".
- **Ein Gerät, das die zugeteilte Leistung nicht abnimmt, blockiert sie nicht mehr für die anderen.** Nimmt ein Teilnehmer über drei Minuten deutlich weniger, als SEA ihm befiehlt — etwa die Batterie, die kurz vor voll abregelt —, wird sein Anspruch auf das gekappt, was er wirklich schafft; der Rest fließt an das nächste Gerät in der Prioritätenliste, statt eingespeist zu werden. Kann er später wieder mehr, wächst er von selbst zurück.

## 0.8.8

- **Ein Ziel für den Tag — und es bewirkt wirklich etwas.** Auf „Heute" wählst du, worauf es dir ankommt (wenig Geld ausgeben, wenig Netzstrom, wenig einspeisen); SEA spielt den Prognosetag mit jeder Einstellungs-Variante durch, sortiert sie nach diesem Ziel und wirft alles raus, was deine Anforderungen verletzt (Reserve, Auto-Frist) — egal wie günstig es wäre. Die Siegervariante lässt sich per Knopf wirklich übernehmen; Varianten, die SEA noch nicht einstellen kann, sagen das offen, statt es zu versprechen. Von allein ändert sich nichts.
- **Jedes Gerät hat jetzt eine Absicht statt eines Schalter-Baukastens.** Bei Wallbox, Heizstab, Wärmepumpe, Batterie und Verbrauchern steht oben eine Auswahl („Nur mit Sonnenstrom laden", „Immer laden — PV zuerst, Rest aus dem Netz", …); SEA setzt die passenden Einstellungen selbst, der Rest liegt unter „Erweitert". Wer dort etwas von Hand ändert, sieht ehrlich „Angepasst" — die Absicht behauptet nie mehr, als die Einstellungen wirklich tun. Prioritäten-Reihenfolge und Wechselrichter-Modus bleiben unangetastet.
- **Dashboard und Tagesplan sind zu einer Seite „Heute" verschmolzen.** Beide zeigten dieselbe Vorausschau — jetzt stehen die aktuelle Lage und der Plan für heute untereinander auf einer Seite, sodass „Jetzt aktiv" und „Aktuell" gar nicht mehr auseinanderlaufen können; die geplanten Fenster (Warmwasser, verschiebbare Geräte) hängen als Unterkarte am Plan.
- **Investitions-Analyse: was bringt mehr PV oder mehr Speicher?** Neu unter Einsparung: SEA spielt die aufgezeichneten Tage mit größerer Batterie bzw. mehr PV noch einmal durch (echte Regelung, je Tag einzeln) und rechnet daneben, was derselbe Zeitraum an der Börse gekostet hätte — jeweils als Ersparnis für den Zeitraum und hochgerechnet aufs Jahr.
- **Einsparung: Rückblick jetzt in Tages-Scheiben.** Ein Mehrtages-Vergleich simuliert jeden Tag einzeln — mit dem SoC, der an diesem Tag tatsächlich aufgezeichnet wurde — und summiert die Kosten; ein früher falscher Ladestand verfälscht damit nicht mehr alle Folgetage. Die Baseline läuft dabei unter den Einstellungen, die damals wirklich aktiv waren, sodass Baseline und Variante direkt vergleichbar sind.
- **Einsparung rechnet jetzt auf dem reinen Hausverbrauch.** Die Rückblick-Vergleiche fahren die aufgezeichnete Basis-Last (SEAs steuerbare Lasten sind schon beim Aufzeichnen abgezogen), statt sie nachträglich zu rekonstruieren — die Szenarien entscheiden diese Lasten damit sauber neu, statt die alten Einstellungen mitzuschleppen. Ältere Aufzeichnungen nutzen weiter die bisherige Rekonstruktion.
- **Ein Debug-Download über den eingestellten Zeitbereich.** Der Verlauf-CSV enthält jetzt alles zum Eingrenzen einzelner Regelartefakte: Messdaten (inkl. reinem Hausverbrauch + Preis), SEAs Eingriffe (Sollwerte UND Schalten) und angehängt die zeitgestempelten Einstellungs-/Eingriffs-Änderungen (auch manuelle Kuratierung) — in einem Download. Der separate „Einstellungen-CSV"-Knopf entfällt.
- **Datensicherung enthält die manuelle Kuratierung.** Backups (und die Backup-Historie) sichern jetzt auch die Include/Exclude-/Rollen-Overrides mit — das komplette aktuelle Set, sauber wiederherstellbar.
- **Alle Steuer-Eingriffe protokolliert (auch Schalten).** Bisher wurden nur Sollwert-Eingriffe mit Zeitstempel gespeichert; jetzt auch Ein/Aus-Schaltungen — der Verlauf/CSV zeigt jede Aktion, die SEA ausgeführt hat.
- **CSV-Export erweitert + Einstellungs-Historie herunterladbar.** Der Verlauf-CSV enthält jetzt zusätzlich den reinen Hausverbrauch und den Preis; ein neuer Knopf „Einstellungen-CSV" lädt die zeitgestempelten Einstellungs-/Konfig-Änderungen (fürs Debugging: was war wann aktiv).
- **Fundament für faire Szenario-Vergleiche: reiner Hausverbrauch wird aufgezeichnet.** Zusätzlich zum Gesamt-Hausverbrauch speichert SEA jetzt den Grundverbrauch OHNE die von SEA gesteuerten Lasten (Heizstab, Wallbox, schaltbare Verbraucher) — damit ein Rückblick-Vergleich diese Lasten unter anderen Einstellungen sauber neu durchrechnen kann, statt die alten Entscheidungen mitzuschleppen.
- **Vollständige Einstellungs-Historie.** SEA hält jetzt einen zeitgestempelten Verlauf der plan-relevanten Einstellungen (bei jeder Änderung) vor — Grundlage, um später Szenarien exakt gegen die real aktiven Einstellungen zu vergleichen.
- **Tagesplan: „Was-wäre-wenn" mit Kosten-Delta.** Unter dem Plan stehen durchgerechnete Alternativen (z. B. Batterie als Backup halten, Auto zuerst laden) mit den Mehrkosten (+) oder der Ersparnis (−) für heute gegenüber dem aktuellen Plan — je Zeile ein echter Simulationslauf.
- **Tagesplan: Heizstab in der Wärme-Spur.** Der Heizstab lädt denselben Warmwasser-Speicher wie die Wärmepumpe (thermisch) — er erscheint jetzt in der Spur „Wärme" statt „Geräte".
- **Tagesplan an HA-Sprachausgabe.** Wähle eine HA-Voice-Entität (Assist-Satellit oder Notify-Ziel) per Auswahl; ein Knopf lässt SEA das Tagesplan-Briefing dort ansagen.
- **Tagesplan mit Morgen-Briefing zum Vorlesen.** Eine sprechbare Zusammenfassung des Tages (aktuelle Strategie, wann die Batterie deckt bzw. das Netz zieht, Batterie-Tiefststand, erwartete Kosten und Autarkie) steht jetzt oben am Tagesplan — mit „🔊 Vorlesen"-Knopf (Browser-Sprachausgabe).
- **Tagesplan mit Anforderungs-Leiste.** Auto-Frist (fertig um + Ziel-SoC), Warmwasser-Komfort und Mindest-Reserve stehen jetzt direkt am Tagesplan — Änderungen werden gespeichert und der Plan sofort neu gerechnet.
- **Neuer Menüpunkt „Tagesplan".** Ein eigener Bildschirm nach dem Dashboard zeigt den Plan für heute als Spuren-Ansicht: Preis-Band (Bezug + Einspeisung), PV und Verbrauch, Batterie-Ladestand als Kurve und je Speicher/Last eine Spur (Strategie, Batterie, Wärme, Auto, Geräte) — Klick auf einen Block zeigt das Warum.
- **Tagesplan mit Kosten-Kopf.** Oben stehen jetzt die erwarteten Kosten des Tages, Netzbezug/Einspeisung, Autarkiegrad und PV-Eigenverbrauch — direkt aus dem simulierten Tagesverlauf und deinen Preisen.

## 0.8.7

- **Ausblick spricht dieselbe Sprache wie „Aktuell“.** Die Phasen verwenden jetzt die Strategie-Bezeichnungen aus dem Feld „Aktuell“ (z. B. „PV-Überschuss: Eigenverbrauch und Speicherung“, „Batterie deckt Netzbezug“) statt eigener Fluss-Begriffe („Batterie lädt“) — „Jetzt aktiv“ liest sich damit identisch zur aktuell laufenden Strategie.
- **Ausblick unterstellt kein nicht-angestecktes Auto mehr (Standard).** Bisher nahm der Ausblick standardmäßig an, ein konfiguriertes Fahrzeug hänge „ab jetzt“ an der Wallbox, und lud es — das erzeugte Netzbezug und eine leer werdende Batterie, die live gar nicht existieren. Jetzt spiegelt der Ausblick die Realität (Auto nicht angesteckt); die „Was, wenn ab jetzt angesteckt“-Vorschau bleibt als Opt-in.
- **Ausblick: invertiertes Vorzeichen von Netz/Batterie berücksichtigt (Fehler behoben).** Hattest du in der Konfiguration die Vorzeichen-Umkehr für Netz- oder Batterieleistung aktiviert, drehte die Simulation die Flussrichtung um — eine **ladende** Batterie wurde als **entladend** gerechnet (und Einspeisung als Netzbezug). Der Ausblick berücksichtigt die Invert-Einstellungen jetzt korrekt und zeigt dieselbe Stromrichtung wie „Aktuell".
- **Ausblick „Jetzt aktiv" spiegelt zuverlässig den Ist-Zustand.** Deckt die Batterie gerade nur kurz (z. B. fast leer bei niedrigem SoC, in Minuten entladen), wurde diese kurze Startphase bisher als „Splitter" verworfen und der Ausblick sprang zur nächsten Phase (Laden/Netzbezug) — passte damit nicht zu „Aktuell". Die gerade laufende Phase bleibt jetzt immer erhalten, sodass „Jetzt aktiv" mit „Aktuell" übereinstimmt.
- **Ausblick startet exakt beim Ist-Zustand (Fehler behoben).** Der erste Balken übernimmt jetzt die momentane PV- und Verbrauchsleistung aus der Live-Bilanz (dieselbe Quelle wie „Aktuell") statt eines 10-Minuten-Mittels der Historie — das hinkte beim morgendlichen PV-Anstieg hinterher und zeigte „Netzbezug", während live gerade eingespeist und die Batterie geladen wurde. Jetzt stimmt „Jetzt aktiv" mit „Aktuell" überein.
- **Ausblick erklärt „Jetzt aktiv" („Warum?").** Unter „Jetzt aktiv" steht jetzt die Begründung der Regelung zum gezeigten Zeitpunkt (wie im Feld „Aktuell") — z. B. „Netzbezug decken [geregelt]", „Notstromreserve laden" oder „… → Reserve 30 %" —, sodass sofort erkennbar ist, warum die Batterie deckt, lädt oder das Netz das Haus deckt.
- **Reglerprotokoll nennt die begrenzende Grenze.** Wird ein Sollwert durch eine Grenze gekappt (z. B. Reserve, SoC-Max, Netzanschluss), steht diese jetzt in der Begründung, statt einen Wert auszuweisen, der gar nicht geschrieben wurde.
- **PV-Überschuss-Anhebung weicht der Batterie (Fehler behoben).** Die Warmwasser-/WP-Anhebung griff im Ausblick über Stunden und zog sich dabei den Überschuss, den eigentlich die höherpriore Batterie laden sollte — jetzt hält sie sich zurück, solange die Batterie noch Ladebedarf hat, und startet erst mit echtem Rest-Überschuss.
- **Ausblick startet mit dem aktuellen Batterie-Fluss.** Deckt die Batterie gerade den Netzbezug, beginnt der Ausblick jetzt genau damit, statt die Deckung im ersten Schritt „von 0" hochzuregeln und so einen Phantom-Netzbezug am Anfang zu zeigen.
- **Ausblick-Kurve zeigt den simulierten Batterie-Ladestand.** Im Kurvenplot unter dem Zeitstrahl liegt jetzt zusätzlich die simulierte SoC-Linie (0–100 %, rechte Achse) — der Lade-/Deck-Verlauf ist direkt neben PV und Verbrauch ablesbar.
- **Ausblick zeigt die angesetzte PV- und Verbrauchskurve.** Unter dem Zeitstrahl liegt jetzt ein kleiner Kurvenplot (kW über den Tag) mit den PV- und Grundlast-Werten, die der Ausblick tatsächlich simuliert — so ist sofort ablesbar, ob z. B. die PV nachts korrekt 0 ist und welche Last angenommen wird.
- **Ausblick zeigt den Batterie-Tiefststand.** Der Ausblick nennt jetzt, wann und wie tief die Batterie voraussichtlich am stärksten entladen ist (z. B. nachdem sie den Netzbezug über Nacht gedeckt hat) — den SoC-Tiefpunkt, den die Phasen-Balken bisher nur andeuteten.
- **Fluss-Plausibilitätswächter: warnt bei unmöglichem Energiefluss.** Zieht ein einzelner Verbraucher mehr Leistung als das ganze Haus misst (oder ergeben die gemessenen Verbraucher zusammen mehr als der Netzzähler), ist das physikalisch unmöglich — ein sicheres Zeichen für eine falsche Netz-Messung (z. B. ein falsch aufgelegter Stromwandler oder eine fehlende Phase, sodass ~1/3 jeder Drehstrom-Last wie Wallbox/Wärmepumpe im Netzwert fehlt). SEA zeigt das jetzt als Warnung auf dem Dashboard mit konkretem Hinweis (Stromwandler/Phasen prüfen), statt ein unmögliches Flussbild zu zeichnen.
- **Zeitzone von Home Assistant übernommen (Fehler behoben).** Das Add-on lief bislang in UTC — dadurch waren alle uhrzeitabhängigen Entscheidungen (Hoch-/Niedertarif-Fenster, das stunden­genaue Lastprofil, der Ausblick-Zeitstrahl) und die angezeigten Zeiten gegenüber der lokalen Uhr verschoben. SEA übernimmt jetzt die in Home Assistant eingestellte Zeitzone (beim Verbinden aus der HA-Konfiguration, zusätzlich früh beim Start), sodass Uhrzeiten und Prognose wieder zur echten Ortszeit passen.
- **Zielgetriebene Planung (Grundlage).** Neu ist eine Ebene über der Vorausschau, die ein übergeordnetes Ziel verfolgt statt nur Knöpfe zu vergleichen: Du gibst ein Ziel vor (geringste Kosten, größte Eigenversorgung oder maximaler Eigenverbrauch) plus harte Randbedingungen (Batterie-Reserve nicht unterschreiten, Auto bis zur Abfahrt geladen, Warmwasser über einer Komforttemperatur). SEA spielt alle Szenarien über den Prognosetag durch, sortiert sie so, dass zuerst die zulässigen (keine Randbedingung verletzt) und darunter das beste Ziel-Ergebnis steht — und erklärt, warum. Es ändert dabei nichts selbst, sondern empfiehlt.
- **Verschiebbare Verbraucher terminieren.** Für eine startbare Last (Waschmaschine, Spülmaschine …) findet SEA in der Prognose das günstigste bzw. „grünste" Zeitfenster — unter Beachtung von frühestem Start und Frist — und nennt Startzeitpunkt, den nötigen Netzbezug und den dabei genutzten PV-Überschuss.

## 0.8.6

- **Speichergrößen werden aus der Historie geschätzt.** Für Warmwasser-Speicher (und WP-Warmwasser) mit Temperatur- und Leistungssensor schätzt SEA aus vergangenen Aufheiz-Phasen die Wärmekapazität (≈ Volumen), den Wirkungsgrad und den Standby-Verlust — und speist diese Werte automatisch in Ausblick und Einsparung, sodass der Heizstab dort einen echten Speicher füllt und am Zielwert stoppt, statt als einfache Last zu gelten. Werte müssen nicht mehr von Hand gesetzt werden.
- **Robust ohne verknüpfte Geräte.** Fehlt ein Gerät oder ist es nicht mit Entitäten verknüpft (keine PV-Anlage, keine Wallbox, kein WP-Temperaturfühler …), rechnen Ausblick und Einsparung trotzdem sauber weiter: ohne PV-Gerät wird die PV-Prognose über eine Ersatz-Größe eingespeist, und Geräte ohne Sensor-Historie werden bei der Größen-Schätzung einfach übersprungen.
- **Mehrere geregelte Geräte korrekt berücksichtigt.** Hast du mehr als eine geregelte Last (z. B. Heizstab und künftig Wallbox), zieht die Analyse jetzt alle davon aus der Basislast ab, statt nur die stärkste — so wird nichts doppelt gezählt.
- **Ausblick und Einsparung rechnen jetzt mit der ganzen Anlage.** Beide fuhren bisher ein vereinfachtes Ersatzmodell (Batterie + stärkste regelbare Last + eine Wallbox + eine WP-Anhebung). Jetzt spielen sie einen Klon der kompletten Konfiguration mit der echten Regel-Logik durch — alle Verbraucher, Warmwasser-Speicher, Fahrzeug und Wärmepumpe so, wie sie wirklich geregelt werden. Voraussetzung ist ein konfiguriertes PV-Gerät (dorthin wird die PV-Prognose eingespeist). Die Szenarien der Einsparung (z. B. „Auto zuerst/zuletzt laden", „Warmwasser über Wärmepumpe/Heizstab") werden weiterhin verglichen und preislich gereiht.
- **Fundament: die Simulation kann jetzt die ECHTE Konfiguration klonen und fahren.** Statt eines handgebauten Teilmodells lässt sich die komplette Anlagen-Konfiguration losgelöst kopieren (ohne die echten Einstellungen zu berühren) und mit der echten Regel-Logik gegen ein virtuelles Anlagenmodell durchrechnen — Batterie, schaltbare/regelbare Verbraucher, Warmwasser-Speicher (thermisch, mit Abschalten am Zieltemperatur-Wert), Fahrzeug/Wallbox (Ladung bis Ziel-SoC) und Wärmepumpen-Boost inklusive, mit je Szenario überstellbaren Parametern. Damit teilen Vorausschau und echte Ausführung dieselbe Logik; darauf setzt später der zielgetriebene Szenarienvergleich auf. (Noch ohne sichtbare Änderung.)
- **Genauerer Ausblick: die Vorausberechnung nutzt jetzt durchgängig die simulierte Zeit.** Die Zeit-abhängigen Teile (Hochtarif/Niedertarif-Preis, „ist der Tarif gerade günstig?") lasen bisher die echte Uhr statt der Zeit des simulierten Tages — dadurch konnten Tarif-Fenster und Fristen im Ausblick zur falschen Tageszeit greifen. Jetzt folgt alles der vorgegebenen Zeit. (Fundament dafür, dass Simulation und echte Ausführung dieselbe Regel-Logik teilen.)
- **Money-Guard: Warnung, wenn die Regelung gerade Geld verliert.** Ein Wächter prüft laufend die Live-Bilanz gegen den Tarif und meldet auf dem Dashboard vier Fälle mit Symptom und wahrscheinlicher Ursache: Batterie lädt aus dem Netz ohne günstiges Tarif-Fenster, Netzbezug trotz PV-Überschuss, Batterie speist gespeicherte Energie unter Einkaufspreis ins Netz, und Batterie-Roundtrip ohne Tarifvorteil. Er **greift nicht in die Regelung ein** — nur erkennen und melden (mit Entprellung gegen Fehlalarme). Wo die Ursache eindeutig auf eine Einstellung zeigt, bietet das Banner einen **„Beheben"-Knopf** (mit Rückfrage) an, der die betreffende Einstellung anpasst (z. B. Tarif-Netzladen abschalten, Zyklenkosten anheben) — **du** löst es aus, nie automatisch.
- **Hierarchie: doppelt erfasste Lasten werden nicht mehr doppelt gezählt.** War ein Verbraucher sowohl als Komponente als auch als kuratierte Entität erfasst, zählte die Hierarchie ihn zweimal — dadurch konnte ein „Rest der Leistung"-Knoten fälschlich auf 0 fallen. Solche Doppel werden jetzt erkannt und übersprungen.
- **Ausblick beginnt jetzt beim Ist-Zustand.** Der erste Balken der Prognose passte manchmal nicht zu „Aktuell" (z. B. „Aktuell" lud die Batterie, der Ausblick sagte gleich „Batterie deckt Bezug"), weil die stündliche PV-Prognose für die laufende Stunde oft unter der aktuellen PV liegt. Jetzt werden PV und Last der letzten 10 Minuten (gemittelt, gegen Ausreißer) in die erste Stunde eingeblendet und laufen über eine Stunde in die Prognose über — der erste Balken stimmt mit dem aktuellen Zustand überein.
- **Sankey mit Zwischenebenen.** Gruppierte Verbraucher (z. B. „Heizung" mit Wärmepumpe + Heizstab) erscheinen im Sankey jetzt als eigener Balken in einer mittleren Spalte, der sich zu seinen Kindern verzweigt (Haus → Gruppe → Geräte); einzelne Lasten laufen wie bisher direkt von Haus zum Endpunkt. Ohne Hierarchie bleibt es ein flaches Diagramm. (Handy-Ansicht zeigt Gruppen vorerst als einzelne Balken.)
- **Verbraucherkarte aufgeräumt + Energiefluss klickbar.** Die Zeile „Leistung" steht jetzt direkt unter dem Namen (wichtigste Größe zuerst) und wird über den Stift bearbeitet (statt „Bearbeiten"-Knopf); sie zeigt kompakt den Sensor + die Zuordnung („Teil von …", „Rest von …", „Summe aus …"). Die Energie-Entität braucht keinen eigenen Namen mehr. Im Energiefluss öffnet ein Klick auf einen Verbraucher-Knoten (nicht Haus) direkt dessen Einstellungskarte. Der „Rest"-Knoten wird im Fluss zuverlässig aus der Hauslast berechnet.
- **„Rest der Leistung"-Knoten zeigt im Energiefluss jetzt den echten Rest.** Ein Knoten wie „Wohnung Ne" (Rest des Hauses) hat keinen eigenen Sensor — im Fluss-Diagramm blieb er darum bei 0 W ohne Linie. Jetzt übernimmt der Fluss für Rest-/Summen-Knoten die berechnete Leistung (Hauslast − gemessene Verbraucher) und zeichnet die Flusslinie. Solche Knoten werden außerdem nicht mehr in „Weitere Verbraucher" zusammengefasst, sondern als eigener benannter Bereich gezeigt.
- **Fehler behoben: Hierarchie-Zuordnung ging verloren, wenn ein Verbraucher auf „Rest der Leistung" stand.** Ein „Rest"-Knoten direkt unter „Haus" (ohne übergeordneten Zähler) ließ die interne Berechnung abstürzen — dadurch zeigte das Zuordnungs-Popup nur noch „Haus" und keine übergeordneten Verbraucher mehr. Solche Fälle werden jetzt sauber abgefangen (der Knoten fällt auf „eigener Sensor" zurück, mit Hinweis), die Auswahl funktioniert wieder.

- **Hierarchie-Zuordnung je Verbraucher (Editor).** In den **Komponenten** hat jetzt jedes Gerät im Leistungs-Block eine Zeile „Leistung & Zuordnung" mit **Bearbeiten**-Popup: dort wählt man die **Leistungsquelle** (eigener Sensor mit Entität · Summe der Kinder · Rest der Leistung) und den **übergeordneten Knoten** (Wurzel = „Haus", derselbe Name wie in den Diagrammen). So lassen sich z. B. Heizstab, Wärmepumpe und Wallbox unter einen gemeinsamen Knoten „Heizung"/„Zähler" hängen — auch reine Zähler-/Gruppenknoten **ohne** Stellglied sind auswählbar. Eine oder **mehrere** Leistungs-Entitäten werden jetzt **im selben Popup** gewählt (mehrere werden summiert — z. B. zwei als ein Gerät geregelte Wärmepumpen; das frühere separate Leistungs-Feld entfällt für diese Geräte); die aktuelle Zuordnung steht einzeilig an der Karte, falsch verdrahtete Zähler werden als Warnung angezeigt. (Gilt für alle Gerätearten inkl. Wärmepumpe.)
- **Verschachtelte Verbraucher im Energiefluss.** Sind Verbraucher einem übergeordneten Knoten zugeordnet, erscheinen sie im Fluss-Diagramm gebündelt unter diesem Knoten (z. B. „Heizung" mit Heizstab + Wärmepumpe) — aufklappbar wie schon „Weitere Verbraucher". Ohne konfigurierte Hierarchie bleibt die Darstellung unverändert.
- **Verbraucher-Einstellungen jetzt im Backup enthalten.** Die Konfiguration der „weiteren Verbraucher" (bisher in einer separaten `consumers.json`) wird beim ersten Start automatisch in den zentralen Einstellungs-Speicher überführt — damit wird sie ab jetzt auch mitgesichert und mit-wiederhergestellt. Die alte Datei bleibt unangetastet liegen; nichts geht verloren.
- **Verbraucher-Hierarchie (Grundlage).** Verbraucher können jetzt einem übergeordneten Knoten zugeordnet werden (z. B. Heizstab und Wallbox hinter einer gemeinsamen Messung, Geräte unter einem Unterzähler, Auto an Wallbox). SEA rechnet die Leistung je Knoten korrekt auf — gemessen, als Summe der Kinder oder als Rest unter einem Zähler — und zählt nichts doppelt; falsch verdrahtete Unterzähler werden erkannt und gemeldet. In dieser Version steckt die Grundlage im Hintergrund (Datenmodell + Auflösung); der Baum-Editor und die verschachtelte Anzeige folgen als nächstes.

## 0.8.5

- **Ausblick/Einsparung modellieren das Netzladen jetzt mit der PV-Schwelle.** Die Vorausberechnung fuhr die Wallbox bisher immer als „nur PV-Überschuss", auch wenn real „Laden aus dem Netz erlaubt" eingestellt ist — sie zeigte dadurch das Netzladen gar nicht und die PV-Schwelle blieb in der Prognose folgenlos. Jetzt übernimmt die Simulation die echte Lade-Betriebsart samt PV-Schwelle: nachts kein Netzladen, tagsüber ab der Schwelle — konsistent mit der Live-Regelung.
- **Wallbox-„PV-Schwelle" wirkt jetzt als Netzlade-Untergrenze.** Im Modus „Laden aus dem Netz erlaubt" lädt die Wallbox nur noch, wenn der verfügbare PV-Überschuss (über der Grundlast) die eingestellte PV-Schwelle erreicht. Damit bleibt der Netzanteil begrenzt (Netz ≈ Ladeleistung − Überschuss − Batterie): Bei z. B. 4 kW Schwelle, 11 kW Ladeleistung und 3,3 kW Batterie bleibt der Netzbezug ≈ 3,7 kW; unterhalb der Schwelle wird gar nicht aus dem Netz geladen. Eine nachrangige Last (Heizstab) hungert die höherpriore Wallbox nicht mehr unter die Schwelle. Bisher war die PV-Schwelle in diesem Modus wirkungslos (die Wallbox lud unabhängig vom PV-Überschuss).
- **Sicherheit: kein Netzladen der Wallbox bei unbekanntem Fahrzeug-SoC.** Ist für die Wallbox „Laden aus dem Netz erlaubt" aktiv und ein Ziel-SoC gesetzt, aber der Fahrzeug-SoC gerade **nicht lesbar** (z. B. direkt nach einem Add-on-Neustart, bevor Home Assistant die Fahrzeug-Zustände synchronisiert hat, oder wenn die SoC-Entität kurz „unavailable" ist), lädt SEA jetzt **nicht** aus dem Netz. Bisher konnte in diesem Fenster ein unbekannter SoC unkontrolliertes (Nacht-)Netzladen auslösen, das sich über den Ziel-SoC nicht stoppen ließ (Feldvorfall 13.07.: ein Neustart um 00:48 schaltete die Wallbox ein). Sobald der SoC wieder lesbar ist, greifen Ziel-SoC-Stopp und PV-Schwelle wie gewohnt.

- **Spar-Analyse: Wärmepumpen-COP jetzt korrekt bewertet.** Die WP-Anhebung (Warmwasser über die Wärmepumpe) wurde bisher wie resistive Wärme mit import÷COP bewertet — obwohl 1 kWh Strom in der WP **COP kWh Wärme** macht. Damit war die WP-Anhebung um den Faktor COP unterbewertet, und die Analyse riet fälschlich „lieber in die Batterie speichern". Jetzt zählt die WP-Anhebung mit dem vollen Bezugspreis (die WP erzeugt die Wärme so günstig, wie sie sonst aus dem Netz käme), der Heizstab weiter mit import÷COP — die effiziente WP schlägt den Heizstab, wie erwartet. Zusätzlich: Variante „Auto-Ziel-SoC auf 100 %", das Geräte-Tausch-Szenario **„Warmwasser über Wärmepumpe" vs. „über Heizstab"** (wenn beide WW machen — das eine Gerät an, das andere aus) und eine Kosten-Aufschlüsselung pro Variante (Tooltip: Bezug/Einspeisung/Wärme/WP-Anhebung/Auto + Batterie).

- **Einsparungs-Analyse (Vorschau) auf dem Detailgrad des Ausblicks — mit mehr Stellgrößen.** Die 24-h-Vorschau der Spar-Analyse simuliert jetzt dasselbe volle Modell wie der Ausblick: **Fahrzeug, WP-Anhebung und Batterie-Deckung** kommen mit, und alle simulierten Senken (v. a. die Wallbox) werden aus der Grundlast herausgerechnet — damit fällt der bisherige Phantom-Nachmittags-Verbrauch auch hier weg. Die €-Bewertung berücksichtigt zusätzlich die WP-Boost-Wärme und die ins Auto geladene Energie. Zusätzlich vergleicht die Analyse jetzt weitere **Prioritäts-Varianten**: „Auto zuerst/zuletzt laden" (Auto vor oder nach der Hausbatterie) und „WP-Anhebung bevorzugt/nachrangig" — so sieht man in €, ob eine andere Reihenfolge günstiger wäre. Der Rückblick spielt die tatsächlich aufgezeichneten Tage weiter nach (mit Batterie-Deckung).

- **Ausblick: Batterie deckt jetzt auch in der Simulation den Bezug.** Bisher hatte die Sim-Batterie die „Netzbezug-Deckung" nicht — jedes Defizit erschien sofort als „Netzbezug", obwohl die echte Batterie es (bis zur Reserve) abdeckt. Die Sim-Batterie übernimmt jetzt die Deckungs-Einstellung und die Reserve der echten Batterie, sodass Defizite korrekt als „Batterie deckt Bezug" (bis zur Reserve) und erst danach als „Netzbezug" erscheinen.

- **Ausblick: Wärmepumpen-Anhebung als eigene Phase.** Die Zeitraffer-Simulation umfasst jetzt auch die **Sollwert-Anhebung der Wärmepumpe** (thermisches Speicherladen): der echte Boost-Regler hebt im Ausblick den Heizkreis-Sollwert, wenn der Überschuss über der Schwelle hält, und die WP zieht dann Mehrleistung — als eigener Balken „…-Anhebung" im Strahl. Damit sind alle regelbaren Senken (Batterie, regelbare Last, Fahrzeug, WP-Anhebung) abgebildet.

- **Ausblick erscheint jetzt auch ohne separate regelbare Last.** Bisher brauchte die Zeitraffer-Simulation eine regelbare Batterie **und** eine zusätzliche modulierende Last — wer nur Batterie + Wallbox/Fahrzeug (und eine Wärmepumpe im Boost-Modus) hat, sah dauerhaft „Noch kein Tagesplan". Jetzt simuliert der Ausblick auch die reine Kombination Batterie + Fahrzeug. Ein ladbares Fahrzeug wird zudem korrekt als **Fahrzeug** erkannt (eigene Ladephase, Ziel-SoC-Stopp) statt als generische Last. Die Leer-Meldung nennt jetzt den echten Grund (fehlende PV-Prognose / keine regelbare Batterie / wird gerade berechnet).

- **„Aktuell"-Karte + Ausblick aufgeräumt.** Die Kachel **„Verbrauch"** (Hausverbrauch) erscheint jetzt genau dann, wenn sie zählt — bei Deckung aus der Batterie oder im Neutralbereich (PV deckt das Haus) — nicht beim Laden/Einspeisen. Ein Gerät, das eine Strategie nur noch **abgeschaltet hält** (z. B. „Wallbox: Ziel-SoC erreicht"), wird als Grund fürs Auslaufen kurz gezeigt, aber nicht mehr dauerhaft; ist eine Strategie danach ohne aktives Gerät, verschwindet sie aus der Leiste. Der Button **„Neu planen"** sitzt jetzt oben rechts in der Ausblick-Karte. Der irreführende Planer-Hinweis „Batterie nur teilweise aus PV planbar" entfällt — die Batterie (und das Fahrzeug) werden im Ausblick von der echten Engine simuliert, nicht mehr zusätzlich vom Planer als Aufgabe geführt.

- **Ausblick simuliert jetzt auch die Wallbox/das Fahrzeug.** Die Zeitraffer-Simulation der echten Regelung umfasst nun die Wallbox — sowohl **modulierend** (Ladeleistung folgt dem Überschuss) als auch **geschaltet** (an/aus, bei Bedarf mit **Batterie-Entladung als Ladeunterstützung**, sobald genug PV da ist). Weil es die echte Logik ist, stimmen „Auto lädt erst ab Überschuss-Schwellwert" und der Stopp bei erreichtem Ziel-SoC von selbst; im Zeitstrahl erscheint eine eigene **Fahrzeug-Phase**. Ist das Auto gerade **nicht angeschlossen**, nimmt der Ausblick an, es hängt ab jetzt an der Wallbox (mit Hinweis „bitte rechtzeitig anschließen") — per Klick lässt sich diese Annahme verwerfen, dann wird der Ist-Zustand ohne Fahrzeug simuliert.

- **Ausblick-Zeitstrahl: kompaktere Rand-Labels, 5-Minuten-Zeiten.** Der erste Balken zeigt nur „bis HH:MM", der letzte nur „ab HH:MM" (statt des ganzen Intervalls, das an den Rändern ohnehin offen ist). Alle Uhrzeiten auf volle 5 Minuten gerundet.

- **Ausblick: aktueller Zustand + lückenloser Zeitstrahl.** Ganz oben steht jetzt „Jetzt aktiv: … (voraussichtlich bis ~HH:MM)", und die laufende Phase ist im Strahl hervorgehoben. Ruhige Zeitfenster, in denen die PV gerade den Verbrauch deckt (weder Laden noch Bezug), erscheinen als eigene Phase „Eigenverbrauch" — der Strahl hat dadurch keine Löcher mehr.

- **Ausblick-Zeitstrahl als Wasserfall.** Jede Strategie-Phase steht jetzt in einer eigenen Zeile, zeitlich versetzt, mit Klartext-Label und Uhrzeit daneben (oder im Balken). Die gerade laufende Strategie beginnt bei „jetzt", ist hervorgehoben und mit „jetzt aktiv" markiert — so sieht man auf einen Blick, wie lange sie voraussichtlich aktiv bleibt und was danach kommt.

- **Karte „Ausblick" mit Strategie-Zeitstrahl (aus der echten Regelung).** Statt einer nachgebauten Näherung fährt SEA die **echte Regel-Engine im Zeitraffer** über den Prognosetag (PV-Prognose + gelerntes Verbrauchsprofil des Hauses, vom aktuellen SoC aus) und zeichnet die dabei getroffenen Entscheidungen als **Balken-Zeitstrahl**: wann die Batterie lädt, wann eine regelbare Last (z. B. Heizstab) den Überschuss bekommt, ab wann die Batterie den Bezug deckt und ab wann Netzbezug erwartet wird — plus die Planer-Fenster für Auto/Verbraucher/WW-Anhebung. Weil es dieselbe Logik wie die Live-Regelung ist, stimmen alle Randbedingungen (z. B. „Auto erst ab Überschuss-Schwellwert") von selbst. Kurze Textzeilen fassen zusammen, ab wann Batterie-Deckung bzw. Netzbezug beginnt. Reine Vorschau — die 10-s-Regelung bleibt die letzte Instanz.

- **Einheitliche Karten-Gliederung auf allen Seiten.** Jeder Abschnitt sitzt jetzt in einer gerahmten Karte mit größerer Überschrift (ohne Trennstrich) — auch Verlauf („Leistung & Prognose", „Weitere Messgrößen"), Einsparung („Ergebnis", „Energiebilanz im Zeitraum", „Analysen") und Strategien. Die **Info-Kacheln** sind neu gesetzt: Überschrift oben linksbündig, Wert mit Einheit darunter rechtsbündig, beide gleich groß (statt winziger Beschriftung unter einem riesigen Zahlenwert).

- **Drei abgesetzte Karten.** „Aktuell", „Ausblick" und „Energiebilanz" sind je eine große, gerahmte Karte mit Titel und Inhalten (Strategien + Info-Kacheln bzw. Plan bzw. Balken) darin — visuell klar getrennte Blöcke.

- **Dashboard aufgeräumt.** Direkt unter dem Diagramm eine Karte **„Aktuell"** mit den aktiven Strategien und dazu passenden Mini-Karten der *beteiligten* Größen: alle Leistungen > 200 W, Batterie- und (falls beteiligt) Fahrzeug-SoC, und die Temperaturen von Heizkreisen mit aktiver Anhebung. Die generischen KPI-Kacheln und die Rubrik „Aktive Steuerung" entfallen (waren redundant zur Strategie-Anzeige). Die **Energiebilanz (heute)** zeigt Autarkie- und Eigenverbrauchsquote als Balken über den kWh-Flüssen. Auf dem Handy ist das **Sankey** weniger stark gespreizt (Äste fächern über eine zentrierte Breite statt bis an die Ränder).

- **Aktive Strategien unter der Grafik.** Direkt unter dem Fluss-/Sankey-Diagramm zeigt eine farbig hinterlegte Leiste, welche Strategien gerade **operativ** sind und welches Gerät sie deswegen wie ansteuern — z. B. „PV-Überschuss → Batterie: regelbar 1560 W", „Batterie deckt Netzbezug → Entladung 580 W", „WP-Anhebung → Warmwasser +10 K → 60 °C". Farbe je Strategie wie im Verlaufs-Band.

- **Tagesplaner (Anzeige).** Neue „Heute geplant"-Übersicht: aus PV- und Preis-Prognose plant SEA die besten Zeitfenster für **Batterie**, **Auto** (mit Abfahrts-Deadline aus der Fahrzeug-Konfig — reicht die PV nicht, wird bis dahin das günstigste Netz eingeplant) und **einplanbare Verbraucher** (Waschmaschine/Spüler/Trockner). Priorität je Senke kommt aus der bestehenden Prioritäts-Liste. Verbraucher aktivierst du per Checkbox „In Tagesplanung einbeziehen"; auf dem Dashboard erscheint dann je Gerät ein Schalter „einplanen" — Energie und Dauer werden aus der **Leistungshistorie** des Geräts abgeleitet (keine Laufdaten → wird übersprungen, kein geratenes Profil). Button „Neu planen" für sofortige Neuberechnung. **Reine Anzeigestufe** — die 10-s-Regelung bleibt unverändert die letzte Instanz.

- **Kein Fehl-Start der WP-Anhebung durch Sensor-Transienten.** Die PV-Überschuss-Anhebung (thermisches Speicherladen der Wärmepumpe) startet erst, wenn der verfügbare Überschuss ~1 min anhält. Ein kurzer Ausreißer der WP-Leistung — z. B. wenn ein Heizstab die aus dem Zähler abgeleitete WP-Leistung beim Schalten transient springen lässt — löst die langsame thermische Anhebung nicht mehr aus. Halten und Beenden einer laufenden Anhebung bleiben unverändert reaktiv.

- **Strompreis-Chart spannt über den ganzen Zeitraum.** Beide Preislinien (eigener Tarif + Börse) reichen jetzt bis an beide Fenster-Ränder, statt am ersten/letzten Datenpunkt zu stoppen. Der Randwert ist der zuletzt *aktive* Preis (Stufenpreis korrekt gehalten, HT/NT-fähig über einen Carry-in-Punkt am Fensterstart). Damit wird auch bei starkem Hineinzoomen (Fenster < ~15 min zwischen zwei Preisänderungen) weiterhin eine gültige Linie gezeichnet statt nichts.

- **Kein Phantom-„PV-Überschuss" nachts.** Fällt nachts eine Last schlagartig ab, las SEA durch Sensor-Zeitversatz kurz einen Netz-Export, der größer war als die Batterie-Entladung — und wertete das als PV-Überschuss (kurzer Wechsel der Strategie auf „PV-Überschuss" samt kleinem Lade-Impuls in die Batterie). PV-Überschuss ist jetzt physikalisch auf die PV-Produktion begrenzt: bei PV ≈ 0 kann die Modulation nur zurückfahren, nie hochfahren — kein Phantom-Flip und keine Phantom-Ladung mehr. Grid-Laden (Tarif/Optimierer) bleibt unberührt.

- **Vollständigere Entscheidungs-Logs.** Jede Start/Stopp- und Richtungsentscheidung (Wechsel von/zu 0) steht jetzt im Log — auch wenn der Schreibvorgang gerade gedrosselt ist oder im Fehler-Backoff steckt (das war bisher unsichtbar und verbarg z. B. ein Zurücknehmen der Batterie-Deckung). Jede Batterie-Entlade-Entscheidung nennt zusätzlich den Grund und die Eingänge (warum 0 W bzw. warum geregelt). Log-Aufbewahrung erhöht.

- **Schnelleres Ausregeln bei plötzlichem PV-Einbruch.** Bricht die PV-Leistung während des Batterie-Ladens plötzlich ein (Wolke), wird die Ladung jetzt schneller zurückgenommen (asymmetrisch: runter schnell, rauf unverändert). Deutlich kleinere Bezugs-Spitzen — ohne die Schreibrate zur Batterie zu erhöhen. Im Replay der Aufzeichnung: Import −77 %, Spitze 4,4 → 1,8 kW.
- **Strategie-Status: Leerlauf zählt nicht mehr als operativ.** Eine Strategie, die nur einen Ruhewert neu setzt (z. B. „PV-Überschuss" mit Ladeleistung 0 nachts), erscheint jetzt korrekt als „aktiv" statt „operativ" — der operative Balken zeigt nur noch echte Eingriffe.
- **Strategie-Aktivierung entkoppelt & vereinheitlicht.** Jede Grid-/Batterie-Strategie (Batterie deckt Netzbezug, Bezugs-/Einspeise-Deckel, Notstrom-Reserve, Batteriepflege, Regeln) läuft jetzt unabhängig über ihren EIGENEN Schalter statt versehentlich am PV-Überschuss-Hauptschalter zu hängen — der Abschalten von PV-Überschuss legt sie nicht mehr still. Die Aktivierung liegt in einer einzigen deklarativen Tabelle (weniger Fehlerquellen).
- **Batterie-Konflikte prioritätsbewusst aufgelöst.** Bei gleichzeitigem Lade- und Entlade-Wunsch gewinnt die höherpriore Pflicht (z. B. Einspeise-Begrenzung vor Arbitrage-Entladung); eine harte Netzanschluss-Grenze wird als Untergrenze erzwungen, statt kurzzeitig überschritten zu werden.

- **Sankey mobil wieder lesbar.** Auf dem Handy ist der Haus-Kern jetzt kompakt und zentriert, die Quellen- und Verbraucher-Äste spreizen sich über die volle Breite und schwingen wieder zur Seite (statt senkrecht gerade zu laufen).

- **Einheitliche Linien-Icons statt Emojis.** Fluss-Ansicht, Sankey und das Tagesplan-Panel nutzen jetzt ein durchgängiges Linien-Icon-Set (Netz-Mast, Auto, Heizstab, Wärmepumpe, PV, Batterie, Haus, Verbraucher, Kalender) — plattformunabhängig statt Emoji. Der Netz-Kreis wird wieder gefüllt gezeichnet, und in aufgeklappten Unterkreisen ist die Leistung vertikal zentriert.

## 0.8.4

- **„Batterie deckt Netzbezug" läuft unabhängig vom PV-Überschuss-Schalter.** Die Batterie-Entladung zur Netzbezug-Deckung (und die Netzanschluss-Grenze) war fälschlich an den Hauptschalter „PV-Überschuss: Eigenverbrauch und Speicherung" gekoppelt. Wer PV-Überschuss abschaltete, legte damit unbeabsichtigt auch die Batterie-Deckung still — der Speicher stand still und das Haus bezog alles aus dem Netz, obwohl „Batterie deckt Netzbezug" aktiv war. Beide Strategien folgen jetzt ihrem eigenen Schalter; nur die batterie­gestützten Schaltlasten bleiben an den PV-Überschuss gebunden.

- **Netzbezug-Deckung gedämpft (kein Pendeln nachts).** Die Entladeleistung folgt dem Netzbezug jetzt über eine gedämpfte Regelung statt in einem Sprung auf den vollen Bezug. Ein zu großer Sprung konnte unter zeitversetzten Messwerten kurz überschießen, scheinbar einspeisen und die Überschuss-Regelung dagegen laden lassen — ein Lade-/Entlade-Pendeln. Die Dämpfung konvergiert ohne Überschwingen.

- **Version im Log beim Start.** Beim Add-on-Start wird die laufende Version einmal ins Log geschrieben — so ist im Log direkt ersichtlich, welche Version gerade läuft.

- **„Batterie deckt Netzbezug" nur operativ bei echter Entladung.** Das Halten der Batterie in
  Ruhe (0-Kommandos, während die PV das Haus deckt) gilt nicht mehr als operativ — der Balken
  zeigt jetzt nur die Zeiten echter Entladung.
- **Preis-Chart durchgängig.** „Mein Tarif" wird bis zum Fensterrand gezeichnet (der Zukunftspreis
  ist bekannt: statisch/HT-NT aus dem Modell, dynamisch aus der Preisprognose); die Börsenlinie
  hält den letzten veröffentlichten Wert bis zum Rand.

- **Weniger Log-Rauschen.** Die Tagesplan-Diagnosezeilen (kein Plan / Prognose-Slots) stehen jetzt nur noch auf Debug-Ebene; ein tatsächlich geplantes Anhebungs-Fenster wird wie bisher als Entscheidung geloggt.

- **Strategien starten zugeklappt.** Beim ersten Öffnen sind alle Strategie-Karten eingeklappt.

- **Hotfix: UI startete nicht.** Die neue gemeinsame Haus-Farbkonstante wurde nach der Serie
  deklariert, die sie nutzt — das brach beim Laden das gesamte UI-Skript (weiße/hängende Seite).
  Behoben; ein neuer automatischer Test fängt „Konstante vor Deklaration verwendet" künftig ab.

- **Haus überall cyan.** Die cyane Haus-Farbe des Sankey gilt jetzt auch im Fluss-Diagramm (Kreis)
  und im Verlauf (Serie „Haus") — eine gemeinsame Farbkonstante, konsistent über alle Ansichten.
- **Batterie-Plan bei voller Batterie.** Ist die Batterie bereits am Ziel-SoC, zeigt das Dashboard
  „Batterie bereits voll" statt einer sinnlosen Uhrzeit-Prognose.

- **Sankey wieder mit geschwungenen Bändern.** Die Kurven sind zurück (waren beim
  Erhaltungs-Fix verloren gegangen) — Quell-/Senken-Knoten stehen mit Abstand, die Bänder setzen
  am kompakten Haus-Balken lückenlos an; Breiten summieren sich weiterhin exakt, Farben kräftig.
- **Tagesplan auf dem Dashboard.** Die Prognose-Vorschau (Anhebungs-Fenster, Batterie-Vollzeit)
  steht jetzt als eigenes Panel „Heute geplant" über der aktiven Steuerung, nicht mehr in der
  Anhebungs-Strategiekarte (dort bleibt nur der WP-Starts-Zähler).
- **Kürzerer Eigenverbrauchs-Text.** Die Beschreibung der PV-Überschuss-Strategie ist auf zwei
  Zeilen gekürzt; die Details stehen im ℹ.

- **Sankey-Diagramm korrigiert und aufgefrischt.** Die Beitragsbreiten summieren sich jetzt exakt
  zur Gesamtbreite (links wie rechts) — die frühere Mindestbreite pro Fluss hatte die Erhaltung
  gebrochen. Bänder liegen lückenlos aneinander, Farben sind kräftiger (weniger grau), das Haus
  ist cyan; überlappende Beschriftungen kleiner Flüsse werden entzerrt.

- **Batterie ruht bei aktivem PV-Überschuss.** Die Netzbezugs-Deckung entlädt nicht mehr, während
  die PV das Haus deckt: Ein Totband (200 W) plus eine „PV deckt Haus"-Sperre verhindern, dass eine
  volle Batterie kleine Netz-Schwankungen um Null mit sinnlosem Mikro-Zyklen (und Über-Entladung in
  die Einspeisung) beantwortet. Echte Defizite (abends, Lastspitzen) werden weiterhin gedeckt.

- **Entity-Picker für die PV-Prognose.** Die PV-Prognose-Entität (Solcast o. Ä.) wird jetzt über
  denselben Auswahl-Dialog gewählt wie die Preis-Entität, statt sie als Text eintippen zu müssen.
- **„Sollwert unbekannt"-Hinweis nur noch im Log.** Der rein kosmetische Hinweis (Sollwert-Entität
  ohne lesbaren Zustand) steht nicht mehr im Hinweise-Panel — Regelung und Verlauf laufen ohnehin;
  er wird jetzt einmalig ins Log geschrieben.

- **Bilanz-Kontur durchgehend am Nulldurchgang.** Grün (Einspeisung) und Rot (Bezug) treffen sich
  jetzt am exakten, interpolierten Nulldurchgang — die Randlinie läuft sauber durch die Nulllinie,
  statt in der jeweils anderen Phase flach auf der Achse weiterzulaufen.
- **Fix: Bilanz-Flächen widersprachen sich.** Überschuss und Bezug konnten gleichzeitig
  erscheinen (Grün kam vom Regler-Signal, das eine ladende Batterie als verfügbaren Überschuss
  zählt; Rot vom echten Netzbezug). Beide Flächen leiten sich jetzt aus einer Größe ab — der
  Netzbilanz: Grün = echte Einspeisung, Rot = echter Bezug, nie gleichzeitig.
- **Tagesplaner (Anzeige).** SEA plant alle 15 Minuten das beste Prognosefenster für die
  Warmwasser-Anhebung (Länge = typische Ladedauer) und schätzt, wann die Batterie voll ist.
  Sichtbar auf der Anhebungs-Karte („heute geplant 12:30–14:00") und als gestricheltes Band
  auf der Strategie-Timeline — die Steuerung bleibt in dieser Stufe bewusst unverändert
  (erst nach ein paar Tagen Beobachtung greift der Plan in die Starts ein).

## 0.8.3

- **Prognose-Gate mit einstellbarer Ladedauer & für bindende Schaltlasten.** Die Wärmepumpe hat
  jetzt das Feld „Anhebung: typische Ladedauer" (Standard 90 min) — es bestimmt das Prognosefenster
  für den Start. Dasselbe Gate gilt für geschaltete Lasten, die sich beim Start binden (nicht
  unterbrechbar oder min. Laufzeit ≥ 30 min): gestartet wird nur, wenn die Prognose ihre Laufzeit
  trägt. Frei regelbare und unterbrechbare Lasten bleiben rein reaktiv; Deadlines gehen immer vor.
- **Anhebung startet prognosebasiert.** Der Start braucht zusätzlich zum aktuellen Überschuss
  eine tragfähige Prognose über die nächsten ~90 Minuten — kein Anfahren mehr am kurzen PV-Peak,
  wenn die eigentliche Heizphase ins Prognose-Tal fiele. Ohne Prognose gilt das bisherige
  Verhalten; laufende Anhebungen beendet weiterhin nur die gemessene Realität.
- **Bilanz als Flächen im Hintergrund.** Überschuss (grün) und Bezug (rot) füllen jetzt dezent
  gesättigt die Fläche zur Nulllinie, mit hauchdünner Kontur — alle anderen Kurven zeichnen
  darüber. Die separate „Netz"-Kurve entfällt (Bezug = rote Fläche, Einspeisung steckt im
  Überschuss); im CSV-Export bleibt der Netzwert enthalten.
- **Bezug-Kurve rückwirkend & ruhende Sensoren sichtbar.** Die rote Bezug-Kurve der Bilanz wird
  aus dem (schon immer vorzeichenbehaftet aufgezeichneten) Netzwert abgeleitet und funktioniert
  damit für die gesamte Historie. Sensoren ohne Änderung im Zeitfenster (z. B. Tanktemperatur in
  kurzen Fenstern) zeichnen jetzt eine gehaltene Linie statt eines unsichtbaren Einzelpunkts.
- **Regler berücksichtigt die Abtastzeit.** Aktoren, die nur alle N Takte geschrieben werden
  (Batterie-Schreibintervall), integrierten bisher N-mal langsamer pro Zeit — die Regeldynamik
  hing am Schreibintervall. Der Integral-Schritt wird jetzt auf Zeit normiert (und bleibt hart
  am realen Rest-Export gekappt): gleiche Rampe, egal ob alle 10 oder alle 30 s geschrieben wird.
- **Verlauf zeigt jetzt die Bilanz zweifarbig.** Aus „Überschuss" wird die vorzeichenbehaftete
  Bilanz: Überschuss grün, Netzbezug rot — zwei Legenden-Einträge, einzeln schaltbar.
- **SEA zeichnet die eigenen Sollwert-Kommandos auf.** Sollwert-Entitäten ohne lesbaren Zustand
  (z. B. Template-Zahlen, die „unknown" liefern) zeigten leere Verläufe — jetzt zeichnen Verlauf
  und Export die von SEA tatsächlich geschriebenen Werte (erfolgreiche Writes, mit Aufbewahrung).
- **Charts aufgeräumt.** Detail-Charts ohne Daten im Zeitfenster werden ausgeblendet (die
  Wertezeile bleibt); der Preis-Chart zeigt „Mein Tarif" auch in kurzen Zeitfenstern (feinere
  Auflösung + Stufen-Verlängerung bis zum Fensterrand).
- **Fix: Netzbezugs-Deckung kämpft nicht mehr gegen das Überschuss-Laden.** Bei PV-Überschuss
  (oder ladender Batterie) hält sich die Deckung jetzt strikt zurück — vorher konnte sie
  selbstverursachten Netzbezug „decken" und die Batterie in ein Voll-Lade/Entlade-Pendeln
  treiben (jeder Schreibzugriff hebt auf manchen Wechselrichtern die Gegenrichtung auf).
  Simulations-Szenario verankert: bei Überschuss nie eine Entladung, die Batterie lädt.
- **Langsame Geräte-Antworten sind keine Fehler.** Manche Geräte bestätigen Sollwert-Schreibungen
  erst nach vielen Sekunden; SEA wartet jetzt bis 35 s je Schreibvorgang, statt einen langsamen,
  aber erfolgreichen Write als Fehler zu werten. Ein wirklich totes Gerät bremst höchstens kurz
  und wird danach gedrosselt erneut versucht — schnelle Geräte merken von alledem nichts.
- **Sollwert-Wächter für Speicher.** Viele Batterien halten ihren letzten Sollwert, bis ein neuer
  ankommt — geht die Rückstellung verloren, läuft das Gerät gegen den aktuellen Befehl weiter
  (schlimmstenfalls entlädt es sich ins Netz). SEA vergleicht deshalb laufend den gemessenen
  Batteriefluss mit dem kommandierten Wert; weicht er länger als 2 Minuten deutlich ab, wird der
  Befehl mit Vorrang neu geschrieben und eine Warnung geloggt.
- **UI-Updates greifen sofort.** Die Oberfläche wird mit No-Cache-Header ausgeliefert — nach einem
  Add-on-Update kann der Browser nicht mehr ein altes UI-Skript mit der neuen API mischen
  (Geisterkarten/tote Buttons; bisher half nur Strg+F5).
- **Strategien orthogonal aufgeräumt.** Neue Ziel-Strategie „Batterie deckt Netzbezug": SEA
  entlädt die Batterie zur Deckung des Hausverbrauchs — nötig für Wechselrichter im manuellen
  Modus (z. B. sonnen unter SEA-Steuerung), je Batterie zuschaltbar. Peak-Shaving und
  Einspeise-Limit sind zu EINER Karte „Netzanschluss-Grenzen (Pflichten)" zusammengefasst;
  Notstrom-Reserve und Pflege-Vollladung wohnen jetzt als Parameter an der Batterie-Karte.
- **Ein gemeinsames Entlade-Budget.** Die Batterie-Unterstützung je Verbraucher ist nur noch ein
  Häkchen (statt lokaler Watt-Werte): das Budget wird zentral in der Reihenfolge der
  Prioritätenliste verteilt — eine höher priorisierte Wallbox darf das volle Budget beanspruchen,
  um zu starten; doppelt gezählt wird nie. Haus-Grundlast wird physisch immer zuerst gedeckt.
- **Zahnrad-Buttons springen zum aufgeklappten Gerät.** Alle ⚙-Buttons öffnen jetzt auf der
  Komponenten-Seite auch die Kategorie-Karte, klappen das Gerät auf und scrollen dorthin.
- **Anhebungs-Häkchen synchron.** Das Enable der Anhebungs-Strategie und das Häkchen der
  Wärmepumpe in der Prioritätenliste spiegeln sich jetzt gegenseitig — zwei Häkchen, eine
  Bedeutung, kein Widerspruchszustand mehr.
- **Wärmepumpen-Anhebung jetzt mit echter Priorität.** Die WP steht in der Prioritätenliste
  (auch ohne Steuer-Entität): Für den Start zählt der verfügbare Überschuss = Rest-Export plus
  die Leistung tiefer priorisierter Verbraucher (z. B. Heizstab) — die weichen automatisch,
  sobald der Verdichter anläuft. Teilnehmer oberhalb (z. B. Batterie) behalten ihre Leistung.
- **Strategien-Seite aufgeräumt.** Karten auf max. 2 Zeilen gekürzt (Details im ⓘ), WP-Strategie
  direkt nach dem Eigenverbrauch einsortiert, Zähler kompakt, Zahnrad-Button auch bei der
  Absenkung; Baselines kurz benannt (u. a. „PV-Volleinspeisung") für schmale Displays.
- **Anhebungs-Strategie: Anzeige & Bedienung.** Die Karte zeigt „operativ", solange eine
  Anhebung/Absenkung tatsächlich aktiv ist (nicht nur im Schreibmoment), listet die Wärmepumpen
  mit dem üblichen ⚙-Button zu den Geräte-Einstellungen (statt Text-Button) und erklärt die
  Schwellen-Logik: Sie misst den Rest-Überschuss nach den anderen Verbrauchern; läuft die WP,
  weicht der Heizstab automatisch zurück.
- **Spar-Analyse flutet das Log nicht mehr.** Die interne Simulation (echte Regel-Engine gegen
  ein Modell) schrieb ihre simulierten Entscheidungen ins echte Entscheidungs-Log — sie sah aus
  wie reales Schalten einer Entität „number.hz". Simulations-Läufe loggen jetzt nur noch auf
  Debug-Ebene; an Home Assistant geschrieben hat die Simulation nie.
- **Hotfix: UI startete in beta.22 nicht** („verbinde…" blieb stehen). Ein Zeilenumbruch war in
  einen Bestätigungstext des neuen Backup-Dialogs geraten und brach das UI-Skript. Ein neuer
  automatischer Test prüft das Inline-Skript jetzt auf genau diese Fehlerklasse.
- **Regelung bleibt bei hängenden Geräten flüssig.** Ein Gerät, dessen Integration nicht antwortet,
  bremste den 10-Sekunden-Regeltakt auf
  ~1 Zyklus/Minute aus. Jetzt: hartes Zeitlimit je Websocket-Befehl (30 s) und je Schreibvorgang
  im Zyklus (15 s), und nach 3 Fehlversuchen in Folge wird der Aktor 2 Minuten pausiert statt
  dauerhaft gehämmert — die übrige Regelung (ELWA, Verbraucher) läuft im Takt weiter.
- **Backup & Wiederherstellung der Einstellungen.** Grundeinstellungen → „Sicherung & Diagnose":
  alle Einstellungen + Komponenten-Konfiguration als lesbare/editierbare JSON-Datei herunterladen
  und wieder einspielen (vorher wird automatisch gesichert). Zusätzlich täglich ein automatisches
  Backup nach `backups/` (die letzten 14 bleiben). Backups sind versionstolerant: unbekannte Felder
  werden ignoriert, fehlende mit Standardwerten ergänzt.
- **Dauerhaftes, herunterladbares Log.** SEA schreibt zusätzlich ein rotierendes Logfile
  (`logs/sea.log`, überlebt Neustarts und Updates — das Supervisor-Log tat das nicht) und bietet es
  in „Sicherung & Diagnose" zum Download an. Für Support: Log + Backup + CSV-Export beilegen.
- **Heizkreis-Absenkung bei Abwesenheit.** Zweiter Arm der Absenkungs-Strategie: je Heizkreis
  eine Absenkung in K (gleiche Wert+aktiv-Logik wie die Anhebung), gesenkt wird erst nach
  einstellbarer Abwesenheitsdauer aller Personen (Standard 8 h), Rückkehr stellt sofort zurück.
  Bei langer Abwesenheit dominiert die Absenkung die Anhebung; Warmwasser ohne Absenkung lädt
  weiter aus der Sonne.
- **Zähler für zusätzliche WP-Starts.** Die Anhebungs-Karte zeigt, wie oft SEA die Wärmepumpe
  aus dem Stillstand gestartet hat (heute/gesamt) — Anhebungen bei laufender Pumpe verlängern
  nur den Lauf und zählen nicht. So ist der Verschleiß-Effekt belegbar.
- **Strategien zeigen echte Voraussetzungen.** Peak-Shaving, Einspeise-Limit, Notstrom-Reserve,
  Batteriepflege und Optimierer sind nur noch „verfügbar", wenn die nötigen Aktoren existieren
  (steuerbare Batterie, Netzleistung) — vorher erschienen sie auch auf Instanzen ohne PV/Batterie.
- **Anhebung je Heizkreis pausierbar.** Neben dem Anhebungs-Feld gibt es ein „aktiv"-Häkchen
  (klickbar erst bei Anhebung > 0): die Einstellung bleibt erhalten, wird aber nicht ausgeführt —
  z. B. Heizkreise im Sommer. Wird ein Kreis mitten in einer Anhebung pausiert oder der Hub
  gelöscht, stellt SEA den Sollwert trotzdem zuverlässig zurück (kommandierter Boost-Wert wird
  jetzt mit-persistiert).
- **Wärmepumpen-Karte entrümpelt.** Die Steuerung-Radios (schalten/Sollwert) erscheinen nur noch
  im Expertenmodus, solange keine Steuerung konfiguriert ist — für Anhebung und SG-Ready sind sie
  nicht nötig. Das Anhebungs-Feld gibt es nur bei Heizkreisen mit Sollwert-Entität (leer/0 = aus,
  das Feld ist der Enable); die Anhebungs-Parameter der Wärmepumpe erscheinen erst, wenn
  mindestens ein Heizkreis eine Sollwert-Entität hat.
- **Solltemperatur-Anhebung bei PV-Überschuss (Wärmepumpe).** Das Software-Gegenstück zu SG-Ready,
  für jede Wärmepumpe mit stellbaren Heizkreis-Zieltemperaturen (climate/water_heater/number):
  je Heizkreis eine Anhebung in K (Warmwasser z. B. +10 K, Heizkreis +2 K), je Wärmepumpe
  Überschuss-Schwelle, Mindesthaltezeit und max. Anhebungen/Tag — konfiguriert an der
  Komponenten-Karte, funktioniert auch ohne Steuer-Entität. Rückstellung garantiert (Zustand
  wird persistiert, auch über Neustarts), manuelle Sollwert-Änderungen gewinnen, geschrieben
  wird nur bei Übergängen (schonend für Cloud-APIs wie myVAILLANT).
- **Schalt-Verbraucher können „selbstbeendend" sein.** Für Hersteller-Boosts (z. B. Vaillant
  Warmwasser-Boost, Quick Veto): SEA schaltet nur ein, das Gerät beendet den Lauf selbst —
  SEA sendet nie Aus.
- **Heizkreis-Solltemperaturen in Verlauf & Export.** Die Zieltemperatur von climate-/water_heater-
  Entitäten steckt in den Attributen (der Zustand ist nur ein Modus) — Verlaufs-Plots und CSV-Export
  lesen sie jetzt aus und zeigen die Soll-Kurven der Heizkreise statt leerer Spalten.
- **Heizkreis-Sollwert akzeptiert water_heater-Entitäten.** Home Assistant bildet
  Warmwasserkreise (z. B. Vaillant) als eigene Domain `water_heater` ab — die Sollwert-Auswahl der
  Heizkreise bot bisher nur `climate`/`number` an.
- **COP-Eingabe an der Wärmepumpen-Komponente.** Das Feld „COP / JAZ (Warmwasser)" steht jetzt auf
  der Komponenten-Karte der Wärmepumpe (Einrichtung) — damit funktioniert es auch für eine rein
  gemessene, nicht steuerbare Wärmepumpe, die in der Strategien-Geräteliste gar nicht auftaucht.
- **Überschuss-Senke: Bewertung folgt dem Senkentyp.** Die Baseline bewertet aufgenommene Energie
  jetzt konsistent mit dem Kostenmodell der Spar-Analyse: Auto = ersetzt Netzbezug 1:1
  (Bezugspreis − Einspeisung), Heizstab = ersetzt Wärmepumpen-Wärme (Bezugspreis ÷ COP −
  Einspeisung, kann negativ sein). Der Senkentyp-Schalter setzt Leistung und Bewertung; die
  Info-Tabelle zeigt die angewandte Bewertung.
- **Einsparung: Baseline „Dynamischer Tarif" rechnet mit echten Börsenpreisen.** Statt des
  synthetischen Drei-Block-Tarifs verwendet die Baseline jetzt die echten EPEX-Stundenpreise des
  Zeitraums (effektiv, wie im Börsen-Vergleichstarif konfiguriert); „günstig" fürs Netzladen ist das
  untere Preis-Quartil des Fensters. Die drei Preisregler bleiben als Fallback, wenn die Börse nicht
  erreichbar ist — die Info-Tabelle zeigt, welche Preisbasis tatsächlich galt.
- **Börsen-Vergleichstarif: Aufschlag jetzt NETTO.** Klarere Standard-Darstellung:
  Effektivpreis = (Börsenpreis + **Aufschlag netto**) × (1 + MwSt) — die MwSt wird auf die Summe
  gerechnet, wie bei realen dynamischen Tarifen (Default: 14,5 ct netto, 19 %).
- **Börsen-Vergleichstarif.** Die Spar-Analyse kann jetzt mit einem realistischen dynamischen Tarif
  rechnen, auch ohne eigenen dynamischen Vertrag: **EPEX-Börsenpreis** (öffentliche
  aWATTar-Marktdaten, auch historisch) **× MwSt + Aufschlag** (Netzentgelte/Abgaben/Anbieter —
  konfigurierbar unter Tarife im Experten-Modus, Default 19 % / 17 ct). Preisbasis-Auswahl im
  Analyse-Panel („Meine Tarife" / „Börsenpreis + Aufschlag"); Wärme- und Restwert folgen dem
  Börsen-Mittel des Zeitraums. Ohne erreichbare Börsendaten verweigert die Rechnung, statt zu raten.
- **Preis-Chart im Verlauf.** Neues Diagramm „Strompreis (ct/kWh)" unter den Strategien: der eigene
  (aufgezeichnete) Tarifpreis und der Börsen-Vergleichstarif im selben Zeitfenster — inklusive der
  bereits veröffentlichten Day-Ahead-Stunden von morgen. Zoombar wie die anderen Charts.
- **Fix II: Anfahr-Sprung holt auch belegte Leistung zurück.** Hielt ein niedriger priorisierter
  Verbraucher (Heizstab) den Überschuss bereits, blieb der freie Export unter der
  Batterie-Mindestleistung und der Sprung zündete nie — obwohl die Leistung der Batterie zusteht.
  Der Sprung zählt jetzt die zurückholbare Leistung niedrigerer Prioritäten mit; die Übergabe
  passiert im selben Takt ohne Netzbezug. (Replay des Vorfalls: Batterie Ø 845 W statt 0.)
- **Fix: Batterie fährt jetzt auch bei kleinem Überschuss an (Anfahr-Sprung).** Wechselrichter wie die
  sonnen ignorieren Ladesollwerte unter ihrer Mindestleistung (~650 W). Der gedämpfte Regler-Schritt
  (20 % des Überschusses) blieb darunter — die Batterie kam nie ins Laden, der Heizstab bekam alles.
  Ist an der Batterie die **min. Leistung** gesetzt und der echte Rest-Überschuss deckt sie, startet
  SEA jetzt direkt mit der Mindestleistung (ohne Netzbezug) und regelt dann normal weiter. Neuer
  Dashboard-Hinweis, wenn eine regelbare Batterie ohne Mindestleistung konfiguriert ist.
- **Strategie-Einstellungen bei den Strategien.** „Lade-Vorrang bis SoC" steht jetzt in der
  PV-Überschuss-Karte, die Peak-Shaving-**Zeitfenster** direkt in der Peak-Shaving-Karte (Strategien-
  Seite) — die Grundeinstellungen enthalten keine Strategie-Parameter mehr. Die frühere Karte
  „PV-Überschuss & Speicher" heißt jetzt „Regelung" und ist komplett Experten-Modus (Regler-Parameter,
  Sensor-Angleichung, Schreibintervall).
- **Feinschliff II:** Beim Ausklappen auf dem Handy wird nur noch der tatsächlich benötigte Platz
  eingefügt (vorher großer Leerraum unter jeder ausgeklappten Gruppe); Kugel-Farbverlauf jetzt mit
  hellerer Mitte und deutlich satterem Rand.
- **Feinschliff nach Feedback:** kräftigere Kugel-Farben im Flussdiagramm; das Sankey zeigt die
  Einzelverbraucher ausklappbarer Gruppen in derselben Farbe wie die Fluss-Ansicht; Diagramm nach
  links gerückt und rechte Beschriftungen nicht mehr abgeschnitten.
- **Sankey-Ansicht auf dem Dashboard.** Umschalter oben rechts im Energiefluss: „Fluss" (Netz-Ansicht)
  oder „Sankey" — ein Fluss-Diagramm im Stil der HA-Energieansicht, aber mit den **aktuellen
  Leistungen** (Quellen → Haus → Verbraucher/Batterie/Einspeisung, Bandbreite ∝ Watt). Auf dem
  Handy gedreht (von oben nach unten) mit Legende.
- **Energiefluss aufgehübscht.** Kugeln mit radialem Farbverlauf, ohne Umrandung, leicht schwebend
  mit Schatten; größere Schrift und mehr Abstand (keine Überlappungen mehr). Beim Ausklappen wächst
  die Box jetzt nach unten — das Diagramm bleibt auf dem Handy lesbar statt zu schrumpfen.
- **Pinch-Zoom im Verlauf.** Auf dem Handy zoomt eine Zwei-Finger-Geste die Zeitachse aller
  Verlaufs-Diagramme (horizontal aufziehen = hineinzoomen), mit Live-Vorschau während der Geste.

## 0.8.2

- **Habitron-Bindung.** Der Smart Energy Agent ist Teil des Habitron-Systems: Ohne erkannte
  Habitron-Integration in Home Assistant zeigt die App eine Sperrseite und die Steuerung bleibt
  deaktiviert (harte Verriegelung; in der Entwicklungsumgebung und während des Starts offen).
  Proprietäre LICENSE-Datei ergänzt (alle Rechte vorbehalten, Nutzung nur für Habitron-Kunden).
- **Geräte-Einstellungen neu sortiert: „Zeiten & Grenzen" vs. „Experten-Einstellungen".** Startzeiten,
  Laufzeiten, Auszeiten, spätester Start, Unterbrechbarkeit, Mindestleistung und Mindestmenge/Tag sind
  KEINE Experten-Einstellungen mehr — sie stehen im für alle sichtbaren Panel „Zeiten & Grenzen".
  Experten-Einstellungen (nur im Experten-Modus) sind jetzt ausschließlich Dinge, die ein
  Normalverbraucher nicht verstellen sollte: W/Einheit, Stufen-Verdrahtung, SG-Ready-Relais,
  Batterie-Zyklenkosten — plus Regler-Parameter, Schreibintervall, Sensor-Angleichung und Regeln.
- **Experten-Modus admin-verriegelt.** Die Experten-Checkbox erscheint nur noch, wenn die neue
  App-Option „expert" gesetzt ist — App-Optionen kann in Home Assistant nur ein Administrator ändern.
  Ohne Freischaltung wird der Modus auch serverseitig abgewiesen.
- **Fix: Volle Batterie gibt den Überschuss frei.** Stand die (volle) Batterie oben in der Priorität,
  bekam sie weiter Überschuss zugeteilt, den sie nicht aufnehmen kann — niedriger priorisierte
  Verbraucher (Heizstab) gingen leer aus und die Energie ging als Export verloren. Eine Batterie am
  SoC-Limit gilt jetzt als gesättigt; der Überschuss fließt an die nächste Last. (Gefunden durch die
  24-h-Vorschau des Advisors, abgesichert als Simulations-Szenario.)
- **Spar-Analyse erklärt sich.** Über der Tabelle stehen jetzt die Eckdaten des Zeitraums (PV,
  Grundlast, Überschuss in kWh, Start-SoC) — und wenn alle Varianten praktisch gleich abschneiden,
  sagt ein Fazit **warum** (z. B. „Batterie zu Beginn schon voll — es gibt nichts zu verteilen"),
  statt sechs identische Zahlen unkommentiert zu zeigen.
- **Advisor Stufe 4: 24-h-Vorschau (Prognose-Modus).** Die Spar-Analyse kann jetzt neben dem Rückblick
  auch die **nächsten 24 Stunden** durchspielen: PV-Ertragsprognose (Forecast.Solar oder konfigurierte
  Entität) + **gelerntes Lastprofil** aus der eigenen Aufzeichnung (recency-gewichtetes
  Stunden-Profil, die regelbare Last herausgerechnet), Start beim aktuellen Batterie-SoC. Gleiche
  Varianten, gleiche €-Bewertung — ohne PV-Prognose verweigert die Vorschau, statt zu raten.
- **Experten-Modus.** Neue Checkbox in den Grundeinstellungen (Allgemein): Erst wenn aktiv, erscheinen
  die erweiterten Einstellungen (Regler-Parameter, Schreibintervall, Sensor-Angleichung), die
  „Erweitert"-Bereiche der Geräte (inkl. **Batterie-Zyklenkosten**, dorthin verschoben) und die
  eigenen Regeln. Für alle anderen bleibt die Oberfläche schlank.
- **Spar-Analyse umgezogen auf die Einsparung-Seite** (statt Strategien) und die Varianten verwenden
  jetzt den **konfigurierten Batterie-Namen** (z. B. „Sonnen-Batterie vor ELWA 2").
- **Advisor Stufe 3: Spar-Analyse auf der Strategien-Seite.** Neues Panel „Spar-Analyse": spielt die
  letzten 1/3/7 Tage aus der eigenen Aufzeichnung mit alternativen Einstellungen durch (beide
  Prio-Reihenfolgen Batterie/Last × Lade-Vorrang 0/30 %) und zeigt die Kosten je Variante in € mit
  Differenz zur aktuellen Einstellung — gerechnet mit den eigenen Tarifen, den Batterie-Zyklenkosten
  und dem Wärmepumpen-COP. Die Analyse läuft im Hintergrund (1–2 min); die tatsächlich gezogene
  Leistung der regelbaren Last wird aus der HA-History herausgerechnet, damit die Simulation sie neu
  planen kann.
- **Zyklenkosten jetzt je Batterie** (Geräte-Strategien, neben Kapazität) statt in den
  Grundeinstellungen — wie der COP eine Geräteeigenschaft.
- **Advisor Stufe 2: Sofort-Hinweise auf dem Dashboard.** SEA prüft die Konfiguration laufend auf
  bekannte Stolperfallen und zeigt sie als Hinweis-Karte: Sollwert-Entität liefert „unknown"
  (Template-Rücklesung defekt), „regelbar bis" über dem Geräte-Maximum (Phantom-Spielraum),
  fehlender Entladesollwert bei aktiven Entlade-Strategien, wiederholt fehlschlagende Schreibbefehle
  (Timeout/401). Keine Hinweise = keine Karte.
- **Kostenmodell nutzt die eigenen Einstellungen.** Bezugspreis aus dem konfigurierten Tarif
  (statisch/HT-NT/dynamisch), Einspeisevergütung aus den Tarif-Einstellungen. Neu in den
  Grundeinstellungen: **Batterie-Zyklenkosten (ct/kWh)** — der Planer zyklisiert nie für
  Cent-Bruchteile. Der **COP/JAZ ist je Wärmepumpe** einstellbar (Geräte-Strategien) und bewertet,
  ob Überschuss besser in Heizstab-Wärme oder Batterie/WP fließt — im Winter entscheidend.
- **Advisor-Grundlage (Stufe 1): Kostenfunktion + Einstellungs-Vergleich auf echten Tagen.** Neues
  Modul bewertet Simulationsläufe in **Euro** (Import/Einspeisung, **Zyklenkosten** der Batterie
  gegen unnötiges Zyklisieren, Restwert gespeicherter Energie, Wärme-Gutschrift für den Heizstab,
  dynamische Preise) und vergleicht Einstellungs-Varianten (Prioritäten, Lade-Vorrang, …) per Replay
  aufgezeichneter Tage — inkl. Batterien-Wirkungsgrad (88 % Round-Trip) im Anlagenmodell. Noch ohne
  UI; Basis für das kommende Empfehlungs-Panel und den späteren opt-in Auto-Modus.
- **Qualitätssicherung: Closed-Loop-Simulations-Harness.** Der komplette Regelkreis (echte Engine gegen
  ein Anlagenmodell mit den realen sonnen-Eigenheiten: hält Sollwerte, Lade-Write löscht Entladung,
  ignoriert Mini-Sollwerte, Write-Timeouts) läuft jetzt in 9 Szenario-Tests über hunderte Zyklen und
  prüft Invarianten (kein anhaltender Netzbezug, Rest-Export konvergiert, Prio-Reihenfolge im
  Dauerzustand, festgeklemmte Entladung wird geheilt — auch nachts). Verifiziert: die zwei teuersten
  Fehler der letzten Tage (leergesaugte Batterie, nicht-konvergierendes Laden) wären damit vor dem
  Release aufgefallen; künftige Regler-Änderungen müssen diese Szenarien bestehen.
- **Fix: Prioritäts-Umverteilung wirkt jetzt in beide Richtungen (Batterie bekommt gehaltene
  Verbraucher-Leistung zurück).** Hatte sich ein niedriger priorisierter Verbraucher (ELWA) in einer
  Export-Spitze Leistung gegriffen, behielt er sie dauerhaft — ein positives Überschuss-Signal wirft
  nie ab, und der Rück-Transfer zur höher priorisierten Batterie fehlte (die bekam nur den kleinen
  Rest-Export; beobachtet: ELWA hält 1–3 kW, Batterie bei 46 % SoC leer aus). Jetzt stellt jeder
  Teilnehmer, über dem jemand in der Prio-Liste steht, pro Takt den Ki-Anteil seiner Leistung zur
  Umverteilung: Höher priorisierte nehmen ihn (sanfte Wanderung ohne Netzbezug), sonst behält er ihn
  unverändert.
- **Verlaufsplots zeigen echte Stufen statt falscher Rampen.** HA zeichnet nur Wert-Änderungen auf —
  startete z. B. der Heizstab nach einer langen 0-Phase, malte der Plot eine stundenlange „Rampe" von 0
  zum neuen Wert. Jetzt wird der gehaltene Wert unmittelbar vor jeder Änderung eingefügt (bei Lücken
  > 60 s), sodass der Verlauf die tatsächliche Sprungform zeigt.
- **Fix: Batterie-Laden konvergiert wieder (kein Rest-Export, kein Kampf mit dem Heizstab).** Die
  Prioritäts-Umverteilung aus beta.13 hatte der Batterie den Regel-Integrator genommen: sie bekam pro
  Takt nur den PI-Bruchteil des Überschusses, ihr Ladewert summierte sich nie auf — Rest-Export ging
  dauerhaft ins Netz (beobachtet: ~600 W Export bei 13 % SoC), und Batterie und Heizstab „kämpften" in
  Schüben. Jetzt: Basis der Zuteilung ist wieder die **gemessene** Ladeleistung (Integrator), und der
  Vorrang eines höher priorisierten Verbrauchers wirkt als **ratenbegrenzter Transfer** (Ki-Anteil pro
  Takt) — die Leistung wandert sanft vom Speicher zum Verbraucher, ohne Netzbezug; ein gesättigter
  Verbraucher lässt den Rest der Batterie. Zudem regelt die Batterie jetzt auf ihre gemessene Leistung
  statt auf den (ggf. „unknown"-) Sollwert-Zustand — kein Aufziehen der Regelung, wenn ein Schreibbefehl
  verloren geht.
- **Einstellung „PV-Überschuss-Vorrang" entfällt — die Prioritäten-Liste entscheidet.** Steht die
  (regelbare) Batterie oben, lädt sie zuerst; Verbraucher mit höherer Priorität bekommen den Überschuss
  vor ihr und können ihr bereits laufende Ladeleistung innerhalb eines Takts wieder abnehmen (das ging
  vorher gar nicht). „Lade-Vorrang bis SoC" bleibt: darunter lädt die Batterie immer zuerst, unabhängig
  von der Liste. Eine Batterie **ohne** Ladesollwert wird konservativ behandelt (Batterie zuerst — ihre
  eigene Regelung verwaltet sie; Verbraucher bekommen nur echten Export-Überschuss).
- **Fix: Batterie lädt wieder aus PV-Überschuss (auch bei laufender Wallbox-Session).** Die
  Ladeunterstützung hält die Batterie während einer EV-Session mit einem Entladebefehl von **0 W** in
  Ruhe — dieser 0-Befehl schloss die Batterie fälschlich komplett aus der Überschuss-Verteilung aus,
  sodass sie **nie** einen Ladebefehl bekam, solange „Wallbox laden" aktiv war. Jetzt blockiert nur
  noch eine **aktive** Entladung (> 0 W) das Überschuss-Laden.
- **Batterie-Ansteuerung grundüberholt: eine Richtung pro Zyklus.** Neue zentrale Regel: Lade- und
  Entladesollwert einer Batterie schließen sich aus. Ist eine Seite aktiv (> 0), wird die Gegenseite in
  diesem Zyklus **gar nicht** geschrieben (auch keine 0) — auf der sonnen hebt jeder Schreibzugriff auf
  den Gegen-Sollwert das aktive Kommando auf. Sind beide Seiten 0, bleiben beide 0-Halte-Writes aktiv
  (Batterie wird bewusst in Ruhe gehalten).
- **Schreibintervall jetzt auf ALLEN Batterie-Befehlen.** Einspeiselimit, Notstromreserve,
  Batteriepflege und Optimierer schrieben bisher am Batterie-Schreibintervall vorbei (bei sich
  änderndem Wert jeden Takt). Alle Batterie-Sollwerte respektieren jetzt einheitlich das Intervall.
- **Entitäts-Auswahl liest frisch ein.** Beim Öffnen des Entitäts-Pickers (Stift-Button) zieht SEA
  jetzt die HA-Entitätsliste live neu — ein frisch angelegter Helfer (z. B. `input_number` /
  Template-Number) ist damit **sofort auswählbar**, ohne SEA erst neu verbinden/neustarten zu müssen.

- **Sicherheits-Fix: 0-Sollwert wird wieder aktiv gehalten (Batterie kann nicht ins Netz „durchlaufen").**
  Die Batterie hält ihren letzten erzwungenen Sollwert. Ein zuvor eingeführtes „Leerlauf-0 geht still"
  hatte SEA die 0 nur **einmal** schreiben lassen — griff dieser eine Write nicht, entlud die Batterie
  endlos ins Netz, ohne dass SEA je nachfasste. SEA behauptet den kommandierten Wert (auch **0**) jetzt
  wieder in **jedem Schreibintervall**, behält so die Kontrolle über den Aktor und fährt die Batterie
  zuverlässig auf 0 zurück. (Für saubere Logs den Sollwert über einen zuverlässigen lokalen Helfer/
  Template statt der direkten, timeout-anfälligen sonnen-`number`-Entität führen.)
- **Fix: sonnen-Batterie wird nicht mehr als Überschuss-Last „dauergeschrieben".** Die Modulation
  behandelte den Batterie-Ladesollwert wie den ELWA-Heizstab und schrieb ihn mit `force` **jeden
  Zyklus** (auch `0 W`, endlos) → dauernde `number_charge`-Timeouts im Log. Batterien werden jetzt
  aufs Schreibintervall gedrosselt und nicht mehr force-refresht; ein Leerlauf-Wert (0) wird nicht
  mehr wiederholt gesendet.
- **Fix: Batterie wird nicht geladen, während sie entladen soll.** Lädt ein höher priorisierter Regler
  (Peak-Shaving / Ladeunterstützung) die Batterie-Entladung, unterlässt die Überschuss-Modulation jetzt
  den Lade-Sollwert derselben Batterie — vorher hob der Lade-Write bei der sonnen die Entladung wieder
  auf, sodass die Entlade-Unterstützung nie stehen blieb.
- **Fix: Schreib-Intervall greift jetzt auch bei sich änderndem Sollwert.** Der Batterie-Entladewert
  folgt dem Live-Netzwert (Peak-Shaving `Netz − Limit`, Ladeunterstützung `min(Budget, Netz)`) und
  ändert sich dadurch fast jeden Takt. Bisher drosselte das Intervall nur bei **unverändertem** Wert,
  weshalb der Write (und der sonnen-Timeout) trotz „20 s" weiter alle 10 s kam. Jetzt ist das
  Batterie-Schreibintervall ein echter **Ratenbegrenzer**: innerhalb des Intervalls wird auch ein
  geänderter Sollwert zurückgehalten und am Intervallende der frischeste Wert geschrieben.
- **Fix: Schreib-Intervall greift auch bei fehlschlagenden Writes.** Ein Schreibvorgang, der scheitert
  (z. B. der sonnen-Timeout), merkte sich bisher nicht den Zeitpunkt — dadurch versuchte SEA es
  trotzdem jeden Takt (10 s). Jetzt wird der **Versuch** gemerkt, sodass das eingestellte
  Batterie-Schreibintervall auch bei Timeouts eingehalten wird (weniger Last aufs Gerät).
- **Robusterer Heartbeat (aktivitätsbasiert).** Die Verbindung gilt jetzt als lebendig, solange
  **irgendeine** Nachricht von HA ankommt (SEA abonniert Zustandsänderungen — eine gesunde Verbindung
  ist nie still). Der Ping ist nur noch ein Fallback für eine **wirklich stille** Verbindung. Damit
  löst ein einzelner, durch einen langsamen Geräte-Write blockierter Ping **keinen** Reconnect samt
  Discovery mehr aus, während Events weiterlaufen.

- **Batterie-Schreibintervall einstellbar.** Neu in den Grundeinstellungen: **„Batterie-Schreibintervall
  (s)"**. Manche Wechselrichter (sonnen) setzen die Entladung zurück, wenn kein frischer Sollwert kommt
  — aber jeder 10-s-Takt überlastet sie (der Schreibvorgang läuft in einen **Timeout** und stört sogar
  die HA-Verbindung). Damit lässt sich die stabile Kadenz ausprobieren (Standard 10 s). Der Entlade-
  Sollwert wird jetzt in diesem Intervall neu geschrieben statt zwangsweise jeden Takt.
- **Log entschlackt.** Kürzeres Format (nur Uhrzeit, kurzer Modulname ohne „smart_energy_agent."), und
  die HTTP-Zugriffszeilen (`GET /api/…`) laufen nur noch im Debug-Log — Info und „decision" bleiben
  knapp und lesbar.

- **Fix: Batterie-Entladung (sonnen) — kein „Laden = 0" mehr mitsenden.** Beim Entladen für
  Peak-Shaving/Ladeunterstützung schrieb SEA zusätzlich den Ladesollwert auf 0. Auf der sonnen setzt
  dieser gepaarte Schreibvorgang die Entladung wieder zurück (ein manueller, reiner Entlade-Sollwert
  hält dagegen). SEA schreibt jetzt **nur noch den Entladesollwert** (weiterhin alle 10 s neu).

- **Weniger Einstellungen sichtbar — „Betriebsart" + „Erweitert".** In den Geräte-Einstellungen
  (Komponenten) sind die selten geänderten Details jetzt unter **„Erweitert"** eingeklappt (PV-Schwelle,
  min. Laufzeit/Auszeit, Starts/Tag, spätester Start, Stufen, SG-Ready …). Für die **Wallbox** gibt es
  oben eine **Betriebsart**-Auswahl — *„Nur PV-Überschuss (+ Batterie)"* oder *„Immer laden — PV/
  Batterie zuerst, Rest Netz"* —, die die passende Einstellung automatisch setzt (statt der einzelnen
  „Laden aus Netz"-Option). Erster Schritt Richtung „sag *was*, nicht *wie*".

- **Entscheidungs-Log (neuer Log-Level „decision").** SEA protokolliert jetzt auf einem eigenen
  Level **zwischen INFO und WARNING**, **warum** eine Last zu einem Zeitpunkt **gestartet oder
  gestoppt** wurde (mit Sollwert und Begründung). Im Add-on unter *Konfiguration → log_level* auf
  **`decision`** stellen, dann zeigt das Protokoll nur noch diese Entscheidungen (plus Warnungen/
  Fehler) — ideal, um das Regelverhalten nachzuvollziehen. Bei `info` erscheinen sie zusätzlich; das
  laufende Nachregeln, der ±1-W-Impuls und Keepalive-Wiederholungen bleiben auf Debug.

## 0.8.1

- **Grundeinstellungen speichern automatisch.** Der „Speichern"-Knopf entfällt — Änderungen werden
  wie überall sofort übernommen. Ein dezenter **„gespeichert"-Hinweis unten** bestätigt es (dasselbe
  Muster jetzt konsistent auf allen Seiten).

- **Batterie-Entladung wird jetzt fortlaufend durchgesetzt.** Manche Batterie-Wechselrichter (sonnen)
  fallen mit dem Entladen nach kurzer Zeit wieder auf 0 zurück, wenn kein frischer Sollwert
  nachkommt — ein einmalig gesetzter Wert „verpufft". Peak-Shaving und Ladeunterstützung schreiben
  den Entlade-/Ladesollwert jetzt in **jedem Regeltakt (10 s) neu**, mit einer ±1-W-Variation, damit
  das Gerät die Entladung hält.

- **Batterie-Unterstützung: Laden beim Entladen stoppen.** Wenn die Ladeunterstützung die Batterie
  entlädt, setzt SEA jetzt zusätzlich den **Ladesollwert auf 0** (wie beim Peak-Shaving). Manche
  Wechselrichter ignorieren den Entlade-Sollwert, solange noch ein Ladesollwert ansteht — dann floss
  trotz kommandierter Entladung nichts.

- **Verlauf: Leistungs-Diagramm mit 1-kW-Raster.** Zusätzlich zu den beschrifteten Marken gibt es
  jetzt bei **jedem 1 kW** eine leichte Hilfslinie zum besseren Ablesen.
- **Fahrzeug ist eine eigene Komponente in den Plots.** Das Auto erscheint im Verlauf mit **SoC** und
  Lade-/Entlade-Sollwert als eigene Komponente (bisher nur in der Geräteansicht).
- **Wallbox führt keinen SoC mehr.** Der Ladezustand gehört zum Fahrzeug — die Wallbox zeigt in Plots
  und Geräteansicht keinen (Rest-)SoC mehr an.
- **Header und Menü bleiben beim Scrollen stehen.** Der horizontale Scroll liegt jetzt auf `<html>`
  statt `<body>`, damit `position:sticky` wieder greift: Kopfzeile oben und Menü seitlich bleiben
  fest, nur der Inhalt scrollt; ein zu langes Menü scrollt für sich.

- **Scrollen wieder wie früher (Umbau zurückgenommen).** Der Versuch, nur den inneren Bereich
  scrollen zu lassen (App-Shell), funktionierte geräteübergreifend nicht (Gesten blätterten um statt
  zu scrollen). Zurück auf das bewährte Verhalten: die **Seite** scrollt normal, Kopfzeile und Menü
  bleiben per `sticky` oben/seitlich stehen, und am Seitenende blättert Weiterscrollen zur nächsten
  Seite.

- **Regelbare Lasten: Sollwert bekommt einen ±1-W-Takt-Impuls.** Manche Geräte (z. B. der my-PV
  ELWA) setzen ihren eigenen Ansteuerungs-Timeout nur bei einem *geänderten* Sollwert zurück. Damit
  ein am Maximum gesättigter (sonst konstanter) Sollwert nicht als „unverändert" gilt und das Gerät
  in seinen Timeout-Cut läuft, variiert SEA den Modulations-Sollwert jetzt pro Takt minimal um 1 W
  (für die Last irrelevant; bei grob aufgelösten Stellgrößen wie A-Vorgaben ohne Wirkung).
- **Staleness-Schwelle auf 300 s angehoben.** Ein gültiger, aber ruhender Bilanzsensor (z. B. eine
  Batterie bei hohem SoC, die keine Leistungsänderungen mehr meldet) friert die regelbaren Lasten
  erst nach 300 s statt 180 s ein — mehr Reserve gegen versehentliches Einfrieren.

- **Verlauf: bessere Zeitachse.** Die X-Achse nutzt jetzt **runde Zeitschritte** (z. B. glatte
  2-Minuten-/Stunden-Marken) statt gleichmäßig geteilter, krummer Werte – dadurch keine
  ungleichmäßigen 2-/3-Minuten-Sprünge mehr. Beschriftung nur noch mit **Uhrzeit**; das **Datum**
  erscheint nur ganz links und bei Tageswechsel (Mitternacht). Die **Hilfslinien sind dunkler**
  (besser sichtbar), und beim Hineinzoomen kommen **feine Zwischenlinien** dazu.

- **Fix: periodisches Ausschalten des Heizstabs (Grenzzyklus) behoben.** Modulierende Lasten
  (Heizstab/ELWA etc.) bekommen ihren Sollwert jetzt in **jedem Regeltakt (10 s)** neu geschrieben,
  statt einen unveränderten Wert bis zu 55 s zu unterdrücken. Damit wird der **geräteeigene
  Sollwert-Watchdog** (z. B. der my-PV-ELWA, der ohne frischen Sollwert auf 0 zurückfällt) laufend
  gefüttert, und ein geräteseitiger Abschalt-Impuls wird **binnen 10 s** wieder überstimmt, statt bis
  zum nächsten Keepalive (~55 s) offen zu bleiben. Das beseitigt das beobachtete Rampe-hoch →
  Absturz → ~60 s-bei-0 → wieder-hoch-Muster trotz vorhandenem PV-Überschuss.

- **Verlauf: Zeitstreifen „Operative Strategien".** Unter dem Leistungs-Diagramm zeigt jetzt je
  Strategie ein farbiger Zeitstreifen (wie in HA), wann sie im gewählten Zeitraum tatsächlich Einfluss
  genommen hat – auf **derselben Zeitachse** wie das Diagramm. Der Zustand wird **synchron zum
  Regeltakt** (bei jeder Wertänderung, nicht mehr alle 30 s) aufgezeichnet, sodass die Grenzen exakt
  auf den gestellten Werten liegen. Für zurückliegende Zeiträume vor dieser Version liegen noch keine
  Daten vor.


- **Verschobene Einstellungen erscheinen nicht mehr doppelt unter „Grundeinstellungen".** Die in die
  Strategiekarten verschobenen Werte (Netzbezug-/Einspeise-Limit, Notstrom-Reserve, Batteriepflege,
  PV-Abregel-Entität) stehen nur noch dort; unter „Grundeinstellungen" bleiben lediglich die
  Peak-Zeitfenster und die Regler-Anteile.

- **Fahrzeug-SoC nicht mehr an der Wallbox.** Das Ladeziel wird ausschließlich je Fahrzeug
  (SoC-Entität + Ziel-SoC) unter „Fahrzeuge" eingestellt; die Wallbox-Karte führt keinen eigenen
  Fahrzeug-SoC mehr.

- **Regler-Einstellungen umbenannt.** „Modulation P-/I-Anteil" heißt jetzt schlicht
  **„Regler P-Anteil" / „Regler I-Anteil"** (ohne Zusatztexte).

- **Verlauf: Zeitbereich und Anzeige bleiben erhalten.** Der gewählte Zeitbereich (auch ein selbst
  eingegebener) **und** die Serien-Sichtbarkeit (Kurven an/aus) überleben jetzt den Neuaufruf von SEA
  — praktisch, wenn die HA-App nach dem Bildschirmschoner neu startet. Ohne gespeicherten Bereich
  öffnet der Verlauf auf „Tag bis jetzt"; die Live-Ansicht „Heute" wird beim Öffnen auf den aktuellen
  Tag nachgeführt.

- **Fix: Einsparungs-Zahlen sind wieder stimmig.** Baseline − Aktuell = Einsparung geht jetzt genau
  auf (vorher konnten die angezeigten Werte um einen Cent auseinanderlaufen).

- **Fix: „hängende" Bilanz/Überschuss abends behoben.** Das Zeit-Angleichungs-Fenster war nicht
  begrenzt — ein fast statischer Bilanzsensor (PV ~0 W oder ruhende Batterie am Abend) blähte es auf
  Minuten auf, sodass das Netzsignal über Minuten gemittelt wurde und **veraltete Tag-Werte
  (Einspeisung) mit aktuellen Abend-Werten (Bezug) vermischt** wurden. Ergebnis: ein falscher,
  „festhängender" Überschuss, der die ELWA fälschlich weiter hochhielt. Das Fenster ist jetzt auf
  **30 s gedeckelt** → Dashboard und Regelung reagieren wieder zeitnah.

- **Fix: Geräte-Leistungen werden nicht mehr geglättet angezeigt.** Die Zeitangleichung
  (signal_sync) hat bisher **auch die einzelnen Geräte-Leistungen** über ihr Fenster gemittelt —
  dadurch zeigte z. B. der Heizstab noch ~1,8 kW, obwohl er längst 0 zog (Fenster-Mittelwert), und
  ein langsamer Geräte-Sensor blähte das Fenster zusätzlich auf. Jetzt werden **nur die
  Bilanz-Eingänge PV/Netz/Batterie** angeglichen; **Geräte-Leistungen zeigen ihren Momentanwert**
  (eine gerade abgeschaltete Last steht sofort auf 0). Die Regelung nutzt weiterhin den geglätteten,
  netzbasierten Überschuss.

- **Strategie-Einstellungen direkt in der Karte + separates Aktiv-Enable.** Die schwellenbasierten
  Dienste (Peak-Shaving, Einspeise-Limit, Notstrom-Reserve, Batteriepflege) werden jetzt **in ihrer
  eigenen Strategiekarte** eingestellt (Schwellwert-Feld statt „→ Grundeinstellungen"). Zusätzlich
  hat **jede Strategie eine Aktiv-Checkbox**, die als **separates Enable** wirkt und die Einstellwerte
  **nicht** verändert — so kann man z. B. das Peak-Limit gesetzt lassen und den Dienst trotzdem
  vorübergehend abschalten. Bestehende Konfigurationen bleiben unverändert (Dienst mit gesetztem
  Schwellwert ist automatisch aktiv).

- **Geräte-Priorität eindeutig & per Pfeilen sortierbar.** Jedes steuerbare Gerät hat jetzt eine
  eindeutige Priorität; die Prio-Zahl entfällt, stattdessen **▲/▼-Pfeile** pro Zeile zum Verschieben.
  Neue Geräte kommen **unten** dazu. Überschrift jetzt **„Geräte (höchste Priorität oben)"** (schwarz).
- **Strategie-Kopfzeile neu:** rechtsbündig **Status-Label · Aktiv-Schalter · Info**. Neues Label
  **„operativ" (cyan)**, wenn die Strategie gerade tatsächlich eingreift (sonst aktiv / verfügbar /
  nicht verfügbar). Der Aktiv-Schalter sitzt jetzt in der Titelzeile (bei den schwellenbasierten
  Diensten Peak/Einspeise-Limit/Reserve/Pflege weiterhin über die Grundeinstellungen).
- **Icon-Buttons vereinheitlicht:** ⚙/ⓘ/▲/▼ nur noch als Icon, etwas größer und alle gleich breit.

- **Echter PI-Regler für regelbare Lasten (statt 1:1).** Der Heizstab wurde bisher pro Takt **1:1**
  auf den ganzen Überschuss gestellt (Deadbeat) — das schwingt bei Sensor-Totzeit und kippt in
  Netzbezug, was die geräteeigene Abschaltung des my-PV auslöst (Abstürze auf 0). Jetzt regelt ein
  **PI in Geschwindigkeitsform** (Δsoll = Kp·(e−e_prev) + Ki·e; die Lastleistung ist der Integrator):
  monotone Annäherung an Überschuss = 0, **ohne Überschwingen in Netzbezug**, eingeschwungen in ~80 s
  (statt Dauerschwingen). Zwei neue Einstellungen **„Modulation P-Anteil (Kp)"** (Default 0,1) und
  **„I-Anteil (Ki)"** (Default 0,2); Kp=0/Ki=1 = altes 1:1-Verhalten.

- **Fix: Sollwert nie über das Geräte-Limit senden.** Die Stellgröße wird jetzt auf das **Minimum
  aus konfigurierter max. Leistung und dem echten HA-Maximum der Entität** begrenzt. Bisher konnte
  ein zu hoher Wert (z. B. 3600 W an eine ELWA mit 3500 W) gesendet werden — das Gerät weist ihn ab,
  bekommt keinen gültigen Wert und läuft nach seinem Steuer-Timeout auf 0 (Netzeinspeisung statt
  Heizen).
- **Fix: „Daten unsicher, halten" friert regelbare Lasten nicht mehr grundlos ein.** Die
  Staleness-Erkennung hat jetzt einen absoluten Boden (180 s): ein gültiger, aber **ruhender**
  Sensor (z. B. die Batterie bei SoC 100 %, die kaum noch Updates schickt) wird nicht mehr für
  eine tote Quelle gehalten. Nur echte, lange Ausfälle halten die Modulation an.

- **Verlauf: CSV-Export** — Button „CSV-Export" exportiert alle Reihen des aktuell gewählten
  Zeitfensters (Bilanz inkl. **ungeklemmtem** Überschuss + alle Geräte-/Zusatzreihen) als
  Datei-Download (`sea_export_JJJJ_MM_TT:HH:MM.csv`).
- **Verlauf**: der kommandierte **Sollwert** regelbarer Lasten (z. B. ELWA `number.hz`) ist jetzt
  eine eigene plott-/exportierbare Reihe.

- **Fix: Heizstab/regelbare Lasten arbeiten jetzt kontinuierlich und ohne Rampe.** Der Überschuss
  wurde für modulierende Lasten geglättet — dadurch schaltete der Heizstab bei kurzen Haus-Spitzen
  ganz ab und kroch danach nur langsam wieder hoch (teils gar nicht mehr an), obwohl Überschuss da
  war. Jetzt folgt jede regelbare Last dem tatsächlichen Überschuss **direkt** (ein Regeltakt): sie
  regelt bei Bedarf **stufenlos herunter** statt abzuschalten, ist nur dann 0, wenn wirklich kein
  Überschuss da ist, und geht **sofort** wieder auf Volllast — kein langsames Hochrampen mehr. Die
  Einstellung „Modulation glätten (s)" entfällt.

- **Geräte-Seite** zeigt jetzt auch die **regelungsrelevanten Entitäten aus der Strategie**
  (Stopp-/Limit-Sensor wie die ELWA-Temperatur, „angesteckt", SG-Ready-Relais) — nicht nur
  Leistung/Energie.

- **Fix Einschaltschwelle geschalteter Lasten/Wallbox**: die Schwelle nutzte fälschlich die
  *aktuelle* Leistung (im Aus-Zustand 0 W) → die Wallbox sprang schon bei minimalem Überschuss an.
  Jetzt zählt die **Ladeleistung**: neues Feld **„max. Ladeleistung"** bei **Wallbox und Fahrzeug**,
  maßgeblich ist das **Minimum aus beiden**. So geht die Wallbox erst an, wenn PV (+ Batterie-
  Unterstützung) die Ladeleistung wirklich deckt.
- **„Laden aus Netz"**-Text angepasst: die **Batterie-Unterstützung zählt mit** (bei „aus" lädt sie
  aus PV + Batterie; bei „an" hat die Batterie Vorrang, das Netz füllt den Rest).

- **Batterie-Unterstützung beim Laden** (Wallbox u. a. Schaltlasten): pro Last einstellbar, bis zu
  wie viel Leistung sie aus der **Batterie** decken darf, um den **Netzbezug zu minimieren**. Eine
  geschaltete Wallbox geht so schon an, wenn **PV + Batterie-Budget** die Ladeleistung decken —
  die Batterie wird nie unter die **Reserve-SoC** entladen. Die Option erscheint nur, wenn die
  Batterie einen **Entlade-Sollwert** hat. Ist zusätzlich **„Laden aus Netz"** aktiv, lädt die
  Wallbox trotzdem durch — die **Batterie hat aber Vorrang** (deckt bis zum Budget), das Netz füllt
  nur den Rest.

- **Dashboard neu (Hero)**: der Live-**Energiefluss** steht groß oben, darunter kompakte
  **Kennzahl-Kacheln** (Hausverbrauch, PV, Netz, Batterie, Autarkie, Eigenverbrauch). Die
  **Energiebilanz** (heute) ist ans Dashboard-Ende gewandert (von der Verlaufsseite entfernt).
- **Modulation stabiler**: der Regeltakt ist auf **10 s** verkürzt (unveränderte Befehle nur als
  Keepalive ~55 s an HA). Regelbare Lasten (Heizstab, Batterie …) folgen dem Überschuss direkt und
  regeln bei hohem Hausverbrauch sofort herunter — behebt, dass Heizstab/Wallbox/Batterie
  fälschlich weiterliefen und **aus dem Netz** gezogen wurde.
- **Regeln**: der Zähler zeigt jetzt **grün „N aktiv"** und **blau „M verfügbar"** (jeweils nur,
  wenn vorhanden).
- **Scroll-Seitenwechsel**: etwas mehr Widerstand (höhere Schwelle).
- **Aktive Steuerung**: mehrere Stellgrößen desselben Geräts (z. B. Laden/Entladen der Batterie)
  werden zu **einer Zeile** zusammengefasst (keine Doppelanzeige mehr).
- **Aktive Steuerung** überarbeitet: alles in **einer Karte**, **Gerätenamen** statt
  Entitäts-IDs, Strategie-Bezeichnungen **1:1** wie bei den Geräte-Strategien, und die
  angezeigte Leistung ist die **Live-Ist-Leistung** (synchron mit dem Energiefluss; Sollwert als Nebeninfo).
- **Geräte**-Seite listet jetzt auch die **Fahrzeuge** (mit ihren Entitäten).
- **Verlauf**: größerer Hauptchart, ruhigere Legende.
- **Regeln (Strategien)**: eigene Klappkarte; jede Regel als Unterkarte mit **Name**,
  **Aktiv-Schalter**, **Entfernen** und JSON-Feld — statt eines einzigen JSON-Blocks.
- **Scroll-Navigation**: am Seitenende weiter nach unten scrollen öffnet die **nächste Seite**
  (nach oben am Anfang die vorherige), mit sanfter Einblend-/Snap-Animation; das Menü wird
  mitgesetzt. Höhere Schwelle gegen versehentliches Umschalten und **weiches „Vorschau"-Ziehen**:
  die Seite kommt beim Ziehen schon ein Stück und **flippt zurück**, wenn man nicht weiterzieht;
  auch per **Wischen** am Handy.
- **Temperaturabsenkung**: jede Gruppe als ein-/ausklappbare Karte (Gruppenname als Titel,
  „Gruppe entfernen" in der Titelzeile).
- **Grundeinstellungen** sind jetzt in **ein-/ausklappbare Karten** gegliedert (Allgemein,
  PV-Überschuss & Speicher, Tarife, Status) — wie die Strategien; beim Öffnen zugeklappt.
- **Komponenten**: jede Kategorie (Netz, Verbraucher, Fahrzeuge, …) ist eine **klappbare Karte**,
  die ihre Geräte **und** den „Hinzufügen"-Button enthält; beim Öffnen alle zugeklappt.
- Die **Seitenleiste bleibt beim Scrollen stehen** (fixiert unter dem Kopfbereich).
- Die **Strategie-Auswahl** wirkt jetzt als **Voreinstellung**: sie setzt die Master-Schalter
  (PV-Überschuss immer an; Tarif + Optimierer an bei Hybrid/Kosten, aus bei Eigenverbrauch/
  Autarkie) — danach frei feinjustierbar.
- **Reserve-SoC der Batterie** ist jetzt immer einstellbar (nicht mehr hinter „Tarif-Netzladen"
  versteckt); „Batterie-Mindest-SoC" heißt zur Klarheit **„Lade-Vorrang bis SoC"** (das ist die
  Lade-Vorrang-Schwelle, nicht die Entlade-Reserve).
- **Batterie-Tarif vereinheitlicht**: das einfache Schwellen-Netzladen läuft nur bei aktivem
  Tarif und nur, wenn der Prognose-Optimierer aus ist (sonst hat der Optimierer Vorrang).
- **Hilfe-Button (ⓘ)** mit Beschreibung für **jede** Strategie.
- **Einsparungsseite** überarbeitet: Ersparnis wird **grün**, Mehrkosten **rot** dargestellt
  (Betrag ohne Vorzeichen, Beschriftung „Ersparnis vs. Baseline" bzw. „Mehrkosten vs. Baseline").
  Die Erklärung der Vergleichs-Baselines liegt jetzt im **ⓘ-Popup** neben dem Auswahlfeld.
- **Einsparungsseite** sauber ausgerichtet: Zeitraum-Auswahl, Baseline-Selektor und die Felder
  darunter stehen in einem Raster gleicher Breite untereinander.
- Neue Baseline **„Dynamischer Tarif (Potenzial mit Speicher)"** mit realistischer
  Batterie-Simulation: drei Preisstufen (Hoch 17–21 Uhr / Niedrig 0–6 Uhr / Normal), eine Batterie
  der **einstellbaren Größe** wird über die echte Zeitreihe gerechnet (lädt PV-Überschuss, deckt
  den Verbrauch, lädt nachts günstig nach, entlädt in der Abendspitze). **Speichergröße** und
  **PV-Spitzenleistung** sind mit der aktuellen Anlage vorbelegt — durch Anpassen sieht man das
  Potenzial einer größeren Batterie bzw. eines PV-Ausbaus (Ertrag per Dreisatz skaliert).
- **PV-Überschuss-Senke**: zusätzlich zur Leistungsgrenze jetzt eine **Tages-Energiegrenze** (kWh)
  einstellbar (eigener Speicher der Senke, z.B. Warmwassertank/Auto-Akku); Auswahl per Selektor
  (Heizstab/Auto/Eigene).
- **Einsparungsseite** neu gegliedert: Zeitraum und Baseline-Selektor (in einer Karte mit dem
  ⓘ-Button) nutzen die volle Breite; die Prämissen (Tarif, Speicher, PV bzw. Senke) stehen jeweils
  in einer eigenen Zeile.
- **Modulierende Lasten ruhiger geregelt**: der Überschuss für die Modulation wird jetzt geglättet
  (neue Einstellung „Modulation glätten (s)", Standard 120 s, 0 = aus). Kurze Haus-/Batterie-Spitzen
  takten einen Heizstab nicht mehr auf 0 und wieder hoch.
- **Robust gegen nicht-synchrone Messwerte**: eine modulierende Last wird erst abgesenkt, wenn ein
  Defizit über mehrere Zyklen bestätigt ist (Entprellen); solange Überschuss/Einspeisung anliegt,
  bleibt sie an (Export-Schutz). Ein einzelner „verrutschter" Messpunkt wirft sie nicht mehr ab.
- **Sensor-Update-Rate**: auf der Seite „Geräte" steht jetzt hinter jeder Entität, wie oft sie
  aktualisiert (z. B. „(alle ~2 s)"), und veraltete Werte werden markiert.
- **Zeitliche Angleichung (neu, Grundeinstellungen „Sensoren zeitlich angleichen")**: nicht-synchrone
  Leistungssensoren werden vor der Bilanz zeitlich ausgerichtet — die schnellen über die Kadenz des
  langsamsten gemittelt, der langsamste hält seinen Wert. Basis für **Energiefluss-Anzeige und
  Regelung** → ruhigeres, konsistenteres Bild.
- **Staleness-Gate**: ist ein Bilanz-Sensor (Netz/Batterie) deutlich veraltet, werden modulierende
  Lasten eingefroren, statt auf veraltete Daten zu reagieren.
- **Heizstab/modulierende Lasten**: Stopp-Bedingung (z. B. „Stopp bei ≥ 65 °C") kann jetzt mit
  **Hysterese (Δ)** versehen werden — Wiederanlauf erst unter (Schwelle − Δ). Verhindert das
  schnelle Takten am Limit (ruhige, lange Zyklen statt Sägezahn).
- **Verlauf**: der **Begrenzungs-Sensor** einer Last (z. B. die ELWA-Temperatur „Stopp bei") wird
  jetzt im Detail-Plot mit dargestellt.
- **PV-Überschuss-Modulation**: regelt nun auf die **gemessene Ist-Leistung** der Last (statt des
  kommandierten Sollwerts) — sauberes Einschwingen ohne Überschwingen während der Rampe.
- **Einsparung (dynamische Baseline)**: Netz-Nachladen im Niedrig-Fenster nur noch, wenn es sich
  nach Wirkungsgrad-Verlusten lohnt (kein Verlustkauf bei flachem Tarif → größerer Speicher
  verschlechtert das Ergebnis nicht mehr).
- **Verlauf**: feste Zeiträume sind jetzt **kalender-ausgerichtet** (Tag 0–24 Uhr, Woche ab Montag,
  Monat ab dem 1., Jahr ab 1. Januar) statt rollierend ab „jetzt". ◀ ▶ blättert exakt einen
  Zeitraum weiter (z.B. einen Monat zurück). Neuer Button **„jetzt"** lässt den frei eingegebenen
  Zeitraum am aktuellen Zeitpunkt enden (z.B. letzte 24 h / 30 / 365 Tage).

## 0.7.0

- Neu: Dashboard-Panel **„Aktive Steuerung"** — zeigt live, welcher Regler gerade was
  und warum schaltet. Peak-Shaving, Einspeise-Limit, Notstrom-Reserve und Batteriepflege
  erscheinen jetzt mit Status auf der **Strategieseite**.
- Neu: **Regel-Editor** (JSON-logic) auf der Strategieseite; **Batterie-Kapazität** und
  optionale **PV-Abregel-Entität** konfigurierbar. Tageswerte (Mindestmenge, Pflege)
  überstehen jetzt Neustarts; der Optimierer nutzt die **Preis-Prognose** dynamischer Tarife.

- Neu: **Einspeise-Limit** — übersteigt die Einspeisung eine Grenze (W), wird die
  Batterie zwangsgeladen, um darunter zu bleiben.
- Neu: **Notstrom-Reserve (%)** — die Batterie wird auf diesen Ladezustand gehalten/
  geladen und von keiner Strategie darunter entladen (Backup für Stromausfall).
- Neu: **Zeitfenster-Peak-Shaving** — pro Tageszeit eigene Netzbezugs-Grenzen.
- Neu: **Batteriepflege** — periodische Vollladung (alle N Tage) zur SoC-Kalibrierung.

- UI: Der Menüpunkt „Erzeuger/Verbraucher" heißt jetzt **„Komponenten"** und enthält
  zusätzlich die **Fahrzeug-Verwaltung** (die separate Seite „Fahrzeuge" entfällt) —
  alle Anlagen-Komponenten an einem Ort.

- Neu: **Wärmepumpe SG-Ready** — zwei Relais (4 Zustände: normal / Anhebung / Zwang /
  Sperre) werden aus dem PV-Überschuss (und teurem Tarif) angesteuert.

- Neu: **Mindest-Energie/Tag** für mehrstufige Heizstäbe — wird notfalls rechtzeitig
  aus dem Netz garantiert (Energie-Pendant zum „spätesten Start").

- Neu: **Prognose-Optimierer (Batterie)** — lädt/entlädt die Batterie vorausschauend
  nach PV-Prognose und Strompreis (günstig laden, teuer entladen) und netzoptimiert
  (kein Netzladen, wenn die PV den Speicher noch füllt). Auf der Strategieseite
  aktivierbar; Reserve/Peak-Shaving bleiben übergeordnet. Standardmäßig aus.

- Neu: **Fähigkeits-Modell** intern — Geräte werden über Fähigkeiten (Speicher,
  ladbar, schaltbar, Stufen …) angesprochen; ein späteres V2G-Fahrzeug nimmt damit
  automatisch an Reserve/Peak/Eigenverbrauch teil.

## 0.6.0

- Neu: **Mehrstufiger Heizstab** — bei Warmwasser/Wärmepumpe lassen sich mehrere
  Schalt-Stufen (Relais) zuordnen; sie werden je nach PV-Überschuss zu-/abgeschaltet
  (max. Leistung gleichmäßig verteilt), notfalls bis zum „spätesten Start" erzwungen.

- Neu: **Fahrzeuge** als eigene Objekte (Seite „Fahrzeuge", mehrere möglich), getrennt
  von der Wallbox. Je nach Fähigkeit: nur SoC (Stopp-Signal), ladbar (Wallbox lädt bis
  Ziel-SoC) oder bidirektional (V2H/V2G – nimmt wie ein Speicher an Eigenverbrauch,
  Peak-Shaving und Reserve teil). Wallbox-Ladestopp folgt dem verknüpften Fahrzeug.

- Neu: Auf der Seite „Verlauf" eine **Energiebilanz** (unter den Detail-Plots), die
  über den aktuell angezeigten Zeitraum gerechnet wird (inkl. Zoom/Pan): PV-Erzeugung,
  Hausverbrauch, Netzbezug/-einspeisung, Batterie geladen/entladen, Eigenverbrauch,
  Eigenverbrauchsquote und Autarkiegrad.

- UI: Auf der Geräte-Einstellungsseite („Erzeuger/Verbraucher") sind die Überschriften
  der ausklappbaren Geräte-Karten wieder schwarz.

- Fix: Die angezeigte Version entspricht jetzt der tatsächlich laufenden (vorher
  blieb „0.2.1" stehen) — sie wird zur Laufzeit aus dem Build übernommen.

- Neu: Eigener Schalter „Dynamischer Tarif: Lastverschiebung aktiv" auf der
  Strategieseite — die Tarif-Lastverschiebung lässt sich jetzt unabhängig von der
  PV-Überschusssteuerung ein-/ausschalten.

- Der Schalter „Temperaturabsenkung aktiv" (vorher „Absenkung aktiv") steht nur
  noch auf der Strategieseite, nicht mehr zusätzlich bei den Thermostat-Einstellungen.

- UI: Seitentitel „Verlauf" (vorher „Verlauf & Prognose").

- UI: jede Seite hat jetzt eine Überschrift mit dem passenden Menü-Icon (vorher nur
  das Dashboard) und eine klarere Gliederung mit Unterüberschriften. „Erzeuger/
  Verbraucher" erscheint nun als Seitentitel statt als schlichte Zeile.

- UI: normale Schreibweise statt durchgängiger Großschreibung. Kategorien (z. B.
  Batterie, Wallbox, Gerätenamen) jetzt rot, fett und etwas größer; Untergruppen
  (z. B. Leistung, Energie) schwarz und fett. Seitenüberschriften etwas größer.
  Versionsnummer nicht mehr im Kopf — sie steht in den Grundeinstellungen.

- **Neu: Peak-Shaving** — Einstellung „Netzbezug deckeln bei (W)" (Grundeinstellungen,
  0 = aus): übersteigt der Netzbezug diesen Wert, entlädt die Batterie gezielt, um
  darunter zu bleiben (höchste Priorität vor Eigenverbrauch/Tarif). Benötigt eine
  Batterie mit Entladeleistungs-Sollwert-Entität.

- Leistungsfluss-Diagramm: auf dem **Handy größere Kreise** mit mehr seitlichem
  Abstand; expandierte Verbraucher (über „+") **stapeln jetzt nach unten** und
  schieben die folgenden Kreise nach unten (Rahmen wächst mit). Im Browser Kreise
  und Schrift minimal größer.

- „Auto angesteckt" (Wallbox) lässt sich jetzt auch mit **Sensor-Entitäten**
  belegen (z. B. ein Coupler-/Plug-Status-Sensor mit Textzustand), nicht nur mit
  Boolean-/Binary-Sensoren — neue, breitere Auswahl-Filtergruppe „connected".
- **Leistungsfluss-Diagramm:** größere, besser lesbare Schrift; auf dem **Handy**
  ein eigenes **vertikales Layout** (Haus oben als Knoten, die übrigen Größen in
  zwei Spalten darunter) statt des breiten, herunterskalierten Stern-Layouts.

- Geregelte Sollwerte werden jetzt **jeden Zyklus (re)geschrieben**, auch
  unverändert — manche Aktoren (z. B. Heizstab-Leistungssollwert) fallen sonst
  auf 0 zurück (Keepalive).
- **Wallbox:** Stopp-Bedingung als **„Fahrzeug-SoC"** ausgewiesen (lädt bis zum
  Ziel-SoC); zusammen mit „Auto angesteckt" sind so beide Fahrzeug-Entitäten
  konfigurierbar.
- **Dashboard:** neue Karte **Batterie-SoC (%)**. Karten **Netz** und **Batterie**
  zeigen nur noch positive Werte mit Richtungstext (**Bezug/Einspeisung** bzw.
  **Ladung/Entladung**).
- **Verlauf:** das Netz erscheint nur noch als **eine** Netto-Linie (Bezug −
  Einspeisung), auch wenn getrennte Bezugs-/Einspeise-Entitäten konfiguriert sind;
  die Batterie ebenso als eine Größe.

- Erzeuger/Verbraucher komplett auf ein **einheitliches Spalten-Layout** umgestellt
  (ein gemeinsames Zeilen-Raster für alle Felder): ausgewählte Entitäten stehen
  jetzt **linksbündig untereinander** in einer Spalte, „Ändern" durchgehend
  **rechtsbündig**, Zahlen-/Eingabefelder sauber ausgerichtet. **Heizkreise**
  übersichtlich als *Name*-Zeile mit *Temperatur*/*Sollwert* darunter (statt
  „Temp … Soll" in einer Zeile). „Steuerung" steht oben im Block; die Entität der
  Steuerung bekommt eine eigene, ausgerichtete Zeile. Eigene, kompakte
  **Handy-Variante** (Label-Zeile, darunter Wert + Aktionen).

- Aufklappbare Boxen (Geräte, Strategien) zeigen jetzt ein **ausgefülltes Dreieck**
  als Aufklapp-Icon: ▶ zugeklappt, dreht zu ▼ beim Öffnen. Die „Steuerung"-Zeile
  unter Erzeuger/Verbraucher ist sauber ausgerichtet; die Entitäts-Auswahl
  (Chip · Ändern · ×) bleibt als Gruppe zusammen und bricht bei Platzmangel
  gemeinsam um.

- UI-Korrekturen: Menü-Schrift etwas kleiner, damit der längste Eintrag in den
  (bei Auswahl gefärbten) Kasten passt; bei Erzeuger/Verbraucher sitzen Checkboxen/
  Radios und ihr Text jetzt **exakt auf einer Höhe** (0 px Versatz).

- UI-Feinschliff: roter **Header bleibt fix** stehen, nur der Inhalt darunter
  scrollt vertikal; **Menü-Texte kleiner** (passen in die Box); Grundeinstellungen
  mit **einheitlich ausgerichteter Eingabespalte**. Im **Handy-Modus**: Hamburger
  und Titel auf gleicher Höhe (Titel etwas weiter rechts), Geräte-Einstellungen
  sauber gestapelt statt verrutscht, und insgesamt **kleinere Schriften/Formen**,
  damit mehr auf die Seite passt.

- **Neues UI-Design** für alle Seiten: einheitliches Layout (festes 1024-px-
  Desktop, schmaler ⇒ horizontaler Scroll; Mobil hochkant mit Hamburger-Menü
  unterhalb des Headers, nur inhaltshoch), saubere Ausrichtung, einheitliche
  Buttons, durchgängiges SVG-Icon-Set. Header wie SmartHub: weiße Logo-Zeile
  über dem roten Banner (neue, dezente Sonne-/Wellen-Grafik), Schrift „Lucida
  Sans". Verbindungs-/Aktualisierungsstatus jetzt klein neben dem Dashboard-
  Titel statt im Header. Einsparung mit Münzen-Icon.

- **Schaltlasten: „unterbrechbar"** – neue Checkbox je geschalteter Entität (in
  der Geräte-Steuerung). An (Default): eine laufende Last darf bei Wegfall von
  Überschuss bzw. günstigem Tarif wieder abgeschaltet werden (z. B. Heizstab).
  Aus: die Last läuft nach dem Start bis zum Ziel durch und wird nur abgeschaltet,
  wenn das Ziel erreicht ist (z. B. Waschmaschine) – gilt für PV-Überschuss- und
  Tarif-Steuerung. Die Strategie-Beschreibungen erwähnen den Status im Beispiel.

- **Strategie-Beschreibungen**: jede Strategie hat jetzt einen **ⓘ-Info-Button**
  (nur Icon) neben ihrem Titel im Strategien-Bereich. Er öffnet eine kompakte
  Beschreibung (Funktionsweise · Voraussetzungen · Beispiel) in einem Overlay
  **innerhalb des SEA-Frames** (kein neues Fenster). Die **Voraussetzungen
  spiegeln die aktuelle Konfiguration** (✓/✗/⚠: PV+Netz, aktivierte Geräte mit
  Priorität, Master-Schalter, Vorrang/Mindest-SoC, Preisquelle + Schwellen,
  Thermostat-Gruppen), und das **Beispiel wird aus den real konfigurierten
  Geräten** und ihren Einstellungen gebaut (Name, Prio, max. Leistung, Stopp-
  Grenze, Deadline „spätester Start“, Lade-/Entlade-Schwellen, Absenk-Delta &
  Vorheiz-Vorlauf). Für PV-Überschuss, dynamischen Tarif und Temperaturabsenkung.

- **Bugfix – PV-surplus no longer runs loads from the battery**: the surplus
  controller regulated the grid to zero (`−grid_w`). With a battery present a
  *discharging* battery holds the grid at ~0 by itself, so a controllable load
  (e.g. an immersion heater) was never throttled back and kept draining the
  battery at night with no PV. The signal now folds in the battery power
  (`surplus_signal()`), so a discharging battery is never counted as surplus.
  New setting **„PV-Überschuss-Vorrang"** (Grundeinstellungen,
  `surplus_loads_first`): *Batterie zuerst* (default) gives loads only the
  export overflow, *Verbraucher zuerst* lets loads take PV directly (battery
  charges with the rest). Either way loads never run from the battery.
  Additional **„Batterie-Mindest-SoC (%)"** (`surplus_battery_min_soc`, 0 = off):
  in *Verbraucher zuerst* the battery keeps its charging power until the SoC
  reaches this reserve, so the storage is filled first before loads may divert
  the charge power.

- Verlauf: **drag a time range with the mouse** on any plot to zoom into it
  (a selection rectangle follows the drag); the range buttons (24 h/7 d/30 d)
  reset. All plots share the same window.
- Menu reordered: Dashboard, Verlauf, Strategien, Einsparung, Geräte,
  Einstellungen. Device gear buttons now open just that device's settings block
  (all others collapsed).
- Verlauf reworked: the **top plot now also shows every device's power**
  (consumers, wallbox, battery …) as toggleable series next to the balance
  (Haus/Netz/Überschuss). For the devices selected (enabled) in the top legend, a
  **set of detail plots** appears below — **one plot per sensor class** (all
  temperatures together, all SoC together, …) from HA's recorder, each auto-scaled
  to its own range. All plots share the **same time window** as the top plot.
  **Cumulative energies (kWh) and the measured device power are not repeated**
  below (the power is already in the top plot) — only additional quantities like
  the forced charge/discharge setpoint appear in the detail plots. New HA history
  fetch (`get_history`) + `/api/history-devices` and `/api/entity-history`.
- **Battery arbitrage – forced discharge at expensive prices**: a new battery
  actuator "Entladeleistungs-Sollwert (erzwungen)" lets the battery discharge on
  the dynamic tariff. New ceiling "Speicher entladen bei ≥ (ct/kWh)" (0 = off):
  when the price is at/above it and the SoC is above the reserve floor, the
  battery is driven to full discharge; charge/discharge/surplus are mutually
  exclusive (one controller). The battery's tariff toggle now governs both
  grid-charge and forced discharge, sharing the reserve-/target-SoC band.
- **Battery grid-charging on the dynamic tariff**: the battery can now charge
  from the grid in cheap/negative price windows. A global price ceiling
  "Speicher netzladen bei ≤ (ct/kWh)" (default **0** = only free/negative) plus a
  per-battery **target SoC band** (min reserve … max). Below the reserve floor it
  tops up at any price; otherwise it charges to the max target only when the
  price is at/under the ceiling (positive-price grid charging loses money to
  round-trip losses, hence the conservative default). The ControlEngine owns the
  battery in both surplus and grid-charge modes (no conflict with the tariff
  engine). Thermal storage already shifts via tariff load-shifting.
- Strategy list tidy-up: the separate "Wallbox PV-Überschussladen" and
  "Batterie-Optimierung" strategies are **removed** — both are already covered by
  the unified surplus list. Renamed: **"PV-Überschuss: Eigenverbrauch und
  Speicherung"** and **"Dynamischer Tarif: Lastverschiebung"**. The per-device
  settings button is now a small **gear icon (⚙)**.
- Tariff load-shifting follow-ups:
  - the **"spätester Start" deadline now also applies to tariff shifting** — a
    deferrable load (e.g. washing machine) is force-started by its deadline even
    if the tariff never got cheap. The deadline shows in the list (⏱ spätestens …).
  - the tariff list gained the **"Einstellungen →"** buttons (right-aligned, as in
    the surplus list).
  - **battery stop is the SoC** (already known) — the device block now asks only
    for the threshold ("Stopp bei SoC ≥ … %"), no entity picker. A threshold of 0
    disables the stop. For other devices the set-stop button is small/icon-only.
- Strategy UI reworked per feedback:
  - **One unified PV-surplus list**: all controllable devices (incl. wallbox AND
    battery) now live in the "PV-Überschuss-Eigenverbrauch" box, **sorted by
    priority** (high → low). The separate Wallbox/Batterie boxes no longer carry
    their own device lists. On the strategy page you only pick devices and set
    priority.
  - **Device-specific settings moved to the device block** under
    "Erzeuger/Verbraucher" (a new "PV-Überschuss-Steuerung" panel per device):
    PV threshold, min runtime/off, max starts, max/min power, W-per-unit, the
    wallbox "vehicle connected" entity and the stop condition.
  - **New "spätester Start" deadline** for deferrable loads (e.g. washing
    machine): if no surplus came by then, the device is **force-started** (from
    the grid if needed) within a 2 h window after the deadline.
- Fix "Aktueller Bezugspreis – (Entität liefert noch keinen Wert)" for dynamic
  tariffs: the current price now reads the entity's live/snapshot value
  immediately (no longer waits for the next hourly state change), the price
  entity is added to the watched set so its value stays fresh, and the value is
  **normalised to ct/kWh** from its unit (EUR/kWh, EUR/MWh, … are converted).
- **Critical persistence fix**: storage was briefly pointed at `/addon_config`,
  which is NOT a mount point — writes went to the container's ephemeral overlay
  and were lost on every restart/update (battery charge setpoint, tariff and
  other settings appeared "not saved"). The `addon_config:rw` share is mounted at
  **`/config`**; storage now uses `/config`. Migration copies any files left in
  `/data` or `/addon_config` over once.
- Fix persistence/refresh of the tariff & strategy settings:
  - the **tariff mode** dropdown now saves immediately (previously the choice was
    lost unless "Speichern" was clicked), and saving the tariff refreshes the
    strategy availability (a dynamic price source enables `tariff_shift` live).
  - the **price-entity picker** is now universal — it matches common dynamic
    tariff sensors (monetary device class, ct/kWh·EUR/kWh·öre/kWh·EUR/MWh… units,
    and number/input_number helpers), so the price entity is actually selectable.
  - added a round-trip persistence test (settings, strategy-loads, wizard config).
- **New strategy – Wallbox PV-Überschussladen (`ev_surplus`)**: the wallbox now
  follows the PV surplus via the unified modulation, with a **minimum charge
  power** (below it the wallbox switches off instead of pulling from the grid)
  and an optional **"vehicle connected"** guard entity. Excluded from the
  generic PV-surplus box (own box), kept selectable for tariff shifting.
- **New strategy – Dynamischer Tarif / Lastverschiebung (`tariff_shift`)**: a new
  `TariffEngine` runs deferrable loads during cheap periods. **Universal price
  model** (`tariff.py`) that adapts to whatever is registered: a dynamic price
  entity's upcoming-price attribute (greedy cheapest fraction), else an absolute
  threshold, else the static HT/NT window. The Strategien page shows the live
  "cheap/expensive" status. Both engines are gated by the master control switch.
- Entity picker: once an entity is selected, suggestions are narrowed to others
  with the **same name prefix** (same leading object-id tokens), so changing a
  pick stays within the same device/integration. Typing a search query lifts the
  restriction to find other families.
- Fix: the battery **charge-power setpoint** picker showed no candidates — its
  field used an undefined `number` unit group, so nothing ever matched. Added
  the `number` unit group (domains `number`/`input_number`); writable number
  entities can now be selected.
- Banner simplified: now shows only the sun (moved slightly right) — the PV
  modules, car and lightning bolt are gone. Gradient unchanged.
- **Persistent settings**: config + history now default to `/config` (the
  host-mapped `addon_config` share) instead of the add-on's private `/data`
  volume, so settings survive an uninstall/reinstall (HA wipes `/data` on
  uninstall). On update, existing legacy files are copied over once
  (non-destructive).
- Strategy device rows: the stop condition is now a small black ■ button on the
  device row; once set it appears on an indented second line. The line no longer
  has a checkbox — to remove it, click "ändern" and pick "— nicht zugeordnet —".
  Tooltips added across the pages (incl. "W/Einheit").
- Savings: the explanation text now adapts to the selected baseline.
- Dashboard: the power-flow frame height fits the diagram and grows for expanded
  sub-power circles (no more cut-off when expanding consumers).

- **Battery control**: the battery can take a charge-power setpoint (new wizard
  field) and then participates in PV-surplus as a **modulating load** (priority
  vs other loads configurable) — the Batterie-Optimierung strategy becomes
  available/active accordingly.
- **Consumer stop conditions**: per device an optional limit (e.g. vehicle SoC or
  temperature ≥ value). When reached the device is "satisfied" — switchable loads
  are switched off, modulating loads driven to 0 — so the **remaining surplus is
  redistributed to the other consumers**.

- Strategies now reference the **configured devices** (from Erzeuger/Verbraucher),
  not raw entities: pick which devices take part in PV-surplus self-consumption
  (and tariff shifting) per device, with priority/threshold/runtime. Multiple
  devices supported.
- **Modulating (regelbare) loads** (e.g. heating rod, wallbox) now absorb the
  **remaining surplus**: the control engine sets their power setpoint (number)
  to drive the grid toward zero, allocated by priority across all modulating
  loads, clamped to a max power, with a W-per-unit factor (e.g. wallbox amps).
  Switchable loads keep on/off control. The engine now uses the signed grid
  signal (fixes shedding after the surplus≥0 clamp).

- Strategien page: each strategy is now an **expandable box** with its settings
  inside (PV-surplus self-consumption holds the master switch + consumer control;
  setback holds its enable + link). Toggling an activation updates the box status
  (verfügbar ↔ aktiv) live.
- Tariff: the dynamic price entity now uses the same **entity picker popup**
  (new 'price' unit group).

- Strategies are now **auto-detected from the configured entities** and listed on
  the Strategien page with status (aktiv / verfügbar / verfügbar (folgt) / nicht
  verfügbar) and what's still missing — PV-surplus self-consumption, wallbox
  surplus charging, dynamic-tariff load shifting, battery optimisation, absence
  setback. `GET /api/strategies`, `strategies.overview()`.
- Removed the obsolete Phase-1 footer.

- Temperaturabsenkung reworked into **groups** (persons + their rooms): a group
  is set back only when **all** its persons are away; comfort returns when anyone
  is home. Multiple groups supported. Optional **predictive pre-heating** to a
  per-group comfort time using a **learned reheat rate** (min/K, EWMA). Frost
  guard + opt-in unchanged. Full-object `POST /api/thermostats` with server-side
  sanitising; live presence shown per group.

- Mobile: the sidebar collapses into a slide-in drawer; a white hamburger icon
  (from SmartHub) appears on the red header to toggle it, with a backdrop and
  auto-close on navigation. Desktop layout unchanged.

- New **Thermostate** settings page (Einstellungen → Thermostate): absence
  temperature setback for room/radiator thermostats (concept 6.6). Add named
  thermostats (climate entity + comfort/eco °C), a global presence entity, frost
  guard and a master switch. A new engine sets eco on away and comfort on home
  (opt-in, respects frost, no-op while presence is unknown). HA `call_service`
  now supports service data (climate.set_temperature).
- Power-flow: wider spacing for expanded sub-power circles (readable labels).

- Merged the forecast into the **Verlauf** view (removed the separate "Prognose"
  menu item): the forecast is drawn as **dashed lines in the same colours** as
  the history; chart colours now match the dashboard. Added **pan ◀/▶** buttons
  and a **free from/to** datetime selection (alternative to 24 h / 7 d / 30 d).
  The history API accepts an explicit `from`/`to` window; a time-based x-axis
  with a "now" marker aligns history and forecast.
- PV surplus is now clamped to **≥ 0** (no negative "surplus" when importing) —
  in the live balance, the recorded history and the forecast.
- History and forecast charts: shared renderer with **nice y-axis ticks, subtle
  horizontal/vertical grid lines and multiple x-axis time labels**.

- Power-flow diagram keeps a **configured device visible even when its entities
  are temporarily unavailable** (shows "–" instead of dropping the node);
  `balance` marks loads `configured` and reports unavailable parts as None.
- Tooltips on the setup buttons (Wählen/Ändern, clear ×, remove −, add, Entfernen,
  expand +/−, close).
- Setup page made compact: each device is now a **collapsible panel** (summary
  shows name + entity count), rows are tight and single-line where possible, and
  named powers/energies/circuits render as inline chips.
- UI cleanup: removed the "Auswahl der Entitäten" view; **Einrichtung** moved
  under **Einstellungen** (Einstellungen → Grundeinstellungen / Einrichtung).
  Tariffs merged into Grundeinstellungen and **pre-filled from the Energy
  dashboard** (price / feed-in / dynamic price entity) when not yet entered.
  Removed the global sign-invert checkboxes (per-instance invert is in the wizard).
- Wizard redesigned to a uniform **instance pattern**: setup starts empty with
  "… hinzufügen" buttons; every genus (PV, battery, heat pump, heating rod,
  wallbox, consumer) is an addable, renameable, removable instance — only the
  grid stays a fixed section. Entity pickers collapse to a summary after
  selection. Heat pump (and any genus) supports **multiple named powers/energies**
  (two pumps + auxiliary heater) and **heating circuits** (temperature + setpoint).
  Controllable instances get a **control radio** (switch via strategy / setpoint)
  that then asks for the actuator entity. Driven by a declarative
  `setup_catalog.INSTANCE_KINDS`; the whole config is posted and **sanitised**
  server-side; the old flat beta config is migrated automatically.
- Power-flow diagram: one **summary circle per device** with a **"+"** that
  expands its individual sub-powers as circles to the right (`balance` now emits
  `loads` with `parts`).
- Energy-dashboard pre-fill now **derives the power (and battery SoC) entity from
  the same HA device** as the configured energy entity — for PV, grid and battery
  — so power slots get pre-selected even when only energy entities are set up.
- Entity selection moved into a **popup dialog** (search + ranked list) opened by
  an "Ändern/Wählen" button, keeping the setup page clean.
- Suggestions now include **diagnostic/config entities** (heat-pump powers are
  often diagnostic) — previously hidden, so search couldn't find them; they rank
  slightly below primary entities. Same for device-based power derivation.
- Wizard: **free, user-named consumers** ("Weitere Verbraucher", e.g. "Allgemein",
  "Wohnungen") — each with its own power/energy entity (multi). They appear as
  extra nodes in the power-flow diagram and as groups in the device view.
- Dashboard: native animated **power-flow diagram** (SVG) — house in the centre
  with PV, grid (import/export direction), battery (charge/discharge + SoC) and
  the configured loads (heat pump, wallbox) as nodes; flow lines animate in the
  direction of energy flow with width scaled by power. Fed by `/api/flow`
  (balance now also reports wallbox power `ev_w`).
- Wizard fixes: multi-select (PV) no longer accumulates silently — already
  selected entities that the current search hides are now pinned (and can be
  unchecked), and the list re-renders after each change. The invert flag
  (grid / battery) is now also visible in the device view, which shows the
  sign-adjusted live power.
- Wizard: added the **wallbox / EV charger** category (charging power + energy +
  control actuators: charge-current setpoint and on/off), prefilled from the
  Energy dashboard's named device consumption.
- Heat pump now supports **multiple entities per quantity**: several power and
  energy meters (e.g. two pumps, summed), plus multi temperature sensors
  (heating circuits, DHW/buffer tanks — shown in the device view) and multiple
  control actuators (climate entities / setpoints per circuit). Energy-dashboard
  prefill accumulates several matching device-consumption entries into a list.

- Guided setup wizard ("Einrichtung"): instead of unreliable auto-classification,
  the user assigns the entities the agent really needs per logical category
  (v1: PV, heat pump, grid), choosing from HA-ranked suggestions — independent of
  which HA device an entity belongs to (solves scattered heat-pump entities and
  power measured by a separate Shelly PM3). New `setup_catalog.py` (slot catalog)
  and `suggest.py` (ranking + energy-prefs prefill); endpoints under `/api/setup/*`.
- Pre-fill from the HA Energy dashboard (`energy/get_prefs`): solar/grid power
  (`stat_rate`), energy meters, price entity and named device consumption
  (heat pump) are proposed top-of-list; one-click "Aus Energy-Dashboard übernehmen".
- The live energy balance now uses this explicit configuration once PV or grid
  power is set (`aggregator.balance_from_config`), falling back to the legacy
  role-based aggregation otherwise.
- Wizard now also covers the **battery** (charge/discharge power + SoC, sign
  flag; included in the balance: house = pv + grid − battery) and **control
  actuators** — for the heat pump a climate/thermostat entity or a number
  setpoint for the temperature setback/raise (marked "Stellgröße").
- Device view reworked: entities grouped by logical category (PV / battery /
  heat pump / grid) with live values, regardless of their HA device
  (`GET /api/categories`).
- App version shown in the header.
- Tests for the suggestion ranking, energy-prefs prefill (incl. battery) and
  config-based balance (incl. battery).

- Phase 2 (forecast): history-based household consumption forecast
  (recency-weighted hour-of-day load profile, weekday/weekend split) with a
  backtest of forecast accuracy (MAE/MAPE).
- Phase 2 (forecast): PV forecast from Home Assistant. Primary source is the
  Energy-dashboard `energy/solar_forecast` (Forecast.Solar; HA-cached, no
  upstream API hit, no entity config needed); a configurable PV-forecast entity
  (Solcast `detailedForecast`, generic list) is the fallback. The solar forecast
  is pulled on connect and refreshed every 15 min. Plus the resulting PV-surplus
  forecast (surplus = PV − load) — all via `GET /api/forecast`.
- New "Prognose" dashboard view: 24 h consumption/PV/surplus chart, kWh summary
  and forecast-error figure.
- Add unit-test setup (`pytest`, `requirements-dev.txt`) covering the forecast.

## 0.1.0

- First version: detection and curation of energy-related entities, live energy
  flow, history, consumer configuration, tariffs (purchase price/feed-in
  compensation), savings calculation with selectable baseline, and
  (off-by-default) PV-surplus control.
