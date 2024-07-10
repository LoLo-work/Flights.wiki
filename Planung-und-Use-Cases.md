# Planung und Use Cases

## Idee und Ziel unseres Projekts
Als wir das Thema Business-Trips bekommen haben, war für uns schnell klar, dass wir uns mit Flügen beschäftigen möchten. Nach kurzer Zeit stand fest, dass wir eine Webseite erstellen wollen, auf der Benutzer Flüge anschauen und speichern können.

## Use Cases
* Der Benutzer soll alle Flüge anschauen können.
* Der Benutzer soll die angezeigten Flüge filtern können.
* Der Benutzer soll Flüge speichern können.
* Der Benutzer soll gespeicherte Flüge anschauen können. Dazu muss er den Flügen einen Titel geben.
* Der Benutzer soll gespeicherte Flüge verwalten können. Er soll den Titel bearbeiten und Flüge löschen können.

## Planung
Das Ziel ist es, die Webseite in zwei Teile aufzuteilen. Erstens eine Seite, wo der Benutzer die Flüge anschauen und speichern kann. Zweitens eine Seite, wo der Benutzer seine gespeicherten Flüge sieht und die er dort bearbeiten kann.

### Backend
Neben dem Frontend möchten wir auch ein Backend erstellen. Für unsere Zwecke verwenden wir einen einfachen JSON-Server. Der Server besteht aus zwei Endpunkten:
1. **Flights:** Hier speichern wir alle Flüge, die wir anbieten.
2. **Saved_Flights:** Hier speichern wir die Flüge, die der Benutzer gespeichert hat.

## Hilfsmittel
Wir möchten für unsere Webseite PrimeReact und PrimeFlex verwenden. PrimeReact ist eine Bibliothek mit vielen hochwertigen React-Komponenten, die man ganz einfach in sein Projekt einbauen kann. PrimeFlex andererseits ist eine CSS-Bibliothek, bei der man die PrimeFlex-Klassen nutzen kann, um sein Projekt zu gestalten. Zudem verwenden wir die Next.js-Architektur, die für unsere Ziele besser geeignet ist und die wir persönlich einfacher finden.

### Sketch der Webseite

<img src="https://github.com/LoLo-work/Flights/assets/144774617/6463a51d-887c-480c-81cd-e1f4b12bb0a5" width="auto" height="350" />

<img src="https://github.com/LoLo-work/Flights/assets/144774617/9235fc2c-d851-4c8d-a2ea-8d2084249ffd" width="500" height="auto" />
