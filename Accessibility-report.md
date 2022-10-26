## Welkom!

Ik heb besloten de website [historischekaart.nl](https://www.historischekaart.nl/) te controleren op accessibility.

## Keyboard navigatie test
De website is best vriendelijk gemaakt voor mensen die alleen een keyboard willen gebruiken. Al bij de eerste keer dat je op tab drukt wordt er een verborgen veld naar voren gebracht met de tekst "ga direct naar de content". Hier kan kiezen om meteen naar de inhoud van de webshop te gaan.

Alle gefocuste elementen komen goed overeen met de volgorde van de website en er zijn geen elementen waarvan ik vind dat ze niet nodig staan. Ik zie wel dat de winkelwagen twee keer wordt aangegeven, de tekst en het icoontje zijn twee losse elementen.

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
Met een screen reader loop ik al meteen tegen het volgende aan. Ik had tijdens de keyboard test al snel opgemerkt dat er veel informatie in grote afbeeldingen staan. Dit zijn dan ook weer drie afbeeldingen zonder echte tekst.

![image](https://user-images.githubusercontent.com/60781257/197717717-643bd713-51ca-4e19-beb1-9ece731b1db5.png)

De screen reader wist ook niet helemaal wat het precies was dus ik kreeg gewoon de link voorgelezen. Zoals je kan zien is dit wel een knop naar een andere pagina toe. Ook voor semantische html is dit natuurlijk niks.

Alle producten zitten ook in een `<ul>` en wanneer ik er met mijn muis over een afbeelding heen ga krijg ik "lijst item" en verder niks. Ik moet specifiek over de titel gaan met de muis als ik wil weten wat er op de afbeelding staat. Uit het lighthouse raport bleek ook dat het contrast niet optimaal is van de titels onder de afbeeldingen. 

In het bestel proces is heel veel wel goed. Alle velden waar je dingen kan invullen hebben een naam en de screen reader laat dan ook horen wat je er moet invullen en of het alleen nummers moeten zijn (bij het aantal bijvoorbeeld). Het enige veld waar het mis ging was het veld waar je je straatnaam en huisnummer in moest voeren. Mijn screen reader bleef maar "tekst bewerken vereist" roepen.

Wanneer je in de code kijkt zie je ook dat de alt tag in de afbeeldingen leeg zijn. Er staat gewoon `alt=""` zonder iets er in. Daar heb je helemaal niks aan. Helemaal niet als je een screen reader gebruikt om te horen welke afbeeldinge er wordt getoond.

## Interactive elements test

De website is best statisch, de enige elementen waar ik aan kan denken die interactief zijn is de menubalk, de winkelmand, en de knoppen die verspreid zijn over de website. 

## Headings and landmarks test

Zowel op de homepage als alle product pagina's staan `<h1>` tags. De website is semantisch ook goed in elkaar gezet. Er is duidelijk onderscheid tussen een header, main en een footer. Er is alleen weinig gebruik gemaakt van sections en articles.

## Conclusie 
Ook al komt er uit de test een score van 84, er kan nog een hoop gebeurd. De "hoge" score is het resultaat van een aantal objecten wegwerken. Veel informatie wordt meegegeven als een hele afbeelding. Dit is voor zoeknaarheid niet alleen slecht maar ook voor mensen die afhankelijk zijn van alleen het toetsenbord, een screenreader of niet niet alles goed kunnen zien. De alt tags in de afbeeldingen zijn daar bovenop ook nog leeg. Qua kleur is de website prima, niet perfect. Los van de afbeeldingen werkt de screen reader goed op de website, hier en daar kom je wat elementen tegen die hij opleest maar meer dan genoeg gaat het goed bij de onderdelen die het er echt toe doen.