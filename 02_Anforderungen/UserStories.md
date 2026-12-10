# User Stories – HTL-Parken

### P-01 · Parkplatzkarte

**Story Points:** 5

Als Person, die mit dem Auto zur HTL fährt, möchte ich die erlaubten Parkflächen auf einer Karte sehen, damit ich direkt eine geeignete Parkzone anfahren kann.

**Priorität:** Must

**Akzeptanzkriterien:**

- Die Karte zeigt die HTL und die bestätigten Parkflächen an der richtigen Stelle.
- Beim Antippen einer Parkfläche erscheint ihr Name. Unbestätigte Flächen werden nicht als Parkoption angezeigt.

### P-02 · Parkregeln nach Uhrzeit

**Story Points:** 3

Als Lehrperson oder Schüler:in mit Nachmittagsunterricht möchte ich die Parkregeln für meine Ankunftszeit sehen, damit ich weiß, welche Flächen ich am Nachmittag nutzen darf.

**Priorität:** Must

**Akzeptanzkriterien:**

- Ich kann einen Tag und eine Ankunftszeit auswählen.
- Die Karte zeigt für diese Zeit, wer auf welcher Fläche parken darf. Wenn ich eine Zeit auswähle, für die andere Regeln gelten, ändert sich die Anzeige.

### P-03 · Stoßzeiten erkennen

**Story Points:** 2

Als Person, die morgens zur HTL fährt, möchte ich sehen, wann die Parkplätze erfahrungsgemäß knapp sind, damit ich rechtzeitig eine Alternative einplanen kann.

**Priorität:** Could

**Akzeptanzkriterien:**

- Die Website zeigt typische Uhrzeiten, zu denen Parkplätze knapp sind.
- Die Zeiten sind als Erfahrungswerte gekennzeichnet. Die Anzeige behauptet nicht, dass aktuell Plätze frei oder belegt sind.

## Schüler:innen mit Auto

### P-04 · Erlaubte Schülerparkplätze finden

**Story Points:** 2

Als Schüler:in mit Auto möchte ich die Karte nach Flächen filtern, die ich als Schüler:in nutzen darf, damit ich nicht versehentlich auf einem Platz für Lehrpersonen parke.

**Priorität:** Could

**Akzeptanzkriterien:**

- Mit dem Filter „Schüler:innen“ werden nur Flächen angezeigt, auf denen Schüler:innen parken dürfen.
- Wenn es keine passenden Flächen gibt, erscheint ein Hinweis.

### P-05 · Fahrgemeinschaft finden

**Story Points:** 13

Als Schüler:in mit Auto möchte ich über einen ungefähren Startort und eine Abfahrtszeit passende Fahrgemeinschaften finden, damit wir nicht zu dritt mit drei Autos zur HTL fahren.

**Priorität:** Could
**Vor CR-01: Sprint 3.**

**Akzeptanzkriterien:**

- Ich kann nach einem ungefähren Startort und einer Abfahrtszeit suchen.
- Passende Einträge zeigen den Ortsteil oder öffentlichen Treffpunkt und die Abfahrtszeit. Gibt es keinen Treffer, erscheint ein Hinweis.

## Personalvertretung

### P-06 · Reservierte Stellplätze erkennen

**Story Points:** 3

Als Mitglied der Personalvertretung möchte ich sehen, welche Stellplätze zu welchen Zeiten für Lehrpersonen reserviert sind, damit diese verlässlich wissen, wo sie parken dürfen.

**Priorität:** Could

**Akzeptanzkriterien:**

- Reservierte Stellplätze sind als „Für Lehrpersonen reserviert“ gekennzeichnet.
- Beim Antippen sehe ich die Tage und Uhrzeiten der Reservierung. Außerhalb dieser Zeiten wird keine aktive Reservierung angezeigt.

## Schulwart

### P-07 · Zufahrten und Lieferzone sichtbar machen

**Story Points:** 5

Als Schulwart möchte ich Feuerwehrzufahrt und Lieferzone auf der Karte eindeutig als Bereiche ohne reguläre Parkmöglichkeit kennzeichnen können, damit sie freigehalten werden.

**Priorität:** Must

**Akzeptanzkriterien:**

- Der Schulwart kann Flächen als „Feuerwehrzufahrt“ oder „Lieferzone“ kennzeichnen.
- Nach dem Speichern steht auf der Karte „Kein reguläres Parken“. Die Flächen werden nicht als Parkplatz vorgeschlagen.

### P-08 · Vorübergehende Sperren melden

**Story Points:** 5

Als Schulwart möchte ich Parkflächen für einen bestimmten Zeitraum als gesperrt markieren können, damit niemand wegen einer Lieferung oder Baustelle umsonst dorthin fährt.

**Priorität:** Should

**Akzeptanzkriterien:**

