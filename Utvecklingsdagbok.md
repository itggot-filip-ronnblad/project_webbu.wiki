# 2018-03-28

## Vad har jag gjort idag
Idag har jag fortsatt med scss och är nu klar med implementeringen så att alla sidorna ser bra ut och ungefär hur de såg ut innan med små justeringar för att göra så att det såg bättre ut. Jag blev klar med overview sidan, tack sidan och log in sidan. Jag fixade även problemet med dubbla row-gap och problemet var att jag hade satte elementet till rows som egentligen inte fanns så jag satte elementet i den sista raden i gridsystemet. 

## Vad var svårt?
Jag hade ett problem med att fortsätt knappen på overview sidan inte fungerade av någon anledning. Jag kollade saker som om jag hade länkat rätt och allt verkade vara i sin ordning. Problemet tog jag sedan reda på var att en del av footern täckte knappen vilket gjorde att jag av någon anledning inte kunde klicka på den. Så jag flyttade upp knapparna lite för att de inte skulle täckas.

## Vad ska jag göra nästa gång?
Nu är jag klar med skrivandet och har bara filmen kvar att göra.  

# 2018-03-23

## Vad har jag gjort idag?
Idag har jag fortsatt med att implementera scss. Detta har gått hyfsat ok när jag väl fick kolla på alla mina filer. Jag har nu blivit klar med startsidan, registersidan och nästan klar med overviewsidan.

## Vad var svårt?
Ett stort problem jag stötte på var att bilden på startsidan inte ville anpassa sig till vad jag hade satt den till. Men det jag helt hade glömt var att sätta mitt main element i gridsystemet. Väl när jag gjort det så gick det mycket lättare. Sedan mot slutet har jag också haft ett problem med att det ser ut som att det finns dubbla row-gap i vid sista boxen overview gridsystemet som jag inte vet varför det sker. Detta har jag inte löst än.

## Vad ska jag göra nästa gång?
Nästa gång ska jag fortsätta med det problemet och även se till att de andra sidorna också ser bra ut.

# 2018-03-16

## Vad har jag gjort idag?
Idag har jag lagt in en Photoshop fil som jag missat. Jag har även börjat implementera stasis och sass. Detta har jag däremot gjort i en sepparat mapp för att fortfarande ha kvar min gamla uppgift för att inte förstöra allting.

## Vad var svårt?
Att komma ihåg hur man implementerar dessa. Jag använde mig av exemplet i classroom som hjälp för detta.

## Vad ska jag göra nästa gång?
Jag ska fortsätta med implementationen av Stasis och göra så att allting inte ser fel ut. Detta ska jag göra genom att sätta nya klasser på vissa element.

# 2018-03-07

## Vad har jag gjort idag?
Fixat problemet, det var ett </a> för mycket som jag tog bort. JAg löste det själv när jag fått lite vila under natten.

## Vad var svårt?
Att hitta problemet.

## Vad ska jag göra nästa gång?
JAG ÄR KLAR!!!!!!

# 2018-03-06

## Vad har jag gjort idag?
I princip resten. Jag gjorde "overview" sidan, "tack" sidan och "log in" sidan. Jag lyckades av någon anledning däremot inte länka log in knappen på varje sida till log in sidan vilket jag ska se om jag kan få hjälp med framöver.

## Vad var svårt?
Det gick relativt bra denna och stötte inte på någonting som var särskilt svårt.

## Vad ska jag göra nästa gång?  
Nästa gång ska jag försöka få hjälp med problemet där jag inte kunde länka. Annars är jag så gott som klar.

# 2018-03-02

## Vad har jag gjort idag?
Idag har jag gjort klart min registrera sida. Jag la till alla inmatningsfält chekboxen och acceptera knappen.

## Vad var svårt
Det svåraste var att få inmatningsfälten till storleken jag ville. Jag ville ha dem lika stora som placeringen jag hade gett dem i gridsystemet. Jag insåg att när jag försökte med width: 100%; så gjorde jag det för diven jag hade gjort för inmatningsfältet istället för i själva inputen.

Jag hade även problem med att titeln på sidan förflyttades lite till vänster. Jag insåg senare att jag av misstag hade gett ett annat element samma klass vilket gjorde att när jag trodde att jag bara ändrade ett element ändrade jag även titeln.

## Vad ska jag göra nästa gång?
Nästa gång ska jag påbörja nästa sida som antagligen kommer bli översiktssidan där man ser vad man har skrivit innan man accepterar. 

# 2018-02-09

## Vad har jag gjort idag?
Idag har jag gjort klart min första sida med footer och text på bilden. Jag har även länkat till ett nytt html dokument som jag ska använda till sidan där man ska registrera sig.

## Vad var svårt?
För att få knapparna att fungera så var jag tvungen att istället för att lägga ett link element i ett button element var jag tvungen att göra det omvända. Detta gjorde så att alla knapparna blev mycket mindre än va de var innan. Detta problem brottades jag med ett tag. Lösningen var att jag var tvungen att jag i css fick sätta width och height på button till 100% så att den fyllde upp hela platsen den hade i gridsystemet. Innan så anpassades knappens storlek till hur mycket text som var på knapparna.

## Vad ska jag göra nästa gång.
Nästa gång ska jag fortsätta med register sidan där jag ska göra alla inmatningsfält. 

# 2018-02-02

## Vad har jag gjort idag?
Idag har jag placerat ut element i mitt gridsystem, gjort loggan i photoshop, lagt in en bild till huvudsidan och eftersom att jag nu var klar med stilguiden i gränsnittsdesignen har jag även ändrat färgerna på de olika elementen.

## Vad var svårt?
Idag hade jag problem med att få napparna att se ut som jag ville och vara på rätt plats. Detta löste jag med att göra ett nytt grid i naven med tre kolumner vilket gjorde att jag kunde placera ut de tre knapparna i naven utan problem.

## Vad ska jag göra nästa gång?
Nästa gång ska jag fortsätta med detaljer på första sidan. Till exempel så är logg in knappen alldeles för stor. Jag vill även få klart min footer och kanske ändra proportioner på bilden. 

# 2018-01-26

## Vad har jag gjort idag?

* Gjort ett gridsystem
* tilldelade mina element en position i grid systemet.
* Började att göra naven med log in knapp och titel.

## Vad var svårt?

Det som var svårt idag var att göra ett gridsystem i headern och sedan lyckas placera ut elementen i headern. Jag satt även ett tag och försökte få bort understräcket från min länk. Jag fixade det genom att istället för att skriva text-decoration: none; i elementet button var jag tvungen att göra det i länken a istället.

## Vad ska jag göra nästa gång?

Nästa gång ska jag göra klart min header och även göra loggan i photoshop. Förhoppningsvis kommer jag vara klar med stilguiden i gränssnittsdesignen så jag även kan börja följa den med färger och fonter.

# 2018-01-19

## Vad har jag gjort idag?

* installerat github desktop.
* Gjort en layout till designen.
* Fixat mapstruktur till projektet.

## Vad har jag lärt mig/vad var svårt?

Jag har lärt mig hur github fungerar och hur jag använder det. Det svåraste var att förstå hur det fungerade men när man har lärt sig det är det väldigt praktiskt.

## Vad ska jag göra nästa gång?

Nästa gång är det dags att skapa gridsystemet i en css fil och fortsätta därifrån med att skapa header och meny om jag hinner.