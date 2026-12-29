<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/banner-dunkel.png">
  <img src="bilder/banner-hell.png" alt="Creator Lab: Scoping Review, Schritt für Schritt von der Forschungsfrage zum Flussdiagramm">
</picture>

# Scoping Review

Eine Webseite, die Schritt für Schritt durch ein Scoping Review führt. Sie sucht in OpenAlex und ERIC, liest Exporte aus FIS Bildung, Scopus und anderen Datenbanken ein und erstellt am Ende Flussdiagramm, Evidenzkarte und Berichtstext.

Alles steckt in einer einzigen Datei, `index.html`. Es gibt keine Installation, kein Konto und keinen eigenen Server. Welche Arbeiten ins Review kommen, entscheiden immer Menschen.

## Ausprobieren

Lade `index.html` herunter und öffne sie im Browser. „Beispiel ansehen“ zeigt alle Schritte mit erfundenen Daten.

## Die sieben Schritte

1. **Frage:** Forschungsfrage, Ein- und Ausschlusskriterien
2. **Suche:** Begriffe in Blöcken nach dem PCC-Schema, Treffer zählen und laden
3. **Dubletten:** doppelte Treffer über alle Datenbanken hinweg
4. **Screening:** Titel und Abstracts beurteilen
5. **Volltext:** endgültig entscheiden, Ausschlüsse begründen
6. **Extraktion:** Angaben in eigenen Feldern festhalten
7. **Auswertung:** Diagramme, Cohens Kappa, Berichtstext, Export als PDF, CSV, RIS und SVG

![Screening einer Arbeit mit Beispieldaten](bilder/screening.png)

![Flussdiagramm nach PRISMA mit Beispieldaten](bilder/flussdiagramm.png)

## Datenbanken

| Datenbank | Zugang |
|---|---|
| OpenAlex | direkt, für größere Suchen mit kostenlosem [API-Key](https://openalex.org/settings/api) |
| ERIC | direkt, ohne Key |
| FIS Bildung, Scopus, Web of Science und andere | über eine exportierte Datei: EndNote (`.enw`), RIS (`.ris`) oder BibTeX (`.bib`) |

## Zu zweit arbeiten

Zwei Personen können unabhängig voneinander screenen. Sie tauschen Projektdateien aus, die Seite führt die Urteile zusammen und zeigt Konflikte.

## Daten

- Projekte liegen nur im Browser. Sichere sie regelmäßig mit „Projekt sichern“ als Datei.
- Suchanfragen gehen direkt vom Browser an OpenAlex und ERIC.
- Lade keine Projektdateien und keinen API-Key in dieses Repository. Projektdateien enthalten Urteile, Notizen und fremde Abstracts.

## Grenzen

- Pro Datenbank lassen sich höchstens 10.000 Treffer direkt laden.
- Dubletten werden automatisch erkannt. Prüfe sie, bevor du screenst.
- Die Qualität der Studien wird nicht bewertet, Referenzlisten werden nicht durchsucht.
- Der Berichtstext ist eine Grundlage und ersetzt weder Synthese noch Diskussion.
- Getestet wurde in Chrome.

Der Ablauf orientiert sich an PRISMA-ScR (Tricco et al., 2018, [doi:10.7326/M18-0850](https://doi.org/10.7326/M18-0850)) und am PCC-Schema des JBI.

## Entstehung

Dieses Tool ist in einem **Prompt-Engineering-Prozess** mit [Claude](https://claude.ai) (Anthropic) entstanden. Idee, Anforderungen und Entscheidungen kamen vom Autor. Den Programmcode, die automatischen Tests und die Texte hat die KI in mehreren Runden erzeugt und überarbeitet.

Prüfe Ergebnisse deshalb kritisch, bevor du sie veröffentlichst. Fehler kannst du über „Issues“ melden.

## Lizenz

Für den eigenen Code ist noch keine Lizenz festgelegt, alle Rechte bleiben vorbehalten. Das Creator-Lab-Logo ist von jeder späteren Lizenz ausgenommen. Schrift und Symbole stehen unter eigenen Lizenzen, siehe [LIZENZEN-DRITTER.txt](LIZENZEN-DRITTER.txt).
