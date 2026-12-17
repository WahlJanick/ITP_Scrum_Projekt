# Change Request CR-01: Elternsprechtag im Jänner

## Ausgangslage und Kundenmeldung

**CR-01 · 10.12.2026 · HTL-Parken · Unterrichtssimulation**

Die abgeschlossene Sprint-1-Demo zeigt die Karte für den regulären Schulbetrieb: bestätigte Parkflächen, Regeln nach Ankunftszeit, Schülerfilter, Lehrerreservierungen und gekennzeichnete Zufahrten. Die Karte ist ohne Anmeldung erreichbar. Einen eigenen Veranstaltungsmodus zeigt sie noch nicht.

**Simulierte Nachricht der Direktion (Meldung B):** Danke für die Karten-Demo. Die Baustelle dauert länger. Für den Elternsprechtag im Jänner rechnen wir mit rund 500 Eltern, die mit dem Auto kommen. Bitte gebt uns eine Parkübersicht, die wir vorab mit der Einladung verschicken können. Zeigt, wo Gäste parken dürfen, welche Ausweichplätze freigegeben sind und welche Zufahrten frei bleiben müssen.

**Offene Rückfragen:** Wann beginnt und endet die Veranstaltung genau? Welche Ausweichflächen gibt die Gemeinde frei, mit welchen Auflagen? Wer bestätigt die Veröffentlichung und verschickt den Link? Bis zur Bestätigung verwendet die Demo gekennzeichnete Beispieldaten. Die Zahl der Anreisenden ist keine Stellplatzkapazität.

## Entscheidung des Product Owners

Meldung B hat für Sprint 2 Vorrang: Die bestehende Karte erhält eine eigene Veranstaltungsansicht mit einer parallel lesbaren Textliste. Die Direktion verteilt den Link über die Einladung bzw. den Schulkanal. Es gibt keine Reservierung, keine Kennzeichenerfassung und keine Zusage freier Plätze in Echtzeit.

Die Meldungen Y (Zwischen-Demo) und Z (Barrierefreiheit) gelten zusätzlich. Die Demo am Ende von Sprint 2 zeigt denselben Ablauf aus Sicht der Direktion und der Eltern.

Meldung A (18 Allee-Plätze, nur Mo–Do und nicht bei Veranstaltungen) kommt nicht in die Elternsprechtagsübersicht. Mit der Gemeinde sind eine faire Freigabe und Kontrolle ohne Kennzeichenspeicherung zu klären. Meldung D (vier E-Ladeplätze; auf der Reviewfolie C) blieb am 10.12. zunächst zur Klärung im Product Backlog: Regeln zur Ladedauer, Freigabe und Auswirkung auf Standardplätze sind offen.

## Betroffene Stories und Akzeptanzkriterien

Die Story Points stammen aus der Schätzung auf dem Trello-Board. Für Sprint 2 sind die drei Teilstories wegen des Kundentermins Must. Story Points sind keine Personenstunden.

### P-09 · Veranstaltungsregeln (5 SP)

* Die Direktion kann für den Elternsprechtag Start, Ende und Sonderregeln hinterlegen. Außerhalb des Zeitfensters werden sie nicht als aktuell gültig dargestellt.
* Die Veranstaltungsübersicht nennt Feuerwehrzufahrt und Lieferzone im Text als nicht zum regulären Parken vorgesehen. Reguläre und besondere Regeln sind unterscheidbar, auch ohne Farben.

### P-10 · Teilbare Parkhinweise (2 SP)

* Der von der Direktion kopierte Link öffnet am Handy ohne Anmeldung direkt die richtige Veranstaltung mit Anfahrt und Parkhinweisen, einschließlich bestätigter Ausweichplätze, sofern vorhanden.
* Der vollständige Inhalt ist neben der Karte als Text verfügbar; Links und Bedienelemente können per Tastatur genutzt werden und haben einen sichtbaren Fokus.

### P-11 · Geprüfte Ausweichplätze (3 SP)

* Nur von der Gemeinde bestätigte Flächen erscheinen als Empfehlung, jeweils mit Lage, erlaubten Zeiten und bekannten Einschränkungen. Für den fiktiven Demo-Test sind Beispieldaten klar gekennzeichnet.
* Die Allee wird bei dieser Veranstaltung nicht als Parkoption angeboten. Fehlen bestätigte Alternativen, steht das ausdrücklich in der Übersicht.

## Definition of Done – Ergänzung für Barrierefreiheit

* Alle Parkhinweise sind auch als Textliste verfügbar. Sperren, Reservierungen und Sonderregeln sind beschriftet und nicht nur durch Farbe oder Kartensymbole erkennbar.
* Alle Bedienelemente sind per Tastatur nutzbar. Der Fokus ist sichtbar, und Buttons, Links und Eingabefelder haben verständliche Beschriftungen für Screenreader.
* Audio- und Videoinhalte haben eine Textalternative bzw. Untertitel, sofern solche Inhalte verwendet werden.
* Ein anderes Teammitglied prüft die Kriterien und hält das Ergebnis auf der Trello-Karte fest.

## Sprint-Backlog nach CR-01

**Sprint 2: 16 SP** (P-08: 5, P-09: 5, P-10: 2, P-11: 3, P-15: 1). Davon entfallen **10 SP** auf die drei durch CR-01 geänderten Stories P-09 bis P-11.

**Sprint 3, Plan nach CR-01 am 10.12.2026: 17 SP.** P-03 (2 SP) und P-12 (2 SP) wurden aus Sprint 2 verschoben. P-05 (13 SP, Could) war bereits davor eingeplant. Allee- und Ladeplätze waren zu diesem Zeitpunkt noch im Product Backlog.

**Sprint 3, Endstand am 17.12.2026: 9 SP.** In der Demo umgesetzt: P-03 (2 SP), P-12 (2 SP), P-16 (3 SP) und P-17 (2 SP). P-05 und P-14 bleiben im Product Backlog. Reale Freigaben für Allee- und Ladeplätze sind noch offen.

## Kapazität, Board und Review

Die Unterrichtskapazität bleibt bei 6 Personenstunden. Vor CR-01 war P-05 als Could in Sprint 3 vorgesehen. Durch CR-01 werden P-03 (Stoßzeiten, 2 SP) und P-12 (Fußweg ab Bushaltestelle, 2 SP) aus Sprint 2 in Sprint 3 verschoben; der dafür vorgesehene 2-h-Block geht an den Elternsprechtag. Neuer Plan: 1 h Planung/Rückfragen, 2 h Anpassung der Demo-Dokumentation und Ansichten, 1 h Barrierefreiheitscheck, 1 h Review/Protokoll, 1 h Board/Git (PDF-Export erst zum Abschluss). Die 6 h beziehen sich auf die Unterrichtsplanung und Demo, nicht auf eine Produktivimplementierung.

Trello: Karte „Change Request – CR-01 Elternsprechtag“ anlegen, P-09/P-10/P-11 verlinken und den Tausch dokumentieren. Im Review den Direktlink, die Textliste und den Ausschluss gesperrter Flächen zeigen. Der genaue Termin und wirklich freigegebene Flächen bleiben bis zur Rückmeldung offen.

Grundlage: 01\_Scrum-Projekt\_Sprint2.pdf, S. 5–6; 02\_Sprint2\_Kundenmeldungen\_alle.pdf, S. 12–18. Der Nachrichtentext und die Entscheidung sind für die Unterrichtssimulation formuliert.

