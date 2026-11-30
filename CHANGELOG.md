# Changelog – Winterdienst

Öffentliches Änderungsprotokoll der Winterdienst-Plattform. Neueste Version zuerst.

## v1.1.23 — Security fixes: tenant deactivation, import guard, backup hardening – 2026-11-30

### Sicherheit
- **Deaktivierte Mandanten werden vollständig gesperrt:** Beim Deaktivieren werden alle Sitzungen beendet; Anmeldung, Passwort-Zurücksetzen, öffentliche Schulungslinks und E-Mail-Versand sind für den Mandanten gesperrt. Mandanten können in der Mandantenverwaltung wieder aktiviert werden.
- **Sicherere Mitarbeiter-Importe:** Excel-Dateien werden vor dem Einlesen strukturell geprüft; gleichzeitige Importe sind begrenzt.
- **Fähigkeitsfotos:** Mitarbeitende können nur noch eigene Fotos löschen; Administratoren und Manager weiterhin alle.
- **Sicherere Backups:** Backup-Dateien sind nur noch für den Server-Benutzer lesbar; externe Backups werden verschlüsselt.

## v1.1.22 — Security updates: dependencies, Node 24, image refresh – 2026-11-29

### Sicherheit
- **Sicherheitsupdates:** Abhängigkeiten, Laufzeitumgebung (Node.js 24) und Server-Basisimages wurden auf aktuelle, abgesicherte Versionen gebracht. Keine sichtbaren Änderungen.

## v1.1.21 — Dashboard „Aktuelles“ with images and PDFs (#61) – 2026-11-29

### Neue Funktionen
- **„Aktuelles" auf dem Dashboard:** Administratoren und Manager können oben auf dem Dashboard einen Infobereich für alle Mitarbeiter pflegen – mit formatiertem Text (Überschriften, Listen, Links), Bildern und PDF-Anhängen. Einseitige PDFs werden direkt als Vorschau angezeigt, mehrseitige als Link zum Öffnen. Bilder bis 5 MB, PDFs bis 10 MB.
- Speichern zwei Personen gleichzeitig, erhält die zweite einen Hinweis und kann die aktuelle Fassung neu laden, ohne versehentlich Änderungen zu überschreiben.

## v1.1.20 – 2026-11-28

### Neue Funktionen
- **Dokumente-Übersicht:** Neuer Menüpunkt „Dokumente" für Administratoren und Manager. Er zeigt alle Dokumente der Mitarbeiter auf einen Blick – mit Filtern nach Status, Typ, Mitarbeiter und bald ablaufenden Dokumenten, Fotovorschau und direktem Freigeben oder Ablehnen. Dokumente ausgeschiedener Mitarbeiter sind als „inaktiv" gekennzeichnet. Die Seite „Freigaben" bleibt die Liste der offenen Aufgaben.

## v1.1.19 – 2026-11-28

### Neue Funktionen
- **Schulungsübersicht:** Mitarbeiter können jetzt direkt in der Übersicht als anwesend markiert werden. Administratoren und Manager können dort außerdem Teilnehmer hinzufügen und Schulungen abschließen – wie auf der Detailseite einer Schulung.

### Verbesserungen
- Nach dem Abschluss einer Schulung ist die Anwesenheit endgültig und kann nicht mehr geändert werden.
- Beim Abschließen werden alle zu diesem Zeitpunkt angemeldeten Teilnehmer berücksichtigt – auch wenn die Seite in der Zwischenzeit nicht neu geladen wurde.
- Abwesende Mitarbeiter werden beim Hinzufügen in der Übersicht gekennzeichnet.

## v1.1.18 – 2026-11-28

### Verbesserungen
- **Pflichtfelder bei Dokumenten:** Die Bezeichnung ist nur noch beim Typ „Sonstiges" Pflicht, „Berechtigt zu" nur beim Flughafenausweis. Der Typ bleibt immer Pflicht. Ohne Bezeichnung wird der Dokumenttyp als Titel angezeigt.
- **Flughafenausweis** benötigt keine Rückseite mehr.
- **Freigabe ohne Foto:** Administratoren und Manager können Dokumente und Führerscheine jetzt auch ohne Foto freigeben („Kein Foto"). Ist nur ein Foto vorhanden, gilt es als Vorderseite.
- Für einen freigegebenen Nachweis ohne Foto kann ein Foto nur noch über die Verwaltung ergänzt werden.

## v1.1.17 – 2026-11-28

### Neue Funktionen
- **Teilnehmer immer hinzufügen:** Administratoren und Manager können Mitarbeiter jetzt auch dann zu einer Schulung oder Veranstaltung hinzufügen, wenn eine Doppelbuchung besteht (z. B. Schneelogistik 1 und 2), der Termin voll ist, bereits begonnen hat oder noch nicht veröffentlicht ist. Die Ergebnisliste zeigt dazu jeweils einen Hinweis. Nur abgesagte Termine und abgeschlossene Schulungen bleiben gesperrt. Mitarbeiter selbst können sich weiterhin nicht doppelt anmelden.

### Verbesserungen
- Bei noch nicht veröffentlichten Terminen werden keine Bestätigungs- oder Entfernungs-E-Mails verschickt; Teilnehmer können dort auch wieder entfernt werden.
- Nicht veröffentlichte Termine erscheinen nicht im Dashboard oder unter „Meine Termine" der Mitarbeiter.
- Überbuchte Termine lassen sich weiter bearbeiten, solange das Teilnehmerlimit nicht gesenkt wird.

## v1.1.16 – 2026-11-28

### Verbesserungen
- **Datumseingabe auf Deutsch:** In allen Datumsfeldern kann das Datum jetzt direkt eingetippt werden, ohne dass es gelöscht wird – z. B. `05.03.2026`, `5.3.2026` oder `05032026`. Angezeigt wird immer `TT.MM.JJJJ`. Ein unvollständig eingegebenes Jahr wird nicht übernommen.

## v1.1.15 – 2026-11-28

### Verbesserungen
- **Benachrichtigung senden:** Die Vorschau hat jetzt eine feste Größe – die Schaltflächen springen beim Laden nicht mehr. Lange Betreffzeilen werden einzeilig gekürzt (vollständig beim Darüberfahren), Hinweise erscheinen direkt in der Vorschau, und während des Ladens ist ein Ladesymbol zu sehen.
- **Umschalter** (Meine Termine, Schulungsübersicht, Kalender, Vorschaubreite) behalten ihre Markierung auch bei schnellem Wechseln.
- **Suche:** Der Hinweis „Eintrag nicht gefunden" erscheint nur noch einmal.
- In der Vorlagenbearbeitung wird der Betreff weiterhin vollständig angezeigt.

## v1.1.14 – 2026-11-28

### Neu
- **Teilnehmer hinzufügen bei Veranstaltungen:** Administratoren und Manager können jetzt – wie bei Schulungen – mehrere Mitarbeiter direkt und bereits genehmigt zu einer Veranstaltung hinzufügen, solange sie veröffentlicht, nicht abgesagt und noch nicht begonnen ist. Offene Anfragen werden dabei genehmigt, die Personen erhalten die Bestätigungs-E-Mail. Auch zuvor entfernte Teilnehmer lassen sich so wieder hinzufügen.

### Verbesserungen
- Einheitlicher Hinweis „Nicht alle Teilnehmer wurden hinzugefügt" bei Schulungen und Veranstaltungen.
- Hilfe und „Fehlermeldungen A–Z" beschreiben die neue Aktion und ihre Meldungen.

## v1.1.13 – 2026-10-13

### Neu
- **Teilnehmer entfernen:** Administratoren und Manager können angefragte oder genehmigte Teilnehmer bis zum Beginn aus einer Schulung oder Veranstaltung entfernen – einzeln oder mehrere auf einmal, auch in der Schulungsübersicht. Die Anmeldung erhält den Status „Entfernt", der Platz wird frei. Auf Wunsch erhält die Person eine E-Mail (Vorlage anpassbar), optional mit Grund. Entfernte Personen können später wieder hinzugefügt werden oder sich erneut anmelden.

### Verbesserungen
- **Benachrichtigung senden:** Die Antwort kommt jetzt sofort, auch bei vielen Empfängern; die Mails werden im Hintergrund erstellt. Wer die Benachrichtigung zwischen Senden und Erstellen abbestellt, erhält keine Mail.

## v1.1.12 – 2026-10-13

### Verbesserungen
- **Benachrichtigungen bei großen Veranstaltungen:** Absagen, Terminänderungen, Abmeldungen sowie „Teilnehmer hinzufügen" und „Alle Anfragen genehmigen" werden jetzt sofort gespeichert; die zugehörigen E-Mails werden wenige Sekunden später im Hintergrund erstellt und versendet. Die Aktion bleibt dadurch auch bei sehr vielen Teilnehmern schnell und zuverlässig.

## v1.1.11 – 2026-10-12

### Neue Funktionen
- **Meine Termine:** „Alle anzeigen" im Dashboard öffnet jetzt eine Liste aller eigenen Anmeldungen zu Schulungen und Veranstaltungen – anstehende zuerst, mit Status, Filter (Anstehend, Vergangen, Alle) und Abmeldung nach den bekannten Fristen. Die Seite ist auch direkt im Menü erreichbar.
- **Schulungsübersicht:** Administratoren, Manager und Trainer sehen unter „Schulungen" alle Schulungen gruppiert nach Vorlage – mit Datum, Ort, Trainer, Auslastung, offenen Anfragen und Teilnehmern – und können Anfragen direkt genehmigen oder ablehnen oder alle Anfragen einer Schulung auf einmal genehmigen. Es gelten dieselben Regeln wie auf der Schulungsseite (keine Doppelbuchungen, Bestätigungs-E-Mail).

## v1.1.10 – 2026-10-12

### Highlights
- **Ansicht als Benutzer** für Administratoren
### Neue Funktionen
- **Ansicht als Benutzer:** Administratoren können die Anwendung bis zu 30 Minuten lang so ansehen, wie ein Mitarbeiter, Manager, Trainer oder Betrachter ihres Mandanten sie sieht – zum Beispiel, um Fragen zum Kalender oder zu Berechtigungen zu beantworten, ohne ein Passwort zu kennen. Die Ansicht ist nur lesend: Speichern, Anmelden, Freigeben, Hochladen, Passwort ändern und E-Mails versenden sind nicht möglich. Ein gut sichtbares Hinweisband zeigt, wessen Ansicht gerade läuft und wann sie endet; „Beenden“ führt zurück. Die Person wird nicht benachrichtigt, ihre eigenen Anmeldungen bleiben unberührt; Beginn und Ende werden protokolliert.

## v1.1.9 – 2026-10-12

### Neue Funktionen
- **Massenaktionen für Schulungen:** Administratoren und Manager können in der Schulungsliste mehrere Schulungen auswählen und gesammelt veröffentlichen, Trainer und Ort setzen oder Entwürfe löschen.
- **Mehrere Teilnehmer hinzufügen:** Administratoren und Manager melden auf der Detailseite einer veröffentlichten Schulung mehrere Mitarbeiter auf einmal an – direkt genehmigt, mit Bestätigungs-E-Mail.
- **Alle Anfragen genehmigen:** Administratoren, Manager und Trainer genehmigen auf der Detailseite einer Schulung alle offenen Anfragen auf einmal – in der Reihenfolge des Eingangs und nur, solange Plätze frei sind.
### Verbesserungen
- **Sortierung nach Datum und Uhrzeit:** Die Schulungsliste zeigt zuerst die kommenden Schulungen (nach Datum und Uhrzeit), dann die vergangenen. Kalender, Schichtkalender und die Schichtlisten im Dashboard sind nach Uhrzeit sortiert – ein Termin um 07:00 Uhr steht vor einem um 16:00 Uhr.
- **Dashboard-Zähler:** Das Dashboard für Mitarbeiter, Trainer und Betrachter zeigt die Anzahl der veröffentlichten, kommenden Schulungen und Veranstaltungen – jeweils mit einem Link „Alle anzeigen“.
- **Plausible Geburtsdaten:** Geburtsdaten werden nur noch gespeichert, wenn sie plausibel sind (Alter zwischen 14 und 100 Jahren) – auch beim Import.
- Auch beim gesammelten Hinzufügen und Genehmigen gilt die Regel gegen Doppelbuchungen: Wer bereits für einen anderen Termin derselben Schulung angemeldet ist oder zeitgleich einen anderen Termin hat, wird nicht hinzugefügt und in der Ergebnisliste mit dem Grund aufgeführt.

## v1.1.8 – 2026-10-11

### Highlights
- **Keine Doppelanmeldungen mehr bei Schulungen und Veranstaltungen**
### Fehlerbehebungen
- Pro Schulung ist nur noch eine Anmeldung für einen anstehenden Termin möglich. Weitere Termine derselben Schulung zeigen „Anmelden“ ausgegraut mit dem Hinweis, für welchen Termin du bereits angemeldet bist. Nach dem Beginn deines Termins kannst du dich für einen späteren Termin anmelden.
- Schulungen und Veranstaltungen, die sich zeitlich überschneiden, können nicht mehr gleichzeitig gebucht werden. Direkt aufeinanderfolgende Termine (z. B. 07–14 Uhr und 14–21 Uhr) bleiben möglich.
- Termine ohne Uhrzeit werden nicht auf Überschneidung geprüft: Überschneidungen werden nur geprüft, wenn bei beiden Terminen Start- und Endzeit eingetragen sind.
- Über den allgemeinen Anmeldelink entsteht bei erneutem Absenden mit derselben Mobilnummer keine zweite Anmeldung mehr.
- Abgelehnte Anmeldungen werden im Dashboard als „Abgelehnt“ angezeigt.

## v1.1.7 – 2026-10-11

### Verbesserungen
- Die Schulungsübersicht öffnet für Administratoren und Manager jetzt mit dem Filter **„Alle“** statt „Veröffentlicht“ – auch nach dem Anlegen einer Schulung. Entwürfe bleiben so beim Anlegen oder Bearbeiten mehrerer Schulungen sichtbar. Für alle anderen Rollen bleibt „Veröffentlicht“ die Voreinstellung.

## v1.1.6 – 2026-10-11

### Neue Funktionen
- Meldet sich ein Mitarbeiter von einer Schulung oder Veranstaltung ab, erhalten der Trainer bzw. Verantwortliche, die Manager und die Administratoren eine **E-Mail**.
- Wird Datum, Uhrzeit oder Ort einer veröffentlichten Veranstaltung geändert, erhalten die angemeldeten Teilnehmer eine **E-Mail zur Terminänderung**.
- Ein persönlicher Anmeldelink **aktiviert eine zuvor abgemeldete Anmeldung wieder**.
### Verbesserungen
- Im Kalender wird jetzt auch vor dem **Abmelden von einer Veranstaltung** nachgefragt.
- **Schicht-Entwürfe** sehen nur noch Administratoren und Manager.
- Administratoren können ihr **eigenes Mitarbeiterprofil nicht mehr archivieren** und ihre **eigene Administratorrolle nicht mehr entfernen** – so sperrt sich niemand versehentlich aus.
### Datenschutz
- Suchbegriffe der globalen Suche werden nicht mehr in der Adresszeile der Anfrage übertragen.

## v1.1.5 – 2026-10-11

### Neue Funktionen
- Administratoren können für einzelne oder mehrere Mitarbeiter eine erneute **Datenprüfung anfordern**: Die Person prüft und bestätigt ihre Daten beim nächsten Aufruf – genau wie bei der ersten Anmeldung. Die Anforderung lässt sich auch wieder zurücknehmen.
- Schulungs-Vorlagen haben jetzt ein optionales Feld **Max. Teilnehmer**. Neue Schulungen aus der Vorlage übernehmen den Wert; er bleibt änderbar.

## v1.1.4 – 2026-10-11

### Highlights
- **Von Schulungen abmelden**: Mitarbeiter können ihre Anmeldung zu einer Schulung bis 24 Stunden vor Beginn selbst zurückziehen.

### Neue Funktionen
- Auf der Detailseite einer Schulung und im Kalender gibt es für die eigene angefragte oder genehmigte Anmeldung die Schaltfläche „Abmelden“ – bis 24 Stunden vor Beginn der Schulung. Danach ist die Schaltfläche gesperrt, und ein Hinweis erklärt die Frist.
- Der frei gewordene Platz steht sofort wieder zur Verfügung. Nach einer Abmeldung erscheint die Schulung wieder unter „Offene Termine“ und kann erneut angemeldet werden.

## v1.1.3 – 2026-10-11

### Highlights
- **Daten prüfen bei der ersten Anmeldung**: Neue Mitarbeiter prüfen ihre hinterlegten Daten einmalig, direkt nachdem sie bei der ersten Anmeldung ihr eigenes Passwort festgelegt haben.

### Neue Funktionen
- Neue Mitarbeiter prüfen bei ihrer ersten Anmeldung – direkt nach dem Festlegen des eigenen Passworts – einmalig ihre hinterlegten Daten (Name, Telefonnummern, Geburtsdatum, E-Mail-Adresse, Adresse) und bestätigen sie oder korrigieren sie direkt. Erst danach steht die Anwendung zur Verfügung.
- Die Prüfung erfolgt nur ein einziges Mal; ein späteres Zurücksetzen des Passworts löst sie nicht erneut aus.

### Sicherheit & Datenschutz
- Abwesenheiten werden 24 Monate nach ihrem letzten Tag automatisch gelöscht. Die Löschung läuft jede Nacht, zum ersten Mal in der ersten Nacht nach dem Update; dabei werden auch alle bereits älteren Einträge entfernt. Gelöschte Abwesenheiten lassen sich nicht wiederherstellen.

## v1.1.2 – 2026-10-10

### Highlights
- **Nachweise selbst einreichen**: Mitarbeiter reichen Führerschein, Führerscheinklassen und sonstige Dokumente jetzt selbst ein. Die Verwaltung prüft und gibt sie frei.
- **Suche**: Neu ist die Suche im Kopfbereich. Sie findet Mitarbeiter, Schulungen, Veranstaltungen, Vorlagen, Schichten und Qualifikationen, auf Wunsch eingeschränkt auf einen Bereich. Es erscheint nur, was Sie ohnehin sehen dürfen.

### Neue Funktionen
- Unter „Meine Nachweise“ Führerschein, Klassen und sonstige Dokumente (z. B. Bescheinigungen) selbst hinzufügen, inklusive Fotos.
- Neue Seite „Freigaben“ für Administratoren und Manager: offene Einreichungen einzeln oder gesammelt freigeben.
- Einreichungen mit optionalem Grund ablehnen. Der Mitarbeiter sieht den Grund und kann neu einreichen.
- Neuer Reiter „Sonstige Dokumente“ im Mitarbeiterprofil.
- Ergebnisseite mit allen Treffern je Bereich; auf dem Smartphone über das Lupen-Symbol.
- Treffer in Qualifikationen und Vorlagen springen direkt zur passenden Zeile der Liste.
- Die Suche findet Namen auch mit unterschiedlicher Schreibweise von Umlauten (z. B. „Müller“ und „Mueller“).

### Verbesserungen
- Noch nicht freigegebene oder abgelehnte Nachweise zählen nie als gültig.
- Alle bereits vorhandenen Führerscheine und Klassen gelten als freigegeben; für Mitarbeiter ändert sich daran nichts.

## v1.1.1 – 2026-10-10

### Highlights
- **Mitarbeiter**: Benutzer und Mitarbeiter werden jetzt auf einer gemeinsamen Seite „Mitarbeiter“ verwaltet – inklusive Login, Rollen und Adresse. Auf dem Handy öffnet ein Tipp auf den Namen direkt die Bearbeitung.
- **Abwesenheiten**: Urlaub, Krankheit und sonstige Abwesenheiten lassen sich jetzt erfassen und werden bei der Planung berücksichtigt.

### Neue Funktionen
- Eine Liste für alle Konten, mit Filter „mit/ohne Mitarbeiterprofil“ und nach Beschäftigungsstatus.
- Neuer Bereich „Anmeldung & Zugang“ auf der Detailseite: Rollen, Sperren und Entsperren, Aktivieren und Deaktivieren, Passwort zurücksetzen und „Login anlegen“.
- Fehlendes Mitarbeiterprofil direkt auf der Detailseite anlegen.
- Stammdaten und Adresse in einem gemeinsamen Dialog bearbeiten.
- Alte Links auf die Benutzerseite führen automatisch zur neuen Seite.
- Mitarbeiter tragen Urlaub, Krankheit oder sonstige Abwesenheiten selbst unter „Meine Daten“ ein.
- Administratoren und Manager sehen und pflegen alle Abwesenheiten auf der neuen Seite „Abwesenheiten“ und im Mitarbeiterprofil.
- Bei der Planung von Schichten, Schulungen und Veranstaltungen weist die Anwendung auf abwesende Mitarbeiter hin, ohne etwas zu blockieren.

### Sicherheit
- Abwesenheiten sind nur für die betroffene Person und die Verwaltung sichtbar. Art und Notiz einer Abwesenheit werden weder per E-Mail verschickt noch protokolliert.

## v1.1.0 – 2026-10-10

### Highlights
- Neu: Veranstaltungen – einmalige Termine wie Saisonauftakt, Einweisung oder Sommerfest, zu denen sich Mitarbeiter anmelden können.
- Ein gemeinsamer Kalender zeigt Schulungen und Veranstaltungen zusammen.

### Neue Funktionen
- Veranstaltungen anlegen, bearbeiten, veröffentlichen und löschen: Name, Beschreibung, Datum mit Start- und Endzeit, Ort, optionale Teilnehmerbegrenzung und optional eine verantwortliche Person.
- Veranstaltungen absagen: optional mit Begründung. Abgesagte Veranstaltungen bleiben mit dem Hinweis „Abgesagt“ sichtbar.
- Anmelden und Abmelden: Mitarbeiter melden sich im Kalender oder auf der Veranstaltungsseite an. Bis zum Beginn können sie sich wieder abmelden und später erneut anmelden. Anmeldungen werden wie bei Schulungen bestätigt oder abgelehnt.
- Gemeinsamer Kalender unter „Kalender“ mit Filter Alle / Schulungen / Veranstaltungen. Die Auswahl wird gemerkt.
- Neue Seite „Veranstaltungen“ für Administratoren, Manager und Trainer mit Liste, Teilnehmern und Anmeldelinks.
- Öffentliche Anmeldelinks auch für Veranstaltungen, z. B. für Gäste ohne Konto.
- Neue E-Mails: Anmeldebestätigung, Erinnerung einen Tag vorher und Absage einer Veranstaltung. Alle drei lassen sich wie die übrigen Benachrichtigungen ein- und ausschalten.

### Verbesserungen
- Startseite: „Meine Termine“ und „Offene Termine“ zeigen Schulungen und Veranstaltungen gemeinsam, jeweils gekennzeichnet.
- Sammel- und manuelle Benachrichtigungen enthalten auch Veranstaltungen; diese sind in der Liste als „(Veranstaltung)“ markiert.
- Alte Links auf den Schulungskalender führen automatisch zum neuen Kalender.
- Neue Hilfeseite zu Veranstaltungen; die Hilfe zum Kalender ist aktualisiert.

## v1.0.3 – 2026-10-10

### Highlights
- Passwort vergessen? Anmeldedaten können jetzt selbst per E-Mail zurückgesetzt werden.
- Veröffentlichte Schulungen lassen sich weiter bearbeiten.
- Neuer Name: Schulungs- und Mitarbeiterverwaltung.

### Neue Funktionen
- „Passwort vergessen?“ auf der Anmeldeseite: Ein Link zum Zurücksetzen des Passworts wird per E-Mail verschickt. Ist der E-Mail-Versand nicht eingerichtet, erscheint ein Hinweis, sich an den Administrator zu wenden.
- Schulungsvorlagen: frei wählbares Wiederholungsintervall in Monaten oder Jahren („Benutzerdefiniert“).
- Mitarbeiterdaten: Anrede, Telefon privat, Telefon dienstlich und Geburtsdatum – auch in „Meine Daten“ und im Mitarbeiterimport.

### Verbesserungen
- Veröffentlichte Schulungen können bearbeitet werden (z. B. Inhalte, Trainer, Ort, Teilnehmerzahl). Datum und Uhrzeit bleiben nach der Veröffentlichung fest.
- Die Anwendung heißt in der Oberfläche jetzt „Schulungs- und Mitarbeiterverwaltung“.
- Lange Dialoge scrollen innerhalb des Fensters; Kopf- und Fußbereich bleiben sichtbar.
- Führerscheine: Die Kartengültigkeit ist jetzt ein Pflichtfeld. Bestehende Karten ohne Gültigkeitsdatum werden markiert.
- Berichte: Wiederholungsintervalle werden in Übersicht und PDF auf Deutsch angezeigt.

### Sicherheit
- Links zum Zurücksetzen des Passworts sind nur einmal und nur eine Stunde gültig; nach dem Zurücksetzen werden alle Sitzungen abgemeldet und eine Bestätigung verschickt.
- Anfragen zum Zurücksetzen sind begrenzt, und die Antwort verrät nicht, ob ein Konto existiert.

### Fehlerbehebungen
- Die Auswahl „Einträge pro Seite“ in Listen funktioniert wieder.

## v1.0.2 — Konto-Hinweis Benachrichtigungen – 2026-10-05

### Verbesserungen
- Klarere Hinweise zu E-Mail-Benachrichtigungen im Konto.

## v1.0.1 — Review-Nacharbeiten – 2026-10-05

### Verbesserungen
- Benachrichtigungs-Mails gehen nur noch an aktive Mitarbeitende.
- Beim manuellen Versand von Benachrichtigungen werden nicht zustellbare Mails jetzt angezeigt.
- Kleinere Verbesserungen am Vorlagen-Editor und an der Logo-Darstellung.

### Fehlerbehebungen
- Mehrere kleine Fehler beim E-Mail-Versand behoben.

## v1.0.0 — Winterdienst 1.0 – 2026-10-05

### Highlights
- Winterdienst 1.0 – die erste stabile Version.
- Die aktuelle Version wird jetzt unten in der Navigation angezeigt; ein Klick öffnet diese Versionshinweise.

## v0.2.16 — Benachrichtigungs-Mails – 2026-10-05

### Highlights
- Benachrichtigungs-Mails: Bestätigung von Schulungsanmeldungen, Erinnerung 24 Stunden vor einer Schulung und eine gebündelte Mail zu neu veröffentlichten Schulungen.
- Administratoren und Manager können Mitarbeitende gezielt über Schulungen informieren.
- Jede Person kann Benachrichtigungen in ihrem Konto oder direkt über den Link in der E-Mail abbestellen.

### Verbesserungen
- Benachrichtigungen lassen sich zentral und je Organisation ein- und ausschalten.

### Fehlerbehebungen
- Ein technischer Fehler bei bestimmten Formularanfragen wurde behoben.

## v0.2.15 — E-Mail-Vorlagen und Sicherheits-Mails – 2026-10-04

### Highlights
- Neue Einstellungsseite **E-Mail**: Vorlagen für automatische E-Mails lassen sich bequem im Editor gestalten, mit Vorschau und Testversand an die eigene Adresse.
- Eigenes Erscheinungsbild je Organisation: Akzentfarbe, Logo, Fußzeile und Antwortadresse.
- Sicherheits-Benachrichtigungen: Nutzer werden informiert, wenn ihr Passwort oder ihre E-Mail-Adresse geändert bzw. ihr Passwort von einem Administrator zurückgesetzt wurde.

### Verbesserungen
- Zuverlässiger E-Mail-Versand mit automatischen Wiederholungen und Statusübersicht für Administratoren.

### Sicherheit
- Strenge Prüfung aller E-Mail-Vorlagen und Uploads; E-Mails enthalten niemals Passwörter.

## v0.2.14 — Nachfrage vor dem Verwerfen von Eingaben – 2026-10-04

### Highlights
- Schutz vor versehentlich verlorenen Eingaben: Wer einen Dialog mit ungespeicherten Änderungen schließt, wird gefragt, ob die Eingaben wirklich verworfen werden sollen.
- Beim Anlegen und Bearbeiten von Schulungen gilt das auch beim Verlassen der Seite.

## v0.2.13 – 2026-10-04

### Highlights
- Anmeldungen sind besser gegen das Erraten von Passwörtern geschützt: Nach mehreren Fehlversuchen wird ein Konto vorübergehend gesperrt; Administratoren können die Sperre jederzeit aufheben.
- Zusätzlicher Schutz vor automatisierten Angriffen auf die Anmeldung.

### Verbesserungen
- Die Benutzerverwaltung zeigt vorübergehend gesperrte Konten an („Vorübergehend gesperrt").
- Verständliche Meldung auf der Anmeldeseite, wenn zu viele Fehlversuche erfolgt sind.

### Sicherheit
- Datensparsamere Protokollierung: E-Mail-Adressen erscheinen nicht mehr in technischen Protokollen.

## v0.2.12 – 2026-10-04

### Sicherheit
- Anmeldung gegen Missbrauch weiter abgesichert: Es sind nur noch die tatsächlich benötigten Anmeldefunktionen erreichbar.
- Zusätzliche Schutzmaßnahmen im Browser, unter anderem gegen das Einbetten der Anwendung in fremde Seiten; Links zu Schulungen werden nicht an andere Webseiten weitergegeben.
- Begrenzungen gegen zu viele Anfragen greifen zuverlässiger.

### Verbesserungen
- Technische Wartung und Härtung des Betriebs, keine sichtbaren Änderungen.

## v0.2.11 – 2026-10-04

### Highlights
- Stammdaten nachträglich ändern: Administratoren und Manager korrigieren Name, E-Mail, Mobiltelefon, Personalnummer und Eintrittsdatum über „Stammdaten bearbeiten"; in der Benutzerverwaltung gibt es dafür die Aktion „Bearbeiten".
- Self-Service „Meine Daten": Mitarbeitende korrigieren ihren Namen, ihr Mobiltelefon und ihre E-Mail-Adresse selbst.
- Letzte Anmeldung: sichtbar in der Benutzerliste und auf der Mitarbeiterseite („noch nie", falls bisher keine Anmeldung erfolgte).

### Neue Funktionen
- Eine geänderte E-Mail-Adresse gilt ab der nächsten Anmeldung als Login; laufende Sitzungen bleiben bestehen.
- Der Name im Benutzermenü aktualisiert sich sofort nach dem Speichern.
- Hilfe zu Mitarbeitern, Benutzern und „Meine Daten" erweitert, neue Einträge in „Fehlermeldungen A–Z".

### Sicherheit
- Zugriffsrechte für Manager präzisiert: Auch beim Bearbeiten von Mitarbeiter-Stammdaten bleiben Administratoren, andere Manager und das eigene Konto für Manager unveränderbar.
- Die Änderung der eigenen E-Mail-Adresse erfordert das aktuelle Passwort; wiederholte Fehleingaben werden vorübergehend begrenzt.
- E-Mail-Adressen bleiben eindeutig.
- „Letzte Anmeldung" berücksichtigt nur erfolgreiche Anmeldungen und ist nur für Administratoren und Manager sichtbar.

### Fehlerbehebungen
- Eine bereits vergebene Personalnummer führt zur Meldung „Personalnummer bereits vergeben".
- Namensänderungen werden durchgängig übernommen.

## v0.2.10 – 2026-10-03

### Highlights
- Schulungen bearbeiten, solange sie nicht veröffentlicht sind: Titel, Beschreibung, Datum und Uhrzeit, Ort, Kapazität, Trainer und Themenpunkte.
- Optionale Adresse für Mitarbeitende – pflegbar durch Administratoren und Manager, über den Import und selbst über die neue Seite „Meine Daten".
- Ein Führerschein mit mehreren Klassen: eine Führerscheinkarte pro Person mit beliebig vielen Klassen, jeweils mit eigenem Erteilungs- und optionalem Ablaufdatum.

### Neue Funktionen
- Gemeinsames Formular für Anlegen und Bearbeiten von Schulungen; Datum und Uhrzeit sind im Entwurf optional und erst beim Veröffentlichen Pflicht. Die Detailseite zeigt die Beschreibung.
- Führerschein-Reiter: Klassen hinzufügen (mehrere auf einmal), bearbeiten und entfernen, Karte bearbeiten, Führerschein löschen. „Meine Nachweise" zeigt die Karte mit allen Klassen.
- Adresse nach dem Prinzip „alles oder nichts" (Straße, Hausnummer, PLZ, Ort); „Adresse entfernen" löscht sie. Import-Vorlagen enthalten die Adressspalten; vierstellige Postleitzahlen aus Excel werden automatisch ergänzt (z. B. 4435 → 04435).
- „Meine Daten" im Benutzermenü: eigene Stammdaten einsehen und eigene Adresse pflegen.
- Hilfe erweitert: neuer Abschnitt „Meine Daten", aktualisierte Abschnitte zu Mitarbeitern, Benutzern, Schulungen und Fehlermeldungen.

### Sicherheit
- Bearbeiten und Veröffentlichen von Schulungen ist gegen gleichzeitige Änderungen abgesichert.
- Zugriffsrechte für Manager präzisiert: Adressen von Administratoren, anderen Managern und die eigene sind für Manager nicht über die Verwaltung änderbar (dafür gibt es „Meine Daten").
- „Meine Daten" wirkt ausschließlich auf das eigene Konto.

### Fehlerbehebungen
- Veröffentlichte Schulungen sind gesperrt und melden dies verständlich auf Deutsch.
- Ein Ablaufdatum vor dem Erteilungsdatum wird mit einer klaren Meldung abgelehnt.
- Verständliche Meldungen bei ungültigen Aufrufen.

## v0.2.9 – 2026-10-03

### Highlights
- Schulungsteilnehmer für alle sichtbar: Kalender und Schulungsdetails zeigen, wer angemeldet ist – mit Status Angefragt, Bestätigt oder Teilgenommen. Externe Teilnehmer erscheinen anonym als „Externer Teilnehmer".
- Nachweis-Fotos: Neue Seite „Meine Nachweise" für Fotos von Führerschein (Vorder- und Rückseite) und Qualifikationen – direkt mit der Kamera oder aus Galerie bzw. Datei.

### Neue Funktionen
- Teilnehmerliste im Kalender (auf dem Smartphone die ersten zehn plus „+N weitere") und auf der Schulungsseite; Direktlinks aus „Meine Schulungen" auf dem Dashboard.
- „Anmelden" wird ausgeblendet, wenn die eigene Anmeldung abgelehnt oder zurückgezogen wurde.
- Bis zu vier Fotos pro Qualifikation. Administratoren und Manager sehen und pflegen die Nachweise im Mitarbeiterprofil (Spalte „Nachweise").
- Fotos werden automatisch verkleinert und ausgerichtet; Metadaten wie Standortangaben werden vor dem Speichern entfernt.
- Neuer Hilfe-Abschnitt „Meine Nachweise".

### Sicherheit
- Mitarbeitende sehen bei Schulungen nur noch die für sie nötigen Angaben zu anderen Teilnehmenden.
- Schulungen im Entwurf bleiben für Mitarbeitende vollständig unsichtbar.
- Nachweis-Fotos sind nur für die eigene Person sowie Administratoren und Manager des Unternehmens sichtbar.
- Uploads werden auf Dateityp und Größe geprüft und gegen Missbrauch begrenzt.

### Fehlerbehebungen
- Teilnehmerzahl und Kapazität zählen nur noch aktive Anmeldungen.
- Verständliche Meldungen bei ungültigen Aufrufen und zu großen Import-Dateien.
- Sprünge zu einem Abschnitt der Hilfe funktionieren zuverlässig.

## v0.2.8 – 2026-10-03

### Highlights
- Passwort selbst ändern – und Pflicht zur Änderung des Startpassworts bei der ersten Anmeldung.
- Import von Mitarbeitenden aus Excel (XLSX/XLS) und CSV, inklusive Zugangsdaten und Vorschau.
- Schichtplanung als optionales Modul je Unternehmen.
- Schulungen können gelöscht werden.

### Neue Funktionen
- „Passwort ändern" im Benutzermenü. Neue Benutzer werden bei der ersten Anmeldung aufgefordert, ihr Startpasswort zu ändern; beim Zurücksetzen eines Passworts lässt sich diese Pflicht wählen.
- Mitarbeitende sind fest mit einem Benutzerkonto verknüpft; Personen ohne Zugang werden mit „Kein Login" gekennzeichnet.
- Mitarbeiter-Import mit Vorschau vor dem Übernehmen, Passwortspalte und Vorlagen zum Herunterladen (bis zu 500 Zeilen).
- Schichtplanung kann pro Unternehmen ein- oder ausgeschaltet werden; ist sie aus, entfallen Menüpunkte, Dashboard-Bereiche und Hilfe-Abschnitte zu Schichten.
- Administratoren und Manager können Schulungen löschen; vorher wird angezeigt, welche Anmeldungen betroffen sind und wie sich das auf die Compliance auswirkt.
- Hilfe zu Import und Passwortänderung ergänzt.

### Sicherheit
- Zugangsdaten für den E-Mail-Versand werden verschlüsselt gespeichert; Versandziele werden streng geprüft.
- Weitere Absicherung der Kontoverwaltung.

### Fehlerbehebungen
- Anmeldung direkt nach einer Passwortänderung funktioniert zuverlässig.
- Zu große Import-Dateien führen zu einer verständlichen deutschen Meldung.

## v0.2.7 – 2026-10-03

### Highlights
- Deutlich besser auf dem Smartphone nutzbar.

### Neue Funktionen
- Mobiles Layout: aufklappbares Menü statt fester Seitenleiste, umbrechende Kopfzeilen, seitlich scrollbare Tabellen und ein Kalender mit Tagesliste für kleine Bildschirme.
- Neue Schulung: Das Ende wird aus Startzeit und Standarddauer der Schulungsvorlage vorbelegt.

### Fehlerbehebungen
- Dashboard „Meine Schulungen" zeigt nur noch kommende, aktive Anmeldungen (bis zu fünf, mit „Alle anzeigen").
- Die Standarddauer von Schulungsvorlagen wird jetzt zuverlässig gespeichert.

## v0.2.6 – 2026-10-03

### Highlights
- Manager können genehmigte Schichtzuweisungen zurücknehmen.

### Neue Funktionen
- Aktion „Zurücknehmen" für genehmigte Zuweisungen; die Zuweisung erscheint danach als „Zurückgezogen", und die betroffene Person kann die Schicht erneut anfragen.
- Hilfe und Fehlermeldungs-Verzeichnis ergänzt.

### Verbesserungen
- Zuweisungsstatus werden einheitlich geführt und angezeigt.

### Fehlerbehebungen
- Korrekte Beschriftung zurückgezogener Zuweisungen.

## v0.2.5 – 2026-10-03

### Highlights
- Mitarbeitende können Schichten selbst anfragen und Anfragen wieder zurückziehen.

### Neue Funktionen
- Buttons „Schicht anfragen" und „Anfrage zurückziehen" in der Schichtansicht; angefragt werden können nur veröffentlichte Schichten, zeitliche Überschneidungen werden abgelehnt.
- Eigener Anfragestatus im Schichtkalender und auf dem Dashboard unter „Meine Anfragen".
- Für Manager: Filter „Offene Anfragen" und Spalte „Anfragen" in der Schichtliste.
- Neuer Hilfe-Abschnitt „Schichten anfragen".

### Fehlerbehebungen
- Einheitliche Meldung bei fehlender Qualifikation – bei Anfrage, Selbstanfrage und Genehmigung.

## v0.2.4 – 2026-10-03

### Highlights
- Qualifikationsanforderungen für Schichten: Für jede Schicht lässt sich festlegen, welche Qualifikationen in welcher Anzahl benötigt werden.

### Neue Funktionen
- Benötigte Qualifikationen können auf Schichtvorlagen, neuen Schichten und Entwürfen gepflegt werden.
- Die Schichtdetails zeigen die Abdeckung je Qualifikation (Benötigt, Abgedeckt, Überschrieben) und weisen darauf hin, wenn der Bedarf bereits gedeckt ist.
- Bei der Zuweisung von Mitarbeitenden ohne passende Qualifikation erscheint der Hinweis „Qualifikation fehlt". Administratoren und Manager können die Zuweisung bewusst trotzdem vornehmen; dies wird vermerkt.
- Hilfe zu Qualifikationsanforderungen, Abdeckung und Überschreiben.

### Verbesserungen
- Gleichzeitige Zuweisungen zur selben Schicht oder zur selben Person werden zuverlässig nacheinander verarbeitet.

### Fehlerbehebungen
- Beschreibung einer Schicht wird überall korrekt angezeigt.
- Doppelte Anfragen führen zur verständlichen Meldung „Bereits angefragt".
- Qualifikationsprüfung vergleicht Kalendertage zuverlässig, unabhängig von der Zeitzone.

## v0.2.3 – 2026-10-03

### Neue Funktionen
- Manager verwalten Schulungen jetzt im selben Umfang wie Trainer: Schulungen, Schulungsvorlagen und Anmelde-Links anlegen und pflegen.
- Hilfe entsprechend ergänzt.

## v0.2.2 – 2026-10-03

### Highlights
- Kontaktdaten auf der öffentlichen Anmeldeseite werden nur noch angezeigt, wenn das Unternehmen dies ausdrücklich einschaltet.

### Neue Funktionen
- Neue Einstellung „Kontaktdaten auf der öffentlichen Anmeldeseite anzeigen" (standardmäßig aus). Wer die Kontaktdaten wie bisher zeigen möchte, aktiviert den Schalter unter „Einstellungen".
- Hilfe zur neuen Einstellung ergänzt.

## v0.2.1 – 2026-10-03

### Highlights
- Neue Hilfe-Seite direkt in der Anwendung.
- Verständlichere öffentliche Anmeldeseite für Schulungen per Link.

### Neue Funktionen
- Menüpunkt „Hilfe" für alle Rollen: Erklärungen zu allen Bereichen, passend zur eigenen Rolle, mit Direktlinks und einem Verzeichnis „Fehlermeldungen A–Z".
- Anmelde-Links für Schulungen können gelöscht werden; die Übersicht zeigt nur noch aktive Links.
- Öffentliche Anmeldeseite: abgelaufene, ausgeschöpfte oder zurückgezogene Links erklären klar, warum keine Anmeldung mehr möglich ist. Bei veröffentlichten Schulungen werden Trainer und Ansprechpartner angezeigt.
- Telefonnummern werden bei der Anmeldung geprüft; das Formular bleibt bei Fehlern ausgefüllt, ein „Zurück"-Button erleichtert die Korrektur.
- Die Schulungsliste zeigt standardmäßig veröffentlichte Schulungen (Option „Alle"); neuer Button „Kalender".

### Fehlerbehebungen
- Schaltflächen zum Anlegen, Archivieren und Wiederherstellen erscheinen nur noch für Rollen, die die Aktion auch ausführen dürfen.
- „Neue Schicht" im Schichtkalender nur noch für Administratoren und Manager.
- Verständliche deutsche Meldungen bei fehlender Berechtigung, Ladefehlern und zu vielen Anmeldeversuchen auf der öffentlichen Seite.

## v0.2.0 – 2026-10-03

### Highlights
- Mandantenfähigkeit: Jedes Unternehmen arbeitet in einem eigenen, klar getrennten Bereich mit eigenen Mitarbeitenden, Schulungen und Einstellungen.
- Neue Seite „Einstellungen" für unternehmensweite Standardwerte.
- Erweiterte Rechte für Manager in der Personalverwaltung.

### Neue Funktionen
- Einstellungen pro Unternehmen: Anzeigename, Adresse, Kontaktdaten, Standard-Schichtzeiten und Vorlaufzeit für Schulungserinnerungen. Die Werte fließen in Dashboard, Compliance-Übersicht und den Kopf des PDF-Berichts ein.
- Manager können Mitarbeitende anlegen und dabei die Rollen Mitarbeiter, Trainer oder Betrachter vergeben; der Import von Mitarbeitenden steht ihnen ebenfalls zur Verfügung.
- Die Plattformverwaltung kann für ein neues Unternehmen den ersten Administrator anlegen und Passwörter zurücksetzen.
- Einheitliches Formular zum Anlegen und Bearbeiten von Benutzern.

### Sicherheit
- Zugriffsrechte für Manager präzisiert: Administratoren und andere Manager sowie das eigene Konto bleiben für Manager unveränderbar.
- Interne Verwaltungskonten sind in Benutzerlisten nicht sichtbar; Aktionen der Plattformverwaltung erscheinen neutral als „Systemverwaltung".
- Zusätzlicher Schutz gegen Anfragen, die von fremden Webseiten aus ausgelöst werden.

### Fehlerbehebungen
- Benutzerliste aktualisiert sich nach dem Zurücksetzen eines Passworts sofort.
- Die Vorlaufzeit für Schulungserinnerungen akzeptiert nur ganze Tage.