- Der Schulwart kann eine Parkfläche mit Start- und Endzeit sperren. Ein Ende vor dem Start wird nicht gespeichert.
- Während der Sperre ist die Fläche als „Gesperrt“ markiert und wird nicht als Parkoption angezeigt. Danach gelten wieder die normalen Parkregeln.

## Direktion

### P-09 · Veranstaltungsregeln veröffentlichen

**Story Points:** 5

Als Mitglied der Direktion möchte ich für Veranstaltungen wie den Elternsprechtag oder den Tag der offenen Tür zeitlich begrenzte Parkregeln veröffentlichen, damit sie von den Regeln für den normalen Schulbetrieb unterscheidbar sind.

**Priorität:** Must

**Akzeptanzkriterien:**

- Die Direktion kann für eine Veranstaltung Parkregeln mit Start- und Endzeit veröffentlichen.
- Während dieser Zeit zeigt die Website die Sonderregeln mit dem Namen der Veranstaltung. Vorher und danach werden sie nicht als aktuell gültig angezeigt.

### P-10 · Parkhinweise mit Gästen teilen

**Story Points:** 2

Als Mitglied der Direktion möchte ich einen direkt teilbaren Link zu den Parkhinweisen einer Veranstaltung haben, damit Gäste die Anfahrt und erlaubte Ausweichplätze schon vor der Abfahrt kennen.

**Priorität:** Must

**Akzeptanzkriterien:**

- Die Direktion kann für eine veröffentlichte Veranstaltung einen Link kopieren.
- Der Link öffnet ohne Anmeldung die Hinweise zur richtigen Veranstaltung mit Anfahrt und bestätigten Ausweichparkplätzen, sofern es welche gibt.

## Stadtgemeinde

### P-11 · Geprüfte Ausweichparkplätze anzeigen

**Story Points:** 3

Als zuständige Person der Stadtgemeinde möchte ich, dass die Website bestätigte öffentliche Ausweichparkplätze samt geltenden Parkregeln empfiehlt, damit bei vollen Schulparkplätzen weniger Autos in den Wohnstraßen nach einem Platz suchen.

**Priorität:** Must

**Akzeptanzkriterien:**

- Die Website empfiehlt nur öffentliche Ausweichparkplätze, die von der Stadtgemeinde bestätigt wurden.
- Bei jedem Parkplatz stehen Lage und geltende Regeln, etwa erlaubte Zeiten, Gebühren oder Höchstparkdauer.

### P-12 · Fußweg von der Bushaltestelle zeigen

**Story Points:** 2

Als zuständige Person der Stadtgemeinde möchte ich, dass die Website die nächstgelegene Bushaltestelle und den Fußweg zur HTL zeigt, damit Besucher:innen die Anreise ohne Auto einplanen können.

**Priorität:** Should

**Akzeptanzkriterien:**

- Die Karte zeigt den Namen und die Position der nächstgelegenen Bushaltestelle.
- Ein eingezeichneter Fußweg führt von der Haltestelle bis zum HTL-Eingang. Start und Ziel sind beschriftet.

## Datenschutz

### P-13 · Parkinfos ohne Anmeldung abrufen

**Story Points:** 1

Als datenschutzverantwortliche Person möchte ich, dass die öffentliche Karte und die Parkhinweise ohne Konto zugänglich sind, damit dafür keine personenbezogenen Daten nötig sind.

**Priorität:** Must

**Akzeptanzkriterien:**

- Die Karte und die veröffentlichten Parkhinweise lassen sich in einem privaten Browserfenster ohne Anmeldung öffnen.
- Ich kann Parkflächen antippen und die Hinweise lesen, ohne persönliche Daten einzugeben.

### P-14 · Wohnadressen bei Fahrgemeinschaften schützen

**Story Points:** 3

Als datenschutzverantwortliche Person möchte ich, dass Fahrgemeinschaften nur einen Ortsteil oder öffentlichen Treffpunkt angeben können und keine Wohnadresse, damit private Wohnorte nicht offengelegt werden.

**Priorität:** Won’t

**Akzeptanzkriterien:**

- Beim Erstellen einer Fahrgemeinschaft kann ich als Startort nur einen Ortsteil oder einen öffentlichen Treffpunkt auswählen.
- Es gibt kein Feld für eine private Wohnadresse. In der Trefferliste steht nur der gewählte Ortsteil oder Treffpunkt.

### P-15 · Keine Kennzeichen erfassen

**Story Points:** 1

Als datenschutzverantwortliche Person möchte ich, dass die Website keine Kennzeichen abfragt oder speichert, damit Fahrzeuge nicht einzelnen Personen zugeordnet werden können.

**Priorität:** Must

**Akzeptanzkriterien:**

- Kein Formular auf der Website fragt ein Kennzeichen ab.
- Die Website speichert keine Kennzeichen, auch nicht bei Fahrgemeinschaften.
