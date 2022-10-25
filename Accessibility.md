## Welkom!

Ik heb besloten de website [historischekaart.nl](https://www.historischekaart.nl/) te controleren op accessibility.

## Keyboard navigatie test
De website is best vriendelijk gemaakt voor mensen die alleen een keyboard willen gebruiken. Al bij de eerste keer dat je op tab drukt wordt er een verborgen veld naar voren gebracht met de tekst "ga direct naar de content". Hier kan kiezen om meteen naar de inhoud van de webshop te gaan.

Ik merk wel al gelijk dat er een hele hoop tekst en knoppen geen echte tekst en knoppen zijn maar een afbeelding met alles er in verwerkt. Je kan er met een toetsenbord naartoe navigeren maar je krijgt niet alle opties die dan in het "blok" zitten.

Dit is één afbeelding:
![image](https://user-images.githubusercontent.com/60781257/197712834-c4e13a76-4e4d-4d49-bebc-a5b20ef13e02.png)

Op de product pagina is het gelukkig niet allemaal in één afbeelding gezet. Het is wel een beetje veel werk om via het toetsenbord een bestelling te plaatsen. Je moet vijftien keer op tab klikken voordat je op de bestel knop kan klikken en dat is met de "ga direct naar de content" knop, anders is het 29 keer.

## Lighthouse test
<img width="1184" alt="Screenshot 2022-10-24 at 11 30 26" src="https://user-images.githubusercontent.com/60781257/197495403-b5d5b5f5-7b73-416f-92ab-0d5f1efce54e.png">

Er kwam een score met een uitslag van 84 van de 100 uit. Dit betekend dat het niet vreselijk is maar dat er nog een hoop is wat verbeterd kan worden. Een aantal opmerkingen die ik uit het rapport kreeg waren:

`[role]s do not have all required [aria-*] attributes`
> Aria elementen worden gebruikt om duidelijker aan te geven waarvoor bepaalde elementen gebruikt worden. Omdat dit slecht is aangegeven in de zoekbar van de website kunnen screen readers moeilijk achterhalen wat het verschil tussen een zoekbalk en een text veld is. 

> Als de vereiste status en eigenschapskenmerken voor specifieke rollen niet aanwezig zijn kunnen schermlezers mogelijk niet de definitie van de rol van het element aan de gebruikers overbrengen.

> Dit kan je oplossen door dit duidelijker in de html te schrijven.
> `role="textbox" contenteditable aria-labelledby="zoekbalk" aria-required="true"`
> Door zoekbalk aan te geven weet een reader precies wat wat hij tegen komt en dit maakt het voor de gebruiker veel makkelijker.

`[user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.`
> Dit betekend dat de website inzoomen uitschakelt voor de gebruikers. Dit is een probleem voor mensen die een niet alles goed kunnen zien op het scherm en die moeten inzoomen. 

> Om dit op te lossen haal je `user-scalable=no" weg uit de meta tag` . dan krijg je dit `<meta name="viewport" content="width=device-width, initial-scale=1">`

`Background and foreground colors do not have a sufficient contrast ratio.`
> Voor sommige mensen is het heel lastig om tekst te lezen die niet goed in contrast staat met de kleur van de achtergrond. Dit is heel vervelend want in dit gebal gaat het om de titels van producten die je kan kopen. De achtergrond is wit en de tekstkleur is #777. Dat is grijs. Je zou de tekst zwart kunnen maken (#000). Zo is het beter leesbaar.

`Links do not have a discernible name`
> Vertaald: De link heeft geen beschrijfbare naam. Er is een link gemaakt naar een andere pagina toe zonder een naam. Screen readers weten nu niet wat de link doet en als je zelf een screen reader gebruikt weet je dus ook niet wat de link doet. Je zou er op moeten klikken om er achter te komen wat de informatie van de pagina is waar de link naartoe linkt. 

> Je kan binnen de a tags tekst neerzetten. Als het niet mooi is kan je het voor desktop verbergen maar voor readers zichtbaar houden. 

## Screen reader test
Met een screen reader loop ik al meteen tegen het volgende aan. Ik had tijdens de keyboard test al snel opgemerkt dat er veel informatie in grote afbeeldingen staan. 
![image](https://user-images.githubusercontent.com/60781257/197717717-643bd713-51ca-4e19-beb1-9ece731b1db5.png)


## Interactive elements test

## Headings and landmarks test