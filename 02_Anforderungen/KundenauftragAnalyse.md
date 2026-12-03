# Kundenauftragsanalyse – HTL-Parken

## 1. Ausgangssituation (IST-Zustand)

An der HTL stehen zu wenige Parkplätze zur Verfügung. Besonders nach 7:30 Uhr müssen Schüler und Lehrpersonen häufig lange nach einem Parkplatz suchen. Dadurch entstehen Verspätungen und es wird teilweise auf nicht dafür vorgesehenen Flächen geparkt.

Am Nachmittag sind laut Erstgespräch häufig wieder Parkplätze frei. Bei Schulveranstaltungen verschärft sich die Situation. Auch Feuerwehrzufahrten, Lieferzonen und umliegende Wohnstraßen sind betroffen. Zusätzliche Parkplätze können laut Direktion nicht errichtet werden.

## 2. Kundenauftrag

Der Auftrag besteht darin, ein organisatorisches Konzept zur Verbesserung der Parkplatzsituation zu entwickeln und eine unterstützende Web- oder Mobile-Anwendung namens **HTL-Parken** zu planen.

Im Rahmen des ITP-Projekts wird die Umsetzung nach Scrum geplant, nicht programmiert. Die Unterlagen sollen einem anderen Entwicklungsteam einen unmittelbaren Einstieg ermöglichen.

## 3. Zielsetzung (SOLL-Zustand)

- Parkplatzsuche und dadurch verursachte Verspätungen reduzieren.
- Bestehende Parkmöglichkeiten effizient und nachvollziehbar nutzen.
- Unerlaubtes Parken reduzieren sowie Feuerwehrzufahrten und Lieferzonen freihalten.
- Fahrgemeinschaften und alternative Verkehrsmittel fördern.
- Parkplatzorganisation bei Schulveranstaltungen verbessern.
- Anrainer entlasten und personenbezogene Daten schützen.

### Product Goal (Vorschlag)

Eine effizientere, faire und datenschutzfreundliche Nutzung der bestehenden Parkmöglichkeiten an der HTL ermöglichen, um Parkplatzsuche und verkehrsbedingte Konflikte zu reduzieren.

## 4. Stakeholder und Kundenwünsche

| Stakeholder | Wünsche bzw. Interessen | Abgeleiteter Bedarf |
|---|---|---|
| Schüler und Lehrpersonen | Morgens weniger Parkplatzsuche; nachmittags freie Plätze nutzen | Übersicht über Parkmöglichkeiten und zeitabhängige Nutzung |
| Personalvertretung | Fixe Lehrerparkplätze mit Namensschild | Verlässliche Parkberechtigungen; konkrete Regelung noch zu klären |
| Schüler mit Auto | Fahrgemeinschaften; wissen, wo Parken erlaubt ist | Freiwillige Fahrgemeinschaften und klare Parkinformationen |
| Schulwart | Freie Feuerwehrzufahrten und Lieferzonen | Eindeutige Kennzeichnung gesperrter Flächen |
| Direktion | Organisation bei Veranstaltungen; keine neuen Parkplätze | Bessere Nutzung vorhandener Flächen und Veranstaltungsplanung |
| Stadtgemeinde | Weniger Belastung der Wohnstraßen; nahe Bushaltestelle berücksichtigen | Informationen zu alternativen Anreisemöglichkeiten |
| Datenschutzverantwortliche | Kennzeichen und Wohnorte schützen | Datensparsame Lösung mit geregelten Zugriffsrechten |
| Anrainer (ergänzt) | Weniger parkbedingte Konflikte | Entlastung der umliegenden Wohnstraßen |
| Eltern und Besucher (ergänzt) | Verständliche Anreise- und Parkinformationen bei Veranstaltungen | Leicht zugängliche Informationen für Gäste |

Die letzten beiden Gruppen wurden aus dem Auftrag abgeleitet und sind noch nicht als eigenständige Ansprechpartner bestätigt.

## 5. Kritische Betrachtung der Kundenwünsche

| Konflikt / Problem | Analyse | Möglicher Lösungsansatz (noch offen) |
|---|---|---|
| Fixe Lehrerparkplätze vs. allgemeiner Parkplatzmangel | Dauerhaft zugewiesene Plätze könnten bei Abwesenheit ungenutzt bleiben. | Zeitabhängige Berechtigungen oder Freigabe ungenutzter Plätze prüfen. |
| Parkplatzverfügbarkeit vs. fehlende Belegungsdaten | Ohne verlässliche Erfassung kann die Anwendung keine tatsächlich freien Plätze garantieren. | Parkzonen und bekannte Kapazitäten anzeigen; Reservierung oder freiwillige Statusmeldungen prüfen. |
| Fahrgemeinschaften vs. Datenschutz | Exakte Wohnadressen und Kennzeichen müssen nicht öffentlich sichtbar sein. | Freiwillige Vermittlung anhand grober Regionen und vereinbarter Treffpunkte prüfen. |
| Schulveranstaltungen vs. normaler Schulbetrieb | Besucher erhöhen zeitweise die Nachfrage. | Gesonderte Park- und Anreiseinformationen für Veranstaltungen prüfen. |
| Verbotenes Parken vs. Parkplatzmangel | Eine App allein kann regelwidriges Parken nicht verhindern. | Parkregeln klar kommunizieren und organisatorische Maßnahmen mit der Schule abstimmen. |

## 6. Rahmenbedingungen

| Vorgabe | Beschreibung |
|---|---|
| Entwicklungsteam | 3 Schüler |
| Kapazität | 2 Stunden pro Person und Woche |
| Dauer | 3 Wochen, 3 Sprints à 1 Woche |
| Kapazität pro Sprint | 6 Personenstunden |
| Gesamtkapazität | 18 Personenstunden inklusive projektbezogener Tätigkeiten |
| Endtermin | Vor Weihnachten |
| Infrastruktur | Keine zusätzlichen Parkplätze |
| Datenschutz | Kennzeichen und Wohnorte dürfen nicht unbefugt offengelegt werden |

Aufgrund der geringen Entwicklungskapazität muss der Funktionsumfang priorisiert werden. Eine vollständige Echtzeit-Parkplatzüberwachung oder umfangreiche Automatisierung wird nicht ohne Prüfung eingeplant.

## 7. Offene Fragen an den Kunden

- Wie viele Parkplätze gibt es, wo befinden sie sich und wem stehen sie zur Verfügung?
- Welche bestehenden Parkregeln und Parkberechtigungen gelten?
- Müssen Lehrpersonen tatsächlich dauerhaft einen eigenen Parkplatz erhalten oder genügt eine verlässliche Parkmöglichkeit?
- Wer entscheidet über die Vergabe und Freigabe von Parkplätzen?
- Gibt es bereits Daten oder technische Möglichkeiten zur Erfassung der Belegung?
- Wie sollen Verstöße, Nichtantritte oder überzogene Reservierungen behandelt werden, falls Reservierungen vorgesehen sind?
- Welche Parkflächen dürfen Besucher bei Veranstaltungen nutzen?
- Welche Daten dürfen gespeichert werden, wer darf sie einsehen und wie lange werden sie benötigt?
- Welche Möglichkeiten zur Anmeldung und welche technische Infrastruktur stehen zur Verfügung?
- Woran soll der Kunde erkennen, dass die Lösung erfolgreich ist?

## 8. Erste Erfolgskriterien

Die folgenden Kriterien sind Vorschläge und müssen mit dem Kunden abgestimmt werden:

| Kriterium | Mögliche Überprüfung |
|---|---|
| Kürzere Parkplatzsuche | Vergleich der durchschnittlichen Suchdauer vor und nach Einführung |
| Effizientere Nutzung | Anteil genutzter Plätze zu unterschiedlichen Tageszeiten |
| Weniger Parkverstöße | Anzahl gemeldeter Verstöße und blockierter Zufahrten |
| Förderung von Fahrgemeinschaften | Anzahl freiwillig gebildeter Fahrgemeinschaften |
| Verständliche Parkinformationen | Test mit Schülern, Lehrpersonen und Besuchern |
| Datenschutz | Prüfung der gespeicherten Daten und Zugriffsrechte |

Konkrete Zielwerte können erst nach Erhebung des IST-Zustands und Abstimmung mit dem Kunden festgelegt werden.

## 9. Fazit und weiteres Vorgehen

Das Parkplatzproblem lässt sich nicht allein durch eine Anwendung lösen. Es ist eine Kombination aus organisatorischen Maßnahmen und digitaler Unterstützung notwendig. Die Anforderungen aus dem Erstgespräch sind teilweise widersprüchlich und müssen vor der detaillierten Planung geklärt werden.

Als Nächstes werden die offenen Fragen besprochen, ein realistisches Lösungskonzept festgelegt und daraus User Stories für das Product Backlog abgeleitet. Anschließend werden die Anforderungen priorisiert, geschätzt und auf die drei geplanten Entwicklungssprints verteilt.

---

**Quelle:** Scrum-Projekt, ITP · 4AHIT · Schuljahr 2026/27, Folien 2–7 und 15. Lösungsansätze, ergänzte Stakeholder und Erfolgskriterien sind eigene Vorschläge, keine bestätigten Kundenentscheidungen.
