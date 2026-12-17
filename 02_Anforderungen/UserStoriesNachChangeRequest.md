# User Stories nach Change Request CR-01

Die folgenden Akzeptanzkriterien gelten für die Elternsprechtags-Demo. Unveränderte Stories und Schätzungen stehen in [UserStories.md](UserStories.md). Hintergrund und Definition of Done: [ChangeRequest.md](../Sprint_02/ChangeRequest.md).

**Sprint 2: 16 SP** (P-08: 5, P-09: 5, P-10: 2, P-11: 3, P-15: 1). Davon entfallen **10 SP** auf die drei durch CR-01 geänderten Stories P-09 bis P-11.

### P-09 · Veranstaltungsregeln veröffentlichen

**Priorität:** Must · **Story Points:** 5

- Die Direktion kann für den Elternsprechtag eine Startzeit, eine Endzeit und eigene Parkregeln hinterlegen.
- Die Übersicht zeigt, wann die Sonderregeln gelten. Außerhalb dieses Zeitraums werden sie nicht als aktuell angezeigt.
- Feuerwehrzufahrt und Lieferzone sind im Text als „Kein reguläres Parken“ gekennzeichnet. Die Sonderregeln sind auch ohne Farbcodes erkennbar.

### P-10 · Parkhinweise mit Gästen teilen

**Priorität:** Must · **Story Points:** 2

- Die Direktion kann einen Link zu den veröffentlichten Parkhinweisen kopieren.
- Der Link öffnet am Handy ohne Anmeldung direkt die Hinweise zum Elternsprechtag mit Anfahrt und, sofern vorhanden, bestätigten Ausweichplätzen.
- Alle Parkhinweise sind auch ohne Karte als Text lesbar. Links und Bedienelemente sind per Tastatur erreichbar und zeigen einen sichtbaren Fokus.

### P-11 · Geprüfte Ausweichparkplätze anzeigen

**Priorität:** Must · **Story Points:** 3

- Empfohlen werden nur von der Gemeinde bestätigte Ausweichparkplätze. Jeder Eintrag nennt Lage, erlaubte Zeiten und bekannte Einschränkungen.
- Die Allee wird beim Elternsprechtag nicht als Parkoption angezeigt.
- Wenn keine Ausweichplätze bestätigt sind, steht das ausdrücklich in der Übersicht. Beispieldaten in der Demo sind als solche gekennzeichnet.

P-08 und P-15 bleiben in Sprint 2; ihre Akzeptanzkriterien ändern sich nicht.

**Sprint 3: 17 SP** (P-03: 2, P-05: 13, P-12: 2). P-05 war bereits vor CR-01 mit Priorität **Could** für Sprint 3 eingeplant. P-03 und P-12 kamen durch die Verschiebung aus Sprint 2 dazu. Allee- und E-Ladeplätze bleiben zur Klärung im Product Backlog.

## Product Backlog: Meldungen A und C

Beide Storys bleiben im Product Backlog und zählen nicht zu den Sprint-Punkten.

### P-16 · Alleeplätze im Regelbetrieb anzeigen (Meldung A)

**Priorität:** Should · **Story Points:** 3

Als Person, die zur HTL fährt, möchte ich sehen, wann ich die Parkplätze in der Allee nutzen darf, damit ich nicht zu einer gesperrten Zeit hinfahre.

**Akzeptanzkriterien:**

- Nach Freigabe durch die Gemeinde werden die 18 Alleeplätze in Karte und Textliste nur von Montag bis Donnerstag im regulären Schulbetrieb als Parkoption angezeigt.
- Freitag bis Sonntag und während Veranstaltungen wird die Allee nicht als Parkoption angeboten. Der Ausschluss beim Elternsprechtag ist bereits in P-11 festgehalten.
- Die Darstellung der Parkregeln funktioniert ohne Kennzeichenerfassung. Die Gemeinde muss Freigabe und Kontrolle noch klären.

### P-17 · E-Ladeplätze erkennen (Meldung C laut Reviewfolie)

**Priorität:** Could · **Story Points:** 2

Als Person mit E-Auto möchte ich die Ladeplätze und ihre Nutzungsregeln sehen, damit ich weiß, wo und unter welchen Bedingungen ich laden darf.

**Akzeptanzkriterien:**

- Sobald die vier Ladeplätze freigegeben sind, sind sie auf der Karte und in der Textliste als Ladeplätze gekennzeichnet.
- Die Übersicht zeigt die bestätigten Nutzungsregeln, insbesondere berechtigte Nutzer:innen und maximale Ladedauer. Unbestätigte Regeln werden nicht als gültig angezeigt.
- Flächen, die als Ladeplätze reserviert sind, werden im entsprechenden Zeitraum nicht gleichzeitig als reguläre Parkplätze angezeigt.

*Die Reviewfolie nennt die Ladestationen Meldung C; in der bisherigen CR-01-Dokumentation stehen sie als Meldung D. Beide Verweise beziehen sich hier auf die vier Ladeplätze.*
