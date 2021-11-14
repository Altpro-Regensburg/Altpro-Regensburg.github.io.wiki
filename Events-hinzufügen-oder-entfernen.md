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