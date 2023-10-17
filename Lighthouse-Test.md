<img src="https://github.com/RubenErhardt/all-human-wcag-audit/assets/144007147/92a6d0c3-841c-48d3-9012-43f79591c3eb" width=400px>

**[user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.** 
Oplossing: Disabling zooming is problematic for users with low vision who rely on screen magnification to properly see the contents of a web page.
Dit houdt in dat zooming uitstaat voor mensen, en dat dit problematisch is voor mensen met slecht zicht, dit zou je kunnen oplossen door de maximun-scale 5 of hoger te maken. Dit houdt in dat gebruikers dan 5 keer of meer kunnen inzoomen. 

**Background and foreground colors do not have a sufficient contrast ratio.**
Oplossing: Low-contrast text is difficult or impossible for many users to read.
Dit houdt in dat sommige tekst of afbeeldingen slecht te zien zijn ten opzichte van de achtergrond, dit zou je kunnen oplossen door het kleurencontrast/palet beter en duidellijker te maken. 

**<frame> or <iframe> elements do not have a title**
Oplossing: Screen reader users rely on frame titles to describe the contents of frames. Dit betekent dat er geen titels zijn om het frame te beschrijven, Een titel is een belangrijk hulpmiddel voor schermlezergebruikers omdat het hen helpt de functie of het doel van het frame te begrijpen. dit zou je dus kunnen oplossen door het frame een titel te geven. _**title="example"**_

**Form elements do not have associated labels**
Oplossing: Labels ensure that form controls are announced properly by assistive technologies, like screen readers. Dit betekend dat labels ervoor zorgen dat screenreaders dingen als zoekbalk of quantity kan lezen. 

<label for="zoekbalk">Zoekbalk:</label>
<input type="text" id="zoekbalk" name="zoekbalk">

<label for="quantity">Aantal:</label>
<input type="number" id="quantity" name="quantity">


**Links do not have a discernible name**
Oplossing: Link text (and alternate text for images, when used as links) that is discernible, unique, and focusable improves the navigation experience for screen reader users. Dit betekent dat je unique duidelijke namen moet geven. 

<!-- Duidelijk leesbare koppeling met unieke tekst -->
<a href="https://www.voorbeeldwebsite.com" aria-label="Ga naar de voorbeeldwebsite">Voorbeeldwebsite</a>

<!-- Duidelijk leesbare afbeelding met unieke alternatieve tekst -->
<a href="https://www.voorbeeldwebsite.com">
    <img src="voorbeeldafbeelding.jpg" alt="Logo van de voorbeeldwebsite">
</a>





