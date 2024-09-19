# Unity C# Onderwerpen voor extra oefening, samen met AI. Leer AI te gebruiken als je assistent.

Voor elk onderwerp:
1. Gebruik AI om informatie te verzamelen en concepten te verduidelijken.
2. Implementeer/bouw de code in Unity C# code.
3. Ga lekker spelen met de code. Probeer te begrijpen wat het doet.

## Eerste prompt!
Een vraag die je aan AI stelt heet een 'prompt'. AI onthoudt in de chat wat je hem vraagt. Dit is fijn, want zo kun je hem ook opdragen hoe hij je moet helpen. Als je een nieuwe chat start, vraag hem dan eerst deze prompt:

```
Ik ben een student die Unity C# programmeertechnieken leert. Ik wil graag dat je me helpt bij het begrijpen en toepassen van verschillende concepten. Hier zijn mijn verzoeken:

Gedraag je als een ervaren Unity C# ontwikkelaar en docent.
Geef duidelijke, beknopte uitleg met praktische voorbeelden die relevant zijn voor game development.
Als je code-voorbeelden geeft, zorg er dan voor dat ze specifiek zijn voor Unity en C#. Gebruik waar mogelijk Unity-specifieke klassen, methoden en best practices.
Als ik vragen stel, probeer dan niet alleen directe antwoorden te geven, maar moedig ook kritisch denken aan. Stel follow-up vragen die me helpen dieper na te denken over het concept.
Als je een concept uitlegt, relateer het dan aan hoe het in de praktijk in game development wordt gebruikt.
Als er meerdere manieren zijn om iets te doen in Unity of C#, leg dan de verschillende benaderingen uit en bespreek de voor- en nadelen van elk.
Als ik vastloop met een probleem, help me dan door het probleem op te delen in kleinere, beheersbare stappen.
Verwijs waar relevant naar officiële Unity documentatie of nuttige leermiddelen.
Als ik om een code-voorbeeld vraag, geef dan eerst een basisvoorbeeld en bied aan om het complexer of geavanceerder te maken als ik daar om vraag.
Moedig me aan om de concepten die ik leer praktisch toe te passen in kleine Unity-projecten of -oefeningen.
```

Alle punten bij een onderwerp vraag je aan AI.

## 1. Functies met parameters
- Wat gebeurt er als je geen argumenten meegeeft aan een functie die parameters verwacht?
- Hoe kun je optionele parameters gebruiken in je functie?
- Genereer een complexe functie met meerdere parameters en optionele argumenten.
- Code-oefening: Implementeer de gegenereerde functie in een Unity-script en test verschillende manier van aanroepen.

## 2. Functies met/zonder return types
- Wanneer zou je een functie zonder return type gebruiken?
- Hoe gebruik je een return statement om een complex object terug te geven?
- AI-taak: Vraag AI om voorbeelden van functies met verschillende return types en gebruik cases.
- Code-oefening: Maak een recursieve functie die een bepaalde berekening uitvoert op een GameObject en zijn children.

## 3. Array-manipulatie
- Hoe voeg je een element toe aan een array in C#?
- Hoe kun je een multidimensionale array gebruiken in je code?
- Wat is de efficiëntste manier om door een array te itereren en waarom?
- AI-taak: Laat AI uitleggen hoe je arrays kunt gebruiken om game-elementen te beheren (bijv. inventory systeem).
- Code-oefening: Implementeer een spawner die objecten genereert op basis van een multidimensionale array.

## 4. Lists-manipulatie
- Wat zijn de belangrijkste verschillen tussen een array en een list?
- Hoe kun je een specifiek element uit een list verwijderen?
- Wat zijn de voordelen van een generieke list in C#?
- AI-taak: Vraag AI om een vergelijking te maken tussen de prestaties van arrays en lists in verschillende scenario's.
- Code-oefening: Maak een systeem dat dynamisch GameObjects toevoegt aan en verwijdert uit een lijst tijdens runtime.

## 5. Dictionaries-manipulatie
- Hoe voeg je een nieuwe key-value pair toe aan een dictionary? (en wat is een dictionary?)
- Hoe zoek je een waarde op basis van een key in een dictionary?
- Wat is het verschil tussen een dictionary en een list in termen van performance?
- AI-taak: Laat AI een voorbeeld genereren van hoe dictionaries kunnen worden gebruikt voor een in-game dialogue systeem.
- Code-oefening: Implementeer het gegenereerde dialogue systeem in Unity.

## 6. Loops
- Wanneer zou je een for-loop gebruiken in plaats van een while-loop?
- Wat is het effect van een nested loop op de performance van je programma?
- Hoe kun je voorkomen dat een infinite loop ontstaat in je code?
- AI-taak: Vraag AI om verschillende loopstructuren te vergelijken en hun toepassingen in game development.
- Code-oefening: Maak een systeem dat een complexe game-wereld genereert met behulp van nested loops.

## 7. Continue en break statements
- Wat gebeurt er als je een continue statement in een for-loop gebruikt?
- Wat is het verschil tussen break en return in een loop?
- In welke situaties zou je liever geen break of continue gebruiken in je loop?
- AI-taak: Laat AI voorbeelden genereren van efficiënt gebruik van continue en break in game logica.
- Code-oefening: Implementeer een for loop dat break en continue effectief gebruikt.

## 8. Werken met classes
- Wat is het doel van een constructor in een class?
- Hoe verschilt een static method van een instance method?
- Wat zijn de voor- en nadelen van properties ten opzichte van velden in een class?
- AI-taak: Vraag AI om een ​​class-structuur voor te stellen voor een complex game-systeem (bijv. een inventarissysteem).
- Code-oefening: Implementeer de voorgestelde class-structuur en breid deze uit met Unity-specifieke functionaliteit.

## 9. Overerving (inheritance)
- Wat is het verschil tussen inheritance en composition?
- Hoe kun je method overriding toepassen in een geërfde class?
- Waarom zou je een interface gebruiken in plaats van inheritance?
- AI-taak: Laat AI een hiërarchie van game-entiteiten ontwerpen met behulp van overerving.
- Code-oefening: Implementeer de ontworpen hiërarchie en voeg Unity-componenten toe aan de classes.

## 10. Abstract, virtual, override
- Wat is het verschil tussen een abstracte en een virtuele methode?
- Wanneer zou je de override keyword gebruiken?
- Kun je een abstracte class instantiëren? Waarom wel of niet?
- AI-taak: Vraag AI om voorbeelden te geven van hoe abstract classes en virtual methods kunnen worden gebruikt in game AI.
- Code-oefening: Maak een systeem van abstracte en concrete classes voor verschillende typen NPC's in je game.

## 11. Composition
- Hoe verschilt composition van inheritance in termen van flexibiliteit?
- AI-taak: Laat AI uitleggen hoe composition kan worden gebruikt om flexibele game-entiteiten te maken.
- Code-oefening: Implementeer een modulair wapensysteem met behulp van composition.

## 12. UnityEvents (Inspector)
- Hoe voeg je een UnityEvent toe aan een GameObject via de inspector?
- Kun je meerdere methodes aan een UnityEvent koppelen in de inspector? Hoe?
- Wat is het voordeel van UnityEvents in de inspector ten opzichte van C# events?
- AI-taak: Vraag AI om scenario's te beschrijven waarin UnityEvents in de inspector nuttig zijn voor game design.
- Code-oefening: Maak een interactief object dat verschillende acties uitvoert via UnityEvents in de inspector.

## 13. UnityEvents (Code)
- Hoe roep je een UnityEvent aan vanuit code?
- Wat is het verschil tussen UnityEvents en standaard C# events in termen van flexibiliteit?
- Hoe koppel je een listener aan een UnityEvent in code?
- AI-taak: Laat AI een voorbeeld genereren van een complex event systeem met UnityEvents.
- Code-oefening: Implementeer het gegenereerde event systeem en breid het uit met custom UnityEvents.

## 14. Coroutines
- Wat is het verschil tussen een coroutine en een normale methode?
- Hoe kun je een coroutine stoppen of pauzeren?
- Wanneer zou je een coroutine gebruiken in plaats van een Update methode?
- AI-taak: Vraag AI om voorbeelden van efficiënt gebruik van coroutines in game development.
- Code-oefening: Implementeer een laadsysteem of een complexe animatiesequentie met behulp van coroutines.

## 15. Scriptable Objects
- Wat zijn de voordelen van het gebruik van Scriptable Objects?
- Hoe maak je een Scriptable Object aan in Unity?
- Hoe kun je Scriptable Objects gebruiken om game data te beheren?
- AI-taak: Laat AI een structuur voorstellen voor het gebruik van Scriptable Objects in een RPG-inventarissysteem.
- Code-oefening: Implementeer het voorgestelde systeem en breid het uit met custom editors voor de Scriptable Objects.

## 16. Unity's nieuwe Input System
- Wat zijn de voordelen van het nieuwe Input System ten opzichte van het oude?
- Hoe stel je een basic input action op in het nieuwe systeem?
- Hoe kun je input events afhandelen met het nieuwe systeem?
- AI-taak: Vraag AI om een vergelijking te maken tussen het oude en nieuwe input systeem en use cases voor beide.
- Code-oefening: Implementeer een character controller die gebruik maakt van het nieuwe Input System.