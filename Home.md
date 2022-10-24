## Welkom!

Ik heb besloten de website [historischekaart.nl](https://www.historischekaart.nl/) te controleren op accessibility.

<img width="1184" alt="Screenshot 2022-10-24 at 11 30 26" src="https://user-images.githubusercontent.com/60781257/197495403-b5d5b5f5-7b73-416f-92ab-0d5f1efce54e.png">

Er kwam een score met een uitslag van 84 van de 100 uit. Dit betekend dat het niet vreselijk is maar dat er nog een hoop is wat verbeterd kan worden. Een aantal opmerkingen die ik uit het rapport kreeg waren:

## Errors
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

`Links do not have a discernible name`