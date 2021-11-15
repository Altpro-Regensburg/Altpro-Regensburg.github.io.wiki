# Schritt 1: Bei Github anmelden
Mit dem altpro-regensburg account bei Github anmelden

# Schritt 2: 
[Die Index Seite öffnen](https://github.com/Altpro-Regensburg/Altpro-Regensburg.github.io/blob/main/index.html) und oben rechts auf Bearbeiten (Stift) klicken.

Dann zur "Events Section" scrollen (oder im Browser suchen --> Strg + F)

# Schritt 3:
Jeder Codeblock unter `<div class="row gy-4">` steht für ein Event

## Event hinzufügen
Diesen Codeblock über einem der bestehenden oder unter einen der bestehenden Blöcke einfügen. Die Events werden in dieser Reihenfolge auf der Website erscheinen.
Dann verändert ihr den Text in diesem Block nach euren Wünschen.

```html
<div class="col-lg col-md-12 d-flex align-items-center">
     <div class="pt-3 pb-3 icon-box">
          <img class="img-fluid pb-2" src="assets/img/events/Journal Club.png" alt="The Alt.Pro Journal Club Banner">
          <h4><a European Alt. Pro Journal Club</a></h4>
          <h5>What and Who?</h5>
          <p>Jack Yang on protein sources and extraction methods with respect to interfacial properties.</p>
          <h5>When and Where?</h5>
          <p>Wednesday, November 24, 19:30 CEST, online</p>
          <h5>Who for?</h5>
          <p>Engaged academics (MS and beyond)</p>
          <h5>Requirements:</h5>
          <p>Free admission; Interaction & preparation required! </br> As a guideline: Please prepare aprox. 3 questions.</p>
          <div><a href="https://www.eventbrite.be/e/the-european-alternative-protein-journal-club-24-nov-2021-tickets-207546927447" target="_blank" class="btn-main-link align-self-center">Sign up</a></div>
          <div><a href="media\Flyer-JC_24_11.pdf" target="_blank" class="btn-additional-link align-self-center">Flyer</a></div>
      </div>
</div>
```

Was bedeutet das:
```html
<div class="pt-3 pb-3 icon-box">
```
pt-3 verringert den Abstand des Inhalts zum oberen Rand der Event-Box

```html
<img class="img-fluid pb-2" src="assets/img/events/Journal Club.png" alt="The Alt.Pro Journal Club Banner">
```
* Dem Event wird ein Titelbild hinzugefügt.
* Falls der Artikel kein Bild braucht oder ihr keines habt, löscht diese Zeile einfach.
* `src="assets/img/events/Journal Club.png"` Beschreibt, wo das Bild gespeichert ist. Um ein neues Bild zu verwenden, müsst ihr dieses vorher [in diesem Ordner](https://github.com/Altpro-Regensburg/Altpro-Regensburg.github.io/tree/main/assets/img/events) hochladen (oben rechts unter "Add file"). Ändert dann "Journal Club.png zum Namen des gewünschten Bilds.
* `alt="The Alt.Pro Journal Club Banner"` Dieser Text wird angezeigt, falls das Bild aus irgendwelchen Gründen nicht angezeigt werden kann oder der Betrachter z.B. ein Hilfsmittel für Blinde Menschen verwendet. Ihr solltet hier beschreiben, was auf dem Bild zu sehen ist.
* `alt="The Alt.Pro Journal Club Banner"`

```html
<h4><a European Alt. Pro Journal Club</a></h4>
```
Hier könnt ihr den Titel des Events ändern

```html
<h5>What and Who?</h5>
<p>Jack Yang on protein sources and extraction methods with respect to interfacial properties.</p>
```
* `<h5>` Ist eine Unterüberschrift
* `<p>` Ist normaler Text (Paragraph)
* Ihr könnt diese Teile in beliebiger Reihenfolge und so viele ihr wollt setzen. Achtet nur darauf, dass es nicht all zu viel Text wird, weil sonst die Event-Box so lang wird.

```html
<div><a href="https://www.eventbrite.be/e/the-european-alternative-protein-journal-club-24-nov-2021-tickets-207546927447" target="_blank" class="btn-main-link align-self-center">Sign up</a></div>
          <div><a href="media\Flyer-JC_24_11.pdf" target="_blank" class="btn-additional-link align-self-center">Flyer</a></div>
```
Die obere Zeile ist ein Link:
* `href=""`gibt die Adresse an, zu der der Nutzer weitergeleitet wird. 
* `Sign up` ist der Text im Feld. Diesen könnt ihr nach Belieben ändern.

Die untere Zeile ist ein Download:
* Alles, was ihr zum Download anbieten möchtet, muss vorher [hier](https://github.com/Altpro-Regensburg/Altpro-Regensburg.github.io/tree/main/media) hochgeladen werden. Anschließend könnt ihr "Flyer-JC_24_11.pdf" durch den Dateinamen der neu hochgeladenen Datei ersetzen.
* `Flyer`ist der Text im Feld. Diesen könnt ihr nach Belieben ändern.

Für beide gilt:
* `btn-main-link` steht für den Haupt-"Call to Action". Ein etwas größerer rosa Button.
* `btn-additional-link` steht für weitere Call to actions. Ein etwas kleinerer weißer Button mit rosa Rand.
* Falls ihr nichts dafür für ein Event braucht, löscht die Zeilen einfach.
* Ihr könnt `btn-main-link` und `btn-additional-link` einfach untereinander austauschen, je nachdem wie der Button / Link aussehen soll.
* Verwendet ´btn-main-link` immer als erstes und für alles was noch dazu kommt `btn-additional-link`
* Ihr könnt theoretisch so viele Button und Links verwenden wie ihr möchtet. Achtet aber auf die Länge der Event-Box.

## Wichtig ist:
### Ihr könnt nicht viel falsch machen. Falls irgendwas kaputt ist, sagt mir(Joni) Bescheid und ich kann eure Änderungen rückgängig machen.
### Es kann eine Minute dauern, bis die Website nach einer Änderung tatsächlich aktualisiert wird.