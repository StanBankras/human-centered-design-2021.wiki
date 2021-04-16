# Test verslag 1

De eerste test met Darice was tevens de kennismaking. Eerst stelde de groep van 10 personen zich voor, vervolgens stelde Darice zich voor.

## Kennismaking
Darice is 39 jaar oud. Ze is geboren op Aruba, maar is op haar 19e naar Nederland gekomen. Ze was altijd slecht horend, maar kon toch de lessen volgen als ze voorin de klas zat met een gehoorapparaat. Toen zij daarnaast ziek werd, kreeg ze medicijnen die als bijwerking hadden dat het gehoor verder werd beschadigd: hierdoor is ze volledig doof geworden. 

Ik vond het erg knap hoe ze nog steeds goed verstaanbaar kan praten. De schrijftolk typt naar haar wat wij zeggen, en Darice kan daar nog altijd verbaal op reageren.

Darice is een frontend developer, waar zij talen kent zoals HTML, CSS, PHP maar ook SQL. Ze vind accessibility erg belangrijk en bemoeit zich daar ook mee in het bedrijf waar ze werkt. Ze is een voorstander van inclusive design.

## Hoe ging de test?
Een belangrijk onderdeel van de eerste test was ook haar huidige situatie verkennen middels vragen. Na de vragen zijn we begonnen met onze eerste kleine prototypes/testjes. Als team vonden we het logischer om veel verschillende dingen te laten testen en zien hoe ze daar op reageerde, in plaats van een groot prototype te maken.

### Verkennende vragen
*Deze vragen zijn gesteld als team, de notulering hiervan is gedaan door [Nathan Bommezijn](https://github.com/dewarian)*

**Gebruik je ondersteunende software om iets te genereren?**
* Captions genereren als die niet bestaan? Doof persoon ondertitels maken, je kan niet verwachten dat ze deze maken. Dus het moet dus door de
content creator gedaan worden en niet door de video. Bestand corrigeren. Darice twitter heeft twee bedrijven voor de transcriptie. Maar AI voor NL is nog niet echt goed net als engels. dus echt nog handmatig werk..

**Kun je laten zien hoe je filmpjes op YouTube kijkt?**
* Doet met captions of niet? Moet wel, captions zijn dan aan, anders is het gewoon niet toegankelijk.

**Is er op dit moment een voorbeeld waarin closed captions wel goed worden
toegepast voor jou?**
* Bedrijven die al goeie captions maken voor slecht /niet horende? Bekende bedrijven zoals Netflix voor nederlandse films geen captions, producer die hiervoor zorgde maakte er geen tijd voor, dus is wel belangirjk dat TED is bv een goede voorbeeld hiervan, podcasts, allemaal hebben een transcript.

**Hoe kijk je naar het nieuws of hoe lees je het? Lezen of video met ondertiteling kijken?** 
* Leest nieuws liever, nieuws verslaving met de guardian, geen tv, covid-19 live blog van nu.nl en andere om objectief te blijven ipv subjectief, beetje skeptisch over hoe mensen het overbrengen.

**Hoe komen emoties over?**
* Het is lastig want je kan niet de tonatie horen, reddit had iets interessants, fav show: friends
*LachTrack, fake laugh, maar ze maakte gebruik van een publiek ipv een track omdat nieuwe generatie weet niet als het voor een live public is. Als doof persoon is het ook grappig zonder de live track en dergelijke, dus de scriptie van een show / serie is belangrijk net als hoe acteurs acteren. Beetje verdiepen van horror films, de expressies zo goed en visuals zo eng zijn dat je als iemand zonder geluid ook bang van kan worden. Visual en mood is belangrijk. Veranderd van smaak als je doof wordt.

**Kun je liplezen?**
* JA, Engels, Nederland, Spaans, Papiamento 

**Podcasts luister je dan?**
* Meeste Nl podcasts hebben geen transcript, maar Vasilis heeft er een, heeft er een over UI, vele engelse hebben er wel een maar die kijkt ze niet want die zijn niet heel interessant, dus kijkt elke 1 of 2 weken.
* Bekende schrijver heeft ene podcast met gasten die kijkt ze wel, duurt lang voor de transcript kijken als het er is. en door de traagheid duurt de transcript lang. invested in de gastspreker anders verliest ze de interesse. Ontdek dat de podcast geen transcript heeft.
* Damn honey, gebaseerd in AMS, feminisme, reeks over de verkiezingen met de lijsttrekkers en dit kon ze veel lezen omdat ze dit getranscript had

**Waar vind je de transcripted podcasts?**
* Vele vind ze op de websites van de podcasts zelf. want de transcript staat daar.
* USA website veel verder in toegankelijk. transcript terug vinden op algemene website om de transcript te vinden.
* Ideale wereld apple music Spotify voor een transcript. Dat is de droom weet nog niet waarom dit nog toegankelijk is. gebruikt Spotify
* Android voor live transcript en een android feature maar werkt niet altijd.
  * Live transcribe
  * Oppo reno
* Video afspeelt zou de live transcribe afspelen werkt alleen met de google
pixels.

**Welke devices gebruik Darice?**
* Oppo reno
* Apple iPad
* macbook pro
* twee externe schermen
* applicatie die de text streamt, verbinding is weggevallen. (persoon die transscribe)
macbook en Oppo, niet iemand die flexibel is dus niet altijd macbook maar op bank / bed pakt ze de telefoon

**Van welke browsers maakt zij vooral gebruik?**
* Liefst gebruikt Darice firefox, dagelijks browser, de rest heeft ze om het te testen.

### Eerste prototypes & testjes
Ik zat bij de Podcast groep, die voor Darice een betere ervaring willen ontwikkelen voor het lezen van podcast transcripts.
Hiervoor hadden wij 5 verschillende testjes ontwikkelt:
* Hoe kleur emotie kan toevoegen in tekst
* Meer informatie van sprekers toevoegen zodat het wellicht beter te volgen is
* Font size & Font family
* Hoeveel tekst per pagina? Tekst breedte?
* Animatie

#### Hoe kleur emotie kan toevoegen in tekst
![kleur emotie](https://github.com/StanBankras/human-centered-design-2021/blob/master/images/test-1/color-emotion.gif?raw=true)

Darice vond het toevoegen van kleur in tekst op het eerste gezicht wel een goed idee: het is ook een van de weinige manieren om het op een eenvoudige manier over te brengen. Later tijdens de tests kwam ze zelf met een, denk ik, nog belangrijker punt: de tekst van een podcast in de meeste transcripts is opgeschoond. Volgens Darice zou de tekst gewoon puur moeten blijven, ook met spreekfouten. Dat gebeurt ook echt in de podcast, dus ze vind het fijn als ze alles mee krijgt.

#### Meer informatie van sprekers toevoegen zodat het wellicht beter te volgen is
![spreker informatie](https://github.com/StanBankras/human-centered-design-2021/blob/master/images/test-1/speaker-visualization.gif?raw=true)

Dit was het onderdeel waar ik een aanname over had. In een podcast komen meerdere sprekers voor, maar het leek mij moeilijker om te volgen welke sprekers er aanwezig zijn als je de stemmen niet hoort. Daarom had ik samen met Sanne een prototype gemaakt die beide scenarios kon 'togglen'. 

De reactie van Darice hierop was duidelijk: zonder plaatjes vind ik beter. Daar was ze erg snel over uit, ze wil niet continu staren naar de personen, dat heb je in een echte podcast ook niet zei ze.

#### Font size & Font family
![fontsize](https://github.com/StanBankras/human-centered-design-2021/blob/master/images/test-1/font-size.gif?raw=true)

We vonden het ook interessant om te weten wat Darice een prettige font-size, line-height en lettertype vond. Daarvoor had Nathan N een prototype gemaakt waarbij Darice dit zelf kon instellen.

Zij vond dit duidelijk erg leuk om te doen en stelde zelfs voor dat dit standaard bij transcripts aanwezig zou moeten zijn. Hier komt natuurlijk ook een deel van haar achtergrond terug: als frontend developer is dit natuurlijk interessant.

#### Hoeveel tekst per pagina? Tekst breedte?
![tekst per pagina](https://github.com/StanBankras/human-centered-design-2021/blob/master/images/test-1/font-width.gif?raw=true)

Nathan B had gekeken naar breedte van tekst op de pagina. Darice vond de versie met 65 character het beste, maar noemde zelf een heel specifiek getal: 600px. Dit zou volgens haar de beste breedte zijn van de tekst. Ook omdat wanneer je de font-size aan zou passen, 65 characters ook weer breder zouden worden.

#### Animatie
![animatie](https://github.com/StanBankras/human-centered-design-2021/blob/master/images/test-1/animation.gif?raw=true)

Bij het zien van de pagina met animatie, zag ik haar fronsen met haar wenkbrauwen: dit had geen goede indruk bij haar. Ik denk dat ze dus niet op zoek is naar een soort show, het moet duidelijk blijven.

Darice noemde dat bijvoorbeeld het dikgedrukt maken of ALL CAPPS maken van een woord met nadruk al zou helpen.

## Wat ging goed en wat minder goed?
De test verliep erg goed. Ik was onder de indruk van het tempo waarop het gesprek met Darice alsnog verliep, ondanks dat zij alles eerst naar haar getypt moet krijgen en moet lezen.

**Wat ging goed?**
* De opzet met kleine testjes was een goede manier om tot veel inzichten te komen en om Darice ook beter te leren kennen in haar omgang met het web
* Darice was duidelijk en niet bang om een idee gelijk af te keuren, hierdoor weten wij ook waar we aan toe zijn
* Nathan N nam de leiding in het gesprek, wat voor een goed verloop van de test zorgde

**Wat ging minder goed?**
* Voor Darice is het heel belangrijk dat een test een duidelijk doel heeft, waarop zij kan reageren zonder dat wij dat te veel moeten uitleggen. Dit kon beter voor de meeste tests

## Conclusies
* Transcripts horen niet te lezen als een boek: menselijke spreekfouten zijn een feit en moeten volgens haar in een transcript verwerkt worden
* Te veel afleiding door plaatjes van sprekers continu in beeld is niet gewenst
* Haar gewenste letter grootte is 22px en interline 33px
* Darice houd ervan om de pagina te beinvloeden door knoppen te klikken of sliders te verschuiven
* 600px is volgens Darice een goede breedte voor de tekst

## Plannen voor volgende test
1. Schetsen maken van een aantal ideeen die ik heb voor prototypes
2. De beste ideeen uitwerken in code (simpel, maar werkend)
3. Een test plan opstellen die ik kan uitvoeren tijdens de test: omdat communicatie met Darice het beste verloopt als je een duidelijk plan hebt