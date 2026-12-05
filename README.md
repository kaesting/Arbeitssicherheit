# Arbeitssicherheitskonzept

Web-App für Gefährdungsbeurteilung, Arbeitsanweisungen und Unterweisungen in einem landwirtschaftlichen Betrieb mit Ackerbau und Rinderhaltung. Berücksichtigt den Jugendarbeitsschutz für Auszubildende unter 18 Jahren. Zu jeder Unterweisung gibt es einen Verständnistest mit fünf Fragen (bestanden ab vier richtigen Antworten), dessen Ergebnis im Nachweis gespeichert wird.

## Veröffentlichen mit GitHub Pages

1. Neues Repository auf GitHub anlegen und `index.html` hochladen.
2. Im Repository: Settings, Pages, Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Nach ein bis zwei Minuten ist die App unter `https://<Benutzername>.github.io/<Repository>/` erreichbar.

Bei einem öffentlichen Repository ist die Seite für alle sichtbar. Sie enthält keine Betriebsdaten. Eigene Eintragungen bleiben im Browser des jeweiligen Geräts. Die Datei `index.html` läuft auch ohne Server, per Doppelklick im Browser.

## Inhalt

- 25 Arbeitsanweisungen, darunter Notfall, Traktor, Zapfwelle, Frontlader, Rinder, Gülle, Silage, Pflanzenschutz, Leitern, Hitze und Zecken, Ernte, Werkstatt, Elektrik und Brandschutz, Lärm und Heben, Hygiene und Zoonosen, Motorsäge, Quad, Besucher, Getreidelager, Melken und Stalltechnik, Futtermischwagen, Verladen von Rindern, Dünger und Kraftstoff, Schutzausrüstung, Unwetter und Gewässer
- 41 vorbewertete Gefährdungen mit Maßnahmen nach der Rangfolge technisch, organisatorisch, persönlich
- Verständnistests mit 8 bis 10 Fragen je Thema, 5 werden zufällig gezogen, Fragen vom letzten Test werden möglichst vermieden

## Funktionen

- Gefährdungsbeurteilung mit Bewertung, Verantwortlichen, Fristen, Umsetzung, Fotos und Änderungsverlauf
- Unterweisungen mit Fälligkeit, Verständnistest und Praktischer Einweisung
- Mitarbeiter im Verzeichnis (erster Unterreiter): Personen mit Funktion (Betriebsleitung, Auszubildende/r, Teilzeit, Vollzeit, Aushilfe, Familienangehörige/r) und Tätigkeiten je Person (alle Themen, Stall, Feld oder eigene Auswahl)
- Jugendschutz: Fristen aus Geburtsdatum und Beschäftigungsbeginn, Arbeitszeit-Kontrolle für Jugendliche
- Prüffristen für Geräte, Einrichtungen und arbeitsmedizinische Vorsorge, dazu alle Maschinen aus dem Verzeichnis (Prüfdatum und Intervall an beiden Stellen änderbar)
- Verzeichnisse: Gefahrstoffe, Maschinen, Besucher und Fremdfirmen
- Ersthelfer, Betreuungsmodell und Notfallaushang zum Ausdrucken
- Meldungen: Unfälle und Beinaheunfälle (Verbandbuch), vollständig bearbeitbar. Ein Thema in der Meldung macht die Unterweisung wieder fällig. Nach fünf Jahren schlägt die App das Löschen vor.
- Firmenlogo, erscheint in der App und auf den Ausdrucken
- Kalender-Links für Termine

## An- und abwählen

Im Reiter Export lassen sich Gefährdungen und Arbeitsanweisungen sowie die Bereiche Prüffristen, Verzeichnis, Arbeitszeit und Meldungen ein- und ausblenden. Ausgeblendetes verschwindet aus Beurteilung, Unterweisungen, Tests und Fälligkeiten, die Daten bleiben erhalten.

## Export und Sicherung

- Nachweis zum Ausdrucken (HTML, im Browser öffnen und drucken), CSV für Unterweisungen, Verbandbuch und Änderungsverlauf
- Sicherung und Wiederherstellung als JSON. Weil die Daten im Browser liegen, regelmäßig eine Sicherung speichern.
- Mein Test: In dieser Version liegen alle Daten nur im eigenen Browser, deshalb dient der Selbsttest hier nur zum Üben. In der Claude-Version mit Freigabe geht das Ergebnis an die Betriebsleitung.

## Speichern

Eingaben werden im `localStorage` des Browsers gespeichert. Jedes Gerät hat seine eigenen Daten, es gibt keine gemeinsame Datenbank. Für gemeinsame Nachweise die Claude-Version der App mit Freigabe nutzen. Die App sendet keine Erinnerungen, Fälligkeiten erscheinen beim Öffnen.

## Hinweis

Die Inhalte sind Vorschläge und ersetzen keine Rechtsberatung. Bewertungen, Fristen und Intervalle bitte an den Betrieb anpassen und mit der SVLFG oder der Gewerbeaufsicht abstimmen. Fragen zur arbeitsmedizinischen Vorsorge mit dem Betriebsarzt klären.
