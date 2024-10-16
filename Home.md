``![Schermafbeelding 2024-10-15 222918](https://github.com/user-attachments/assets/d1ac7819-03ee-4f26-8a13-41d34a877048)

# problemen 


# Aria
- aria attributen komen niet overeen met hun rollen
dit zijn mogelijkheden om het gebruik van Aria in je applicatie te verbeteren, wat de ervaring kan verbeteren voor gebruikers van assistieve technologie, zoals een schermlezer

Oplossing: je kunt de juiste ARIA-attributen toepassen op semantische HTML-elementen zoals <button> <section> <article> 

# Contrast
- achtergrond en voorgrondkleuren hebben geen voldoende contrastverhouding 
dit zijn mogelijkheden om de leesbaarheid van je content te verbeteren

# Namen en Labels 
- ``<frame> of <iframe>-elementen hebben geen titel
Oplossing: voeg een title toe aan je iframe, 

- Links hebben geen herkenbare naam
Dit zijn mogelijkheden om de semantiek van de controles in je applicatie te verbeteren. Dit kan de ervaring verbeteren voor gebruikers van assistieve technologie, zoals een schermlezer.

Oplossing: Zorg ervoor dat elke link tekst of een aria-label heeft om beschrijvend te zijn. Dit werkt in elk element dat een link bevat, zoals een <nav> of <section> 

# Best practices
- Touch targets hebben niet voldoende grootte of ruimte
Deze items benadrukken algemene toegankelijkheidsbest practices 

Oplossing: gebruik semantische knoppen zoals <button> of interactieve elementen zoals <a> met voldoende padding en marges

# Navigatie
- kopelelementen zijn niet in een sequentieel-dalende volgorde 
Dit zijn mogelijkheden om de toetsenbordnavigatie in je applicatie te verbeteren

Oplossing: Gebruik de juiste hierarchie van heading-elementen zoals <h1>, <h2>, en <h3> 

goede uitkomsten van de test: 

1. aria-hidden true is niet aanwezig op het document <body>
- Dit betekent dat het aria-hidden attribuut dat ervoor zorgt dat elementen verborgen worden voor schermlezers niet op het hele document de body tag is toegepast. dit is goed want je wilt niet dat de hele pagina onzichtbaar is voor assistieve technologie

2. role-elementen hebben alle vereisten aria attributen
- alle elementen met een specifieke ARIA-rol hebben de bijbehorende ARIA-attributen die nodig zijn om die rol correct uit te voeren voor gebruikers van assistieve technologie

3. aria attributen hebben geldige waarde
- De waarden die zijn toegekend aan ARIA-attributen zijn correct. Dit betekent dat ze voldoen aan de standaarden en werken zoals bedoeld in hulpmddelen zoals schermlezers

4. aria attributen zijn geldig en niet verkeerd gespeld
- alle ARIA-attributen zijn correct gespeld en juist gebruikt, waardoor ze functioneel zijn voor toegankelijkgeidstools

5. knoppen hebben een toegankelijke naam
- Elke knop op de pagina heeft een naam die duidelijk maakt waarvoor de knop dient, en die kan worden voorgelezen door schermlezers

6. afbeeldingselementen hebben alt attributen
- Alle afbeeldingen op de pagina hebben alternatieve tekst, wat betekent dat schermlezers een beschrijving van de afbeelding kunnen geven aan gebruikers die de afbeelding niet kunnen zien

7. user scalable="no" word niet gebruikt in het meta name="viewport element en het maximum-scale attribuur is niet minder dan 
- De pagina beperkt gebruikers niet om de pagina te schalen (in/uitzoomen) tot minder dan een bepaalde grootte, wat belangrijk is voor gebruikers die de inhoud willen vergroten voor leesbaarheid

8. ARIA-attributen worden gebruikt zoals gespecificeerd voor de rol van het element 
- De toegepaste ARIA-attributen passen correct bij de rollen van de elementen waaraan ze toegevoegd, wat helpt bij de juiste interpretatie door hulpmiddelen

9. aria-hidden="true" elementen bevatten geen focusbare afstammelingen
- Elementen die verborgen zijn voor de schermlezer bevatten geen interactieve of focusbare onderdelen zoals knoppen of velden wat anders verwarrend kan zijn voor gebruikers

10. elementen gebruiken alleen toegestane ARIA-attributen 
- De elementen op de pagina bevatten alleen ARIA-attributen die zijn toegestaan door de standaarden wat betekent dat er geen ongeldige of foutieve attributen zijn gebruikt 

11. role waarden zijn geldig
- De rollen die zijn toegewezen aan elementen zijn juist en worden ondersteund, waardoor schermlezers en andere hulpmiddelen correct weten hoe ze die elementen moeten interpreteren.

12. document heeft een title element
- De pagina heeft een titel die weergegeven wordt in de tab van de browser en wordt voorgelezen door schermlezers wat helpt om gebruikers te orienteren






Handmatig

Begin met het testen van de website met je keyboard, zoals beschreven in het artikel, “How To Do an Accessibility Review”.

- wanneer ik door de site tab word er overal goed op gereageerd alleen wanneer ik bijv. op shift tab druk dan word ik naar de footer van de site verwezen inplaats van terug verwezen 

Test de website met een screen reader, zoals beschreven in het artikel, “How To Do an Accessibility Review”.
- De screenreader op de website was best goed alleen ik hoorde bij de artikelen vaak de artikelen dubbel en soms werd er ook de link bij een artikel genoemd door de screenreader kwam ik ook tot het besef dat er best veel onnodige en nutteloze tekst op de website is vermeld waar de screenreader ook doorheen gaat 

Test de interactive elements en headings and landmarks van de website, zoals beschreven in het artikel “How To Do an Accessibility Review”.

- ik probeer de headings en land

