---
title: Windows 95 op een oude PC & andere shenanigans
date: 2027-01-02T11:20:00
tags: ['devlog']
discussion: true
---

Dit jaar op de filmschool maken we samen met 2 groepen een kortfilm. Voor ons idee hadden we een oude pc nodig met een obscuur programma dat leden van een drugskartel op een vreemde, voodoo-achtige manier kan "besturen". Uiteraard stelde ik me kandidaat om deze taak op me te nemen.

## De pc
{{< img src="2027-01-02-1.jpeg" alt="De oude pc van mijn opa" width="200px" >}}

Ik wist dat mijn opa nog een oude pc had liggen zonder harde schijf. Dat was helemaal geen probleem, aangezien ik toch alle elektronica eruit zou slopen, en er gewoon een oud laptopmoederbord in zou tapen. Dat zou stiller, sneller, en betrouwbaarder zijn.

{{< img src="2027-01-02-2.jpeg" alt="Oude diskettestations van mijn opa" width="200px" >}}

Hij had ook nog wat diskettes liggen, wat goed van pas kwam voor ons verhaal (aangezien USB-sticks toen nog niet echt bestonden).

{{< img src="2027-01-02-5.jpeg" alt="Aangepaste voorkant voor het frontpaneel" width="200px" >}}

Met mijn 3D-printer printte ik een afdekplaat voor het grote gat. Ik voorzag ook 2 diskettesleuven, 2 statusleds en 2 knoppen.

## De Arduino
{{< img src="2027-01-02-6.jpeg" alt="Arduino UNO om de leds van het frontpaneel te bedienen" width="300px" >}}

De pc had leds in het frontpaneel, en ik had leds in mijn geprinte afdekplaat. Het zou nice zijn als ik die kon gebruiken, toch? Ik had nog een oude Arduino die ik als kind had gekregen, maar nooit echt had gebruikt. Dit was de perfecte kans om er eens mee te prutsen.

Ik zocht op hoe ik de leds moest aansluiten en vroeg Gemini om een script te maken dat ze laat flikkeren alsof er schijfactiviteit is. Daarna voegde ik een potentiometer toe om de helderheid te regelen en een knop om de led voor diskette-activiteit aan of uit te zetten.

## De Windows 95-installatie
{{< img src="2027-01-02-3.jpeg" alt="Windows 95 draaiend in DOSBox-X" width="400px" >}}

Het zou me waarschijnlijk nooit lukken om Windows 95 rechtstreeks op een laptopmoederbord uit 2015 te draaien. Ik besloot Ubuntu Server te installeren met een minimale XFCE4-desktopomgeving, en daarin Windows 95 te draaien. Ik stelde autologin in op Ubuntu Server en liet XFCE4 na het inloggen opstarten, zodat het nooit om inloggegevens vraagt.

Eerst probeerde ik de [v86-emulator](https://copy.sh/v86/?profile=windows95) in de browser. Die draaide vlot en de interface was gebruiksvriendelijk, maar ik had veel stabiliteitsproblemen. Uiteraard was dat een breekpunt, want op een filmset hebben we daar echt geen tijd voor.

Ik probeerde ook de [Electron-app van felixrieseberg](https://github.com/felixrieseberg/windows95), die op de achtergrond v86 gebruikt. Die was iets stabieler, maar aanpassen was lastig... Ik probeerde de toetsenbordindeling op AZERTY te zetten, maar hij bleef maar klagen over een ontbrekende installatieschijf.

Uiteindelijk kwam ik uit bij [DOSBox-X](https://github.com/joncampbell123/dosbox-x). Ik downloadde online een Windows 95 OSR 2 ISO en volgde de [wikigids](https://github.com/joncampbell123/dosbox-x/wiki/Guide:Installing-Windows-95) om alles op te zetten. Aanpassen ging een stuk makkelijker. Tijdens de pre-productie liet ik de installatieschijf gekoppeld, zodat ik alles kon aanpassen zonder dat Windows klaagde. Ik kon ook andere installatieschijven koppelen. Zo installeerde ik Visual Studio 6.0 Professional. Ik stelde een script in dat XFCE bij het opstarten uitvoert, waarmee DOSBox-X op volledig scherm opent met mijn configuratiebestand.

## Het programma
{{< img src="2027-01-02-4.jpeg" alt="Crew95 draaiend op Windows 95" width="300px" >}}

Dit is grotendeels gevibecode met Gemini in C. Voor de afbeeldingen gebruikte ik "This Person Does Not Exist". Ik testte het op mijn Windows 11 PC, en toen alles naar wens was, zette ik het over naar Windows 95. Toen begonnen de problemen...

Gemini bleek 64-bitfuncties te hebben gebruikt, ook al had ik aangegeven dat het op een Windows 95-machine (32-bit) zou draaien. Dat gaf uiteraard heel wat foutmeldingen.

Toen dat was opgelost, begon het te klagen dat de software een recentere Windowsversie verwachtte. Ik begon te sleutelen aan de compilerinstellingen op mijn Windows 11 PC, maar besloot uiteindelijk om Visual Studio 6.0 Professional op de Windows 95-machine te installeren en zo te compileren. Ik gaf elke foutmelding van de compiler aan Gemini, en die vertelde me waar ik iets in de code of VS-instellingen moest aanpassen. Uiteindelijk werkte het!

Versiebeheer was ook een gezeik, want Git is niet beschikbaar voor Windows 95 en ik had geen zin om zelf een executable te compileren of een andere versiebeheertool te leren. Zo heb ik het uiteindelijk gedaan:

- Ik schrijf, compileer, en bouw de software op Windows 95 in Visual Studio 6.0 Professional
- Ik sluit de Windows 95-machine af
- In Ubuntu Server koppel ik de schijf en gebruik ik git om mijn wijzigingen te committen

## Conclusie
Ik ben heel blij met het eindresultaat. Ik heb veel geleerd over elektronica en vintage computing, en ik kijk uit naar toekomstige projecten zoals dit. Zodra onze kortfilm uit is, post ik het resultaat op deze site!
