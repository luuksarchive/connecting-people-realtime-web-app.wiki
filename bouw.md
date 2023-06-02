# 🏗️ Bouw

## 📅 23 mei 2023
Vandaag ben ik begonnen met de header in elkaar zeten. Voor dat ik begonen ben heb Tom & ik (sascha) een call gehouden om ontwerpen te bespreken. Ik omschreef mijn ontdekking van de curve hen hij stelde de vraag of ik niet een schaduw kon doen. Dit is mogelijk in Illustrator zo ik probeerde het. De voordeel die dit had is dat deze in een pixel waarde staat. Het jammere is dat toen ik de svg importeerde de path in de svg kleiner zijn dan de svg zelf Hierdoor zijn ze weer niet goed uitgelijnd. Ook was de schaduw van 5px kleiner dan een 5px `hr` op de website. Ik weet niet waardoor dit om maar deze header idee kunnen we niet maken.

Nu ga ik beginnen met de header maken. het is makkelijk om mijn ontwerp aan te passen (in code). Het is vooral veel dingen verwijderen en waardes aanpassen. Tijden het maken van de header heb ik rekening gehouden met Progressive Enhancement. Dit om te zorgen dat mijn header (vooral mobile header) werkt bij iedereen of ze nu wel of geen javascript hebben. 

<img width="100%" alt="foto van de header die ik heb gemaakt" src="https://github.com/luukbrauckmann/sprint-11-leertaak/assets/112861160/c0024d26-9782-4766-bd27-ad7aa26f22cf">

## 📅 24 mei 2023

Ik heb vandaag een bus gemaakt die van vervoerregio zou kunnen zijn. Ik heb dit kunnen doen doordat ik in mijn vooropleiding als dtp-er & mediavormgever veel geleerd en gebruik heb gemaakt van AI (Adobe Illustrator). Als stijl moet het met genoeg detail zijn maar niet te realistisch. De karakters moeten lopen zo hebben we besloten de stijl van "prison architect" te doen. Ik wilde de bus iets realisteiser maken om meer focus er op te legen.

Ik ben begonnen met goede afbeldingen zoeken die ik kan gebruiken om een goede tekening/overtrek te kunnen maken. Ik heb een foto van een gvb toy bus gevonden die ik goed kon gebruiken. Er zitten geen ramen is zo ik kan goed kijken daar de binnenkant, de foto is ook van de linker zijkant gemaakt zo het komt overeen met hoe ik de bus moet maken. Vervolgens ben ik begonnen met maken, ik heb niet super netjes gewerkt, omdat het snel moet en ik verder wil met web development in plaats van werken in Illustrator. Ik heb mijn voorgang gedeeld met mijn teamleden via teams zodat hun de progressie bij kunnen houden met mij tips/tops kunnen geven. 

## 📅 25 mei 2023

De bus was nog niet hellemaal af. De bestuurder, trap en de ramen in de achtergrond ontbrak ik. deze heb ik vandaag gemaakt en toegepast, zo nu is de bus hellemaal af.

Ik heb de svg bekeken in `visual studio code` en zag wat vervelende fouten. de eerste die ik zag was een `defs` tag. Ik heb opgezocht wat dit beteken en ik kreeg dit: "The <defs> element is used to store graphical objects that will be used at a later time. Objects created inside a <defs> element are not rendered directly. To display them you have to reference them (with a <use> element for example)". Ik denk dat dit de onderdelen die buiten mijn tekengebied staan in de svg. Deze heb ik verwijder en nu is dit inderdaad weg. 

De tweede is dat de svg veel groepen met path heeft zonder benaming.<br>
Svg zijn allemaal lagen met objecten. Ik heb deze objecten een duidelijke namen proberen te gegeven en onnodige groeperingen verwijderd. Door dit te doen hoop ik dat de svg makkelijker te lezen is. Om deze structuur beter te maken ben ik voor het mooie te veel tijd besteed, maar het werkt wel. De namen zijn wel mee gekomen en de groepering die ik heb gemaakt ook, het vervelende is dat er nog meer groepen zijn aangemaakt. dit is niet een groot probleem maar nu moet je iets meer zoeken naar de juiste groep. (die extra groepen `<g>` kan ik niet via Illustrater veranderen.)

Hieronder kan je zien hoe de bus nu er uit ziet

<img width="100%" alt="Mijn illustratie van een bus die van Vervoerregio Amsterdam kan zijn" src="https://github.com/luukbrauckmann/sprint-11-leertaak/assets/112861160/6b50af43-f4ce-4300-abe2-8cd838c72a63">

<br><br><br>

Ik heb de bus SVG in de HTML gezet en alvast de move in animatie eraan gekoppeld.

Ik zie dat de svg nog een paar kleine schoonheid foutjes heeft. Op sommige plekken kan de de blauwe achtergrond kleur dien op plekken waar dat niet zou moeten, ook ben ik link boven de een ronding vergeten waardoor je de achtergrond kan zien. Dit komt doordat svg werkt met coordinaten en angles. Dit zijn wiskundige vormules en sommige dingen kunne een klein beetje verplaatsen, dit is wat je ziet. Je kan dit vorkomen door onderdelen van de svg elkaar te laten overslapen zodat het meer speelruimte heeft. Dit heb ik vandaag ook nog aangepast, Nu zou het er goed uit moeten zien. Bekijk hieronder de fouten:

<img width="300" alt="een foto van de fouten die je ziet in de svg" src="https://github.com/luukbrauckmann/sprint-11-leertaak/assets/112861160/3b663efd-fcfb-4b39-8d45-178cf34b514c">
<img width="300" alt="een foto van de fouten die je ziet in de svg" src="https://github.com/luukbrauckmann/sprint-11-leertaak/assets/112861160/805f35e4-f4b9-4398-afe4-9df265a9ecf2">

## 📅 30 mei 2023
beter header, footer, hero
## 📅 31 mei 2023
form (dialog), Progressive Enhancement
## 📅 31 juni 2023

