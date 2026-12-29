# Systemintegration för klassen Java 17, vårterminen 2018

Välkomna till kurssidan för Systemintegration!

Nedan kommer ett schema. Det är viktigt att ni tittar i schemat och
förbereder er inför lektionerna.

Kursen har ingen tenta, utan en
[laboration](Assignment_SubstituteTeacherScheduler.md) som skall
lämnas in. Ni får lektioner som hjälper er att klara laborationen men
detta bygger också på att ni gör "läxor" enligt vad som anges i schemat.
Laborationen är ett system med databas och Java-servlet som publicerar
JSON och slutligen en Android-app som kopplar upp sig mot er
Java-servlet och hämtar JSON. Vi bygger systemet stegvis, så det är
viktigt att ni har varje steg klart då stegen bygger vidare på varandra.

I slutet av kursen tar vi fram Android-appen. Det är ingen Android-kurs,
utan en workshop/tutorial i två dagar (två tillfällen), så en lärare
visar er alla steg för att ta fram appen (men ni skriver själva av det
läraren visar).

# Vecka 10, torsdag 8/3 - intro, bash

## Mål för dagen

- Alla har bash (antingen på Mac eller Cygwin)
- alla har programmen och en editor
- alla kan cd, mkdir osv (grundläggande bash - arbeta i terminalen)
- Alla är medvetna om att lektionerna är 09:00 - 12:00 och inte det som
  står i Yrgos fantastiska schema

## Tema

Introduktion till kursen, installation bash, introduktion bash: cd, pwd,
mkdir, cp, mv, wget -O

Installera program: wget, editor (notepad++, sublime, eller annat)

## Tider för dagen

- 9:00 Introduktion till kursen och labben, installation av bash och
  program (workshop - läraren leder)
  - OBS: Inga slides finns till Installation av Cygwin - Ni får länkar
    till wikin och filmerna
  - Presentation: [Introduktion till
    kursen](\_Media_Introduktion-Systemintegration_2018_YRGO.pdf.md)
  - [Laborationen](Assignment_SubstituteTeacherScheduler.md)
- 10:00 Installation av program - introduktion till bash
  - Wiki-sida: [Bash installation](Bash_Bash-Installation.md) - Se
    även skriptet nedan!
- Lektion: Introduktion till Bash. Slides:
  [Introduction-to-bash.pdf](\_Media_Lecture-Introduction-to-bash.pdf.md)
  - Video film finns: [Setting up your
    environment](https://vimeo.com/channels/1095443)
  - Fler filmer finns på wiki-sidan
    [Bash-introduction](Bash_Bash-introduction.md#Chapter_Videos)
- 11:00 Lektion: Introduktion till bash
  - Presentation: [Introduction to
    bash](\_Media_Lecture-Introduction-to-bash.pdf.md) (24 sidor)

### Installationsinstruktioner

Börja med att installera programmen curl och unzip (på Mac respektive i
Cygwin). Kör sedan skriptet nedan från en terminal:

- Du har väl curl och unzip installerat nu? I så fall, kör följande
  kommando:
  ``` bash
   curl https://raw.githubusercontent.com/progund/utils/master/bin/jd-bootstrap.sh | bash
  ```
- om kommandot ovan inte fungerar och du får en utskrift som ser ut
  ungefär så här
  `curl: (77) error setting certificate verify locations:"`, kör
  följande kommando istället:
  ``` bash
   curl --insecure https://raw.githubusercontent.com/progund/utils/master/bin/jd-bootstrap.sh | bash
  ```
- Klicka [här](Software_used.md#On_your_OS) för mer information om
  scriptet.
- Skriptet hämtar och installerar programvara som är bra att ha under
  kursen

### Se till att er editor går att starta från terminalen via bash

- Fixa PATH till er editor. Exempel: Notepad++ på windows:

Lägg till följande i .bashrc i er hemkatalog:

``` Bash
export PATH=$PATH:/cygdrive/c/Program\ Files/Notepad++/
```

Det finns anvisningar för Atom på sidan [Editor](Editor.md) - ni
väljer vilken editor ni använder. Läraren ger inte support på IDE:er
såsom Netbeans, Eclipse, IntelliJ - ni sköter sånt själva - våra
instruktioner utgår från en vanlig text-editor (emacs, atom, notepad++,
sublime osv som startas från bash).

## Läxa till nästa dag

- Bash-övningar:
  - [Bash:Bash-introduction#Exercises](Bash_Bash-introduction.md#Exercises)
  - [Bash:Bash-structure#Exercises](Bash_Bash-structure.md#Exercises)
- Repetera Interface och Exceptions (Java) (läs wikisidorna, kolla
  filmerna, kika på övningarna)
  - [Interfaces\_-\_Introduction](Chapter_Interfaces\_-\_Introduction.md)
    - [Interfaces - Introduction -
      Exercises](Chapter_Interfaces\_-\_Introduction\_-\_Exercises.md)
  - [Interfaces\_-\_Implementing_an_interface](Chapter_Interfaces\_-\_Implementing_an_interface.md)
    - [Interfaces\_-\_Implementing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Implementing_an_interface\_-\_Exercises.md)
  - [Exceptions\_-\_What_is_it](Chapter_Exceptions\_-\_What_is_it.md)
    - [Exceptions\_-\_What_is_it\_-\_Exercises](Chapter_Exceptions\_-\_What_is_it\_-\_Exercises.md)
  - [Exceptions\_-\_Two_main_types](Chapter_Exceptions\_-\_Two_main_types.md)
    - [Exceptions\_-\_Two_main_types\_-\_Exercises](Chapter_Exceptions\_-\_Two_main_types\_-\_Exercises.md)

# Vecka 11 torsdag 15/3 Repetition Interface, Exceptions

## Mål för dagen

Alla har fräschat upp interface och exceptions. Alla vet att de ska se
filmer i läxa.

## Tema

Repetition Java (interface, exceptions)

## Tider för dagen

- 09:00 Genomång läxa (någon övning - kort) och repetition interface
  - Lektion:
    [Interfaces-I-What_is_an_interface.pdf](\_Media_Interfaces-I-What_is_an_interface.pdf.md)
    (7 sidor)
  - Lektion:
    [Interfaces-II-interfaces-in-Java_s-API.pdf](\_Media_Interfaces-II-interfaces-in-Java_s-API.pdf.md)
    (9 sidor)
- 10:00 Lektion: Exceptions:
  - [Exceptions-I-What_is_an_exception.pdf](\_Media_Exceptions-I-What_is_an_exception.pdf.md)
    (15 sidor)
  - [Exception-II-Runtime-vs-checked.pdf](\_Media_Exception-II-Runtime-vs-checked.pdf.md)
    (16 sidor)
- 11:00 Övningar Interface och Exceptions - på wikisidor nedan:
  - [Interfaces - Introduction -
    Exercises](Chapter_Interfaces\_-\_Introduction\_-\_Exercises.md)
  - [Interfaces\_-\_Implementing_an_interface\_-\_Exercises](Chapter_Interfaces\_-\_Implementing_an_interface\_-\_Exercises.md)
  - [Exceptions\_-\_What_is_it\_-\_Exercises](Chapter_Exceptions\_-\_What_is_it\_-\_Exercises.md)
  - [Exceptions\_-\_Two_main_types\_-\_Exercises](Chapter_Exceptions\_-\_Two_main_types\_-\_Exercises.md)

## Läxa

Se filmer om HTTP och servlet-workshop, och response codes

- [HTTP (vimeo)](https://vimeo.com/channels/1317674)
- [Java Servlet Introduction
  Workshop](https://vimeo.com/channels/1329170)
- [Servlet Response Codes](https://vimeo.com/216177183)

# Vecka 12, tisdag 20/3 - Intro HTTP, Servlets, Response codes

## Mål för dagen

- Alla vet vad HTTP är
- alla har skapat en enkel servlet i workshopen och anslutit till den
  via browser etc(lwp-request)
- Alla vet vad Response codes (200, 404, 500 osv) är
- Alla har **i förväg** sett:
  - [HTTP-filmen](https://vimeo.com/channels/1317674)
  - [Servlet workshop-filmerna](https://vimeo.com/channels/1329170)
  - [Servlet Response Codes](https://vimeo.com/216177183)]
- Om ni vill kan ni utgå från servleten ni skapar i workshopen för er
  laboration och bygga vidare på den

## Tema

- Vad är HTTP och Servlets

## Tider för dagen

- 09:00 HTTP - föreläsning
  - Slides:
    [Introduction_to_HTTP.pdf](\_Media_Introduction_to_HTTP.pdf.md)
    (14 sidor)
- 10:00 Workshop - Servlet
  - Slides:
    [Introduction_to_Servlets.pdf](\_Media_Introduction_to_Servlets.pdf.md)
    (19 sidor)
  - Download problems using wget? See here:
    [Bash_FAQ#Certicate_errors_with_wget](Bash_FAQ.md#Certicate_errors_with_wget)
- 11:00 HTTP Response Codes
  - Slides:
    [Java-Web\_-\_Servlet_HTTP_response_codes.pdf](\_Media_Java-Web\_-\_Servlet_HTTP_response_codes.pdf.md)
    (10 sidor)
  - Om tid finns, gör övningarna här:
    [Exercises\_-\_Servlet\_-\_HTTP_response_codes](Java-Web_Exercises\_-\_Servlet\_-\_HTTP_response_codes.md)

## Läxa

- Gör övningar på response code om du inte hann under dagen
- Läs på vad XML och JSON är
- Se följande filmer:
  - [Introduktion till JSON](https://vimeo.com/channels/1188518)
  - [Introduktion till XML](https://vimeo.com/channels/1188501)
  - [Servlet serving XML or CSV or
    JSON](https://vimeo.com/channels/1193540) (OBS! Ni kommer använda
    annan JSON-syntax än i filmen!)
- Läs följande Wiki-sida:
  [Servlet_serving_XML_or_JSON](Java-Web_Servlet_serving_XML_or_JSON.md) -
  **särskilt versionen som använder org.json**

## Vanliga problem och dessas lösningar

- Problem att ladda ned winstone med wget (på MacOS) - Se:
  [Bash_FAQ#Certicate_errors_with_wget](Bash_FAQ.md#Certicate_errors_with_wget)
- Verifiera att du fått ned rätt fil: Kör kommandot `file` och ge
  JAR-filen som argument. Om file svarar "empty" eller "HTML" så gick
  det fel. Verifiera att länken till JAR-filen verkligen går till
  JAR-filen och inte till en HTML-sida med en länk till JAR-filen -
  korrekt svar från `file` ska vara
  `winstone.jar: Zip archive data, at least v1.0 to extract`
- Kompilerings fel
  - Class not found javax.http... Du måste ha med JAR-filen i classpath
    (`javac -cp winstone.jar .....`)
- Kör-fel
  - Kontrollera package-deklarationen och verifiera att filen ligger i
    en katalogstruktur som överensstämmer med paketnamnet (under
    `www/WEB-INF/classes/`

# Vecka 12, torsdag 22/3 - Introduktion XML, JSON

## Mål för dagen

- Alla vet vad XML/JSON är
- Alla har en servlet för sin labb som kan servera XML eller JSON (genom
  att titta på GET-parametrarna)

## Tema

XML och JSON - introduktion.

## Tider för dagen

- 09:00 Lektion: Introduktion till XML och JSON
  - Slides:
    [Introduction_to_JSON.pdf](\_Media_Introduction_to_JSON.pdf.md)
    (10s) Wikisida:
    [Introduction_to_JSON](Java-Web_Introduction_to_JSON.md)
  - Slides:
    [Introduction_to_XML.pdf](\_Media_Introduction_to_XML.pdf.md)
    (14s) Wikisida:
    [Introduction_to_XML](Java-Web_Introduction_to_XML.md)
- 10:00 Lektion: Servlet serving XML or JSON - Fokus är på
  GET-parametern `format` och if-satserna
  - Slides:
    [Servlet_serving_XML_or_JSON_using_org_json.pdf](\_Media_Servlet_serving_XML_or_JSON_using_org_json.pdf.md)
    (21s)
- 11:00 Lektion/workshop Läraren går igenom ett mycket liknande exempel
  på er labb här [Ett schedule-system för vikarier
  (github)](https://github.com/progund/web-misc/tree/master/nahid-sysint)
  Fokus ligger på att förklara Servleten, inte JDBC/Databasen mm, och
  vad det är till för (publicera schema) Till och med "END PART ONE"
  fortsättning följer!
  - [Manus: Walk-through - Schedule system for substitute
    teachers](\_Media_Walk-through\_-\_Schedule_system_for_substitute_teachers.pdf.md)
  - ***Notera:** Servleten i exemplet genererar HTML - er servlet i
    labben ska generera XML eller JSON i stället, beroende på
    format-parametern!*
  - Ni kan utgå från det systemet och anpassa det till er labb eller
    influeras av källkoden när ni skriver egen i labben
  - Vill ni ha mer av en utmaning, utgå från servleten i
    servlet-workshopen! Den innehåller mindre kod från lärarna
    (rekommenderas!)
  - Igen: Er servlet ska kunna svara med XML eller JSON, inte HTML så
    som exemplets servlet!

## Läxa

- ***Jobba med servleten*** som ni skapade i första workshopen
  (introduction to servlets) så att den kan svara på `format=xml`
  respektive `format=json`
  - Låt doGet() läsa parametern `format` och kolla om det är xml eller
    json. Om det är något annat eller om parametern saknas (getParameter
    returnerar då null), så ska servleten skriva ett felmeddelande
    "Format missing" eller "Format not supported"
  - Ni kan hårdkoda en låtsas xml som svar repsektive en låstas JSON som
    svar och skriva det som response
  - Titta på [labb-sidan](Assignment_SubstituteTeacherScheduler.md)
    för ett exempel på hur JSON kan se ut - vi går igenom JSON och XML
    senare i kursen!
  - Sätt rätt content-type på response: application/xml respektive
    application/json - titta i exemplet ovan för hur man sätter
    content-type (Ni kan googla content-type för json, xml och html
    eller få tips av läraren)
  - Testa att er servlet gör rätt genom att använda en browser - nästa
    gång kan vi visa hur man testar från bash!
- ***Läs på JDBC***:
  [Introduction_to_JDBC](JavaDB_Introduction_to_JDBC.md) (inklusive
  eventuella övningar och filmer) och se filmerna:
  - [Introduktion till JDBC 1/3 (Swedish)](https://vimeo.com/194838475)
  - [Introduktion till JDBC 2/3 (Swedish)](https://vimeo.com/194838509)
  - [Introduktion till JDBC 3/3 (Swedish)](https://vimeo.com/194838527)
- ***Läs wiki-sida***:
  [Introduction_to_layered_architectures](JavaDB_Introduction_to_layered_architectures.md)
  och se filmerna:
  - Java - introduktion till lagrad (eller skiktad) arkitektur [Video
    lecture (Swedish)](https://vimeo.com/channels/1190288) (6 parts)
    ([Motsvarande PDF](\_Media_Introduction_to_Layers.pdf.md))
- ***Läs wiki-sida***: [Getting started with
  SQLite](Database_Getting_started_with_SQLite.md) och se filmerna:
  - Kom igång med SQLite3 [(Swe)](https://vimeo.com/194837742)
  - Kom igång med SQLite3 Live-kodning
    [(Swe)](https://vimeo.com/194837717)

## Checklista för hur ni ligger till i labben

Efter idag ska ni ha tillräckliga kunskaper för att lösa task 1 och 2 i
labben. Se labbsidan för instruktioner:

- Ni ska ha skapat en förenklad variant av en klass som kan formatera
  Assignment till JSON genom att ändra lite i en klass från exemplet
  idag (ändra HtmlFormatter till en JsonFormatter som skapar Json lite
  hårdkodat) (task 1)
- Er servlet ska bry sig om GET-parametern `format` och om värdet är
  `json`, så ska doGet() anropa formattern och få lite fusk-JSON
  tillbaka som skrivs till response. Ni kan göra samma sak för XML om ni
  vill, skapa en fake-formatter för XML och låta doGet anropa den om
  format=xml... (task 2)

Denna checklista är för er som vill arbeta med labben redan nu och inte
bli stressade i slutet av kursen men det kommer finnas gott om tid att
bli klar ändå. Vi rekommenderar dock att ni följer våra checklistor
eftersom vi hänvisar till task:ar som handlar om sådant vi precis gått
igenom!

# Vecka 13, torsdag 29/3 - JDBC, SQLite3, Skiktad arkitektur

## Mål för dagen

- Alla har ***i förväg*** sett filmerna om JDBC mm
- Alla vet vad JDBC är och kan använda SQLite3 från Java
- Alla kan skapa databas från dump-fil SQLite3

## Tema

- JDBC
- Tiered architecture (no JDBC in servlet, use Java interfaces)
- Servlet reading from DB

## Tider för dagen

- 09:00 Lektion: JDBC
  - Slides
    [L10_Accessing_databases_from_application.pdf](\_Media_L10_Accessing_databases_from_application.pdf.md)
    (17 sidor)
  - Övningar:
    [Exercise\_-\_Introduction_to_JDBC](JavaDB_Exercise\_-\_Introduction_to_JDBC.md)
- 10:00 Lektion: Introduktion till skiktad arkitektur (tiers - using an
  interface and a factory)
  - Slides:
    [Introduction_to_Layers.pdf](\_Media_Introduction_to_Layers.pdf.md)
    (29 sidor) - Wiki-sida:
    [Introduction_to_layered_architectures](JavaDB_Introduction_to_layered_architectures.md)
  - Läraren går igenom lite kodexempel: [layers/tiers
    (github)](https://github.com/progund/javadb/tree/master/introduction-to-layers/presentation-sources)
  - Övningar:
    [Exercises\_-\_Introduction_to_layered_architectures](JavaDB_Exercises\_-\_Introduction_to_layered_architectures.md)
- 11:00 Introduktion till SQLite3 samt Övningar SQLite3, JDBC
  - Slides:
    [L03_Getting_started_with_sqlite3.pdf](\_Media_L03_Getting_started_with_sqlite3.pdf.md)
    (13 sidor) - Wiki-sida:
    [Exercise\_-\_Getting_started_with_SQLite](Database_Exercise\_-\_Getting_started_with_SQLite.md)

## Läxa

- Skapa en enkel databas i SQLite3 och få er servlet att läsa från den
  och skriva resultat som text eller html
  - Titta igen på Exemplet från SubstituteScheduleServlet:en från
    tidigare i kursen
  - Använd skiktad arkitektur - JDBC är förbjudet i servleten - använd
    hjälpklasser och dölj att det är en databas (se exemplen från dagens
    föreläsningar)
  - Ni måste lägga sqlite.jar (eller vad den heter hos er) i
    www/WEB-INF/lib/ för att servleten ska hitta sqlite.jar och
    JDBC-grejerna
- Läs sidan
  [Creating_JSON_from_Java](Java-Web_Creating_JSON_from_Java.md) och
  se filmerna:
  - [Java - Creating with org.json](https://vimeo.com/channels/1333868)
    (fler filmer i en kanal)
- Läs sidan
  [Creating_XML_from_Java](Java-Web_Creating_XML_from_Java.md) och se
  filmerna:
  - [Java - Generera XML (Swedish)](https://vimeo.com/channels/1190785)
    (fler filmer i en kanal)
- Repetera filmen [Servlet serving XML or CSV or
  JSON](https://vimeo.com/channels/1193540) (OBS! Ni kommer använda
  annan JSON-syntax än i filmen!)

# Vecka 14, tisdag 3/4 JDBC i skiktad arkitektur, skapa JSON, Skapa XML

## Mål för dagen

- Alla kan använda JDBC från servlet med skiktad arkitektur,
- alla kan skapa JSON med org.json
- alla kan skapa XML från Java

## Tema

*Skapa en servlet som använder skiktad arkitektur och jdbc, svarar med
HTML, Skapa JSON, Skapa XML från Java*

## Tider för dagen

- 09:00 Övning/workshop - servlet som använder JDBC (en enkel övning med
  enkel databas)
  - Wikisida för workshopen: [Workshop Lab3 - Servlet with
    JDBC](Workshop_Lab3\_-\_Servlet_with_JDBC.md)
    - Part-1 kan vi hoppa över, det är en Hello world-servlet!
- 10:00 Lektion: Creating JSON from Java
  - Slide:
    [Org.json\_-\_creating.pdf](\_Media_Org.json\_-\_creating.pdf.md) -
    Wiki-page:
    [Creating_JSON_from_Java](Java-Web_Creating_JSON_from_Java.md)
  - Source code:
    [github.com/progund/java-web/tree/master/java-json/org.json/creating](https://github.com/progund/java-web/tree/master/java-json/org.json/creating)
  - Om tid finns: även slide:
    [Small_json_create_example.pdf](\_Media_Small_json_create_example.pdf.md)
  - [Exercise\_-\_Creating_JSON_from_Java](Java-Web_Exercise\_-\_Creating_JSON_from_Java.md)
    OBS! Fokus på org.json - skit i javax.json.
- 11:00 Lektion: Creating XML from Java:
  - Slide:
    [Generating_XML_from_Java.pdf](\_Media_Generating_XML_from_Java.pdf.md)
  - [Exercises\_-\_Creating_XML_from_Java](Java-Web_Exercises\_-\_Creating_XML_from_Java.md)

Om ni inte hinner klart övningarna - gör dem i läxa och skriv upp
eventuella frågor!

## Läxa

- Se till att ni är ikapp med tidigare läxor och övningsuppgifter
  **viktigt!**
- Se till att ni gjort särskilt alla övningar om "creating JSON" och
  "creating XML" då ni ska lägga till sådan funktionalitet i er labb i
  nästa vecka om ni inte hann under dagen!
  - [Exercise\_-\_Creating_JSON_from_Java](Java-Web_Exercise\_-\_Creating_JSON_from_Java.md)
    OBS! Fokus på org.json - skit i javax.json.
  - [Exercises\_-\_Creating_XML_from_Java](Java-Web_Exercises\_-\_Creating_XML_from_Java.md)
- Läs kapitlen:
  - [Labbsidan om
    SubstituteTeacherScheduler](Assignment_SubstituteTeacherScheduler.md)
  - Skriv ned frågor om det är något i labbsidan ni inte förstår, så ni
    är förberedda inför nästa lektion då vi går igenom labben

# Vecka 14, torsdag 5/4 Labben - Databasen och Servleten

## Mål för dagen

- Alla har förstått vad labben går ut på
- Ni ska vara ett steg närmare att ha löst
  [labben](Assignment_SubstituteTeacherScheduler.md).

## Tema

Gör om LABB-servleten så den

- läser data från databasen och
- skapar JSON (samt svarar med application/json) som content-type

## Tider för dagen

- 09:00 Labbens databas gås igenom - Tabellernas schema, exempel-SELECT
  för alla lärare visst daturm!
- 10:00 Labbens Webb API gås igenom - GET-parametrar och exempel-svar i
  JSON och XML - Webb-api är alltså svar på frågan "Hur hämtar jag viss
  data och hur ser svaret i så fall ut?"
  - Läraren visar igen koden från detta exempel:
    [github.com/progund/web-misc/tree/master/nahid-sysint](https://github.com/progund/web-misc/tree/master/nahid-sysint)
    och förklarar anropen och vad de betyder
  - Vi gör del 2 av denna presentation: [Manus: Walk-through - Schedule
    system for substitute
    teachers](\_Media_Walk-through\_-\_Schedule_system_for_substitute_teachers.pdf.md)
    (*OBS! Modellen här är **en enkel Assignment-klass***)
  - En strategi för er servlet tas fram
  - Ex: Följande typer av frågor till web api:et (servleten) finns:
    - alla schemapunkter (assignments) för alla lärare
    - alla schemapunkter (assignments) för en viss lärare
    - alla schemapunkter (assignments) för en viss tid
    - alla schemapunkter (assignments) för en viss lärare en viss tid
  - Skapa metoder för ovanstående fyra typer av frågor, och motsvarande
    SQL - metoderna kan anropas från doGet eller i en hjälpklass

OBS! Exemplelt använder ***en enkel klass*** Assignment som har tre
String: teacher, date, school, men ni ska använda modellen från
[Creating JSON with
org.json-exemplet](https://github.com/progund/java-web/tree/master/java-json/org.json/creating)
med flera klasser: `Schedule`, `School` och `Substitute`! Se labbsidan,
task 3, för instruktioner!

Om ni har gjort task 1 och 2 i labben, så har ni skrivit den enklare
klassen `Assignment`, precis som i exemplet vi gått igenom. Men nu ska
ni alltså ändra till att skriva tre klasser i stället enligt ovan! Detta
gör ni i task 3. I task 4 skriver ni metoder för att hämta data från
databasen - de fyra metoderna. Se nedan i checklist!

- 11:00 Handledning

## Checklista för hur ni ligger till med labben!

Efter idag, ska ni vara klara med tasks 1-4. Det betyder att ert system
nu har:

- Koll på format-parametern och bryr sig om JSON-formatet
- Pratar med databasen och kan skapa en lista av Assignment som ni
  skrivit om (refactored)
  - En Assignment i nya versionen innehåller en Substitute-referens, en
    String med datum och en School-referens
- Databasklassen `Assignments` är ansvarig för fyra metoder:
  - all() - returnerar en `List`<Assignment> med alla Assignment för
    alla lärare
  - forTeacher() - returnerar en `List`<Assignment> med alla Assignment
    för en viss lärare
  - at() - returnerar en `List`<Assignment> med alla Assignment för alla
    lärare, ett visst datum
  - forTeacherAt() - returnerar en `List`<Assignment> med alla
    Assignment för en viss lärare, ett visst datum

Se labbsidan för instruktioner för hur ni ska lösa task 1 - 4! Hinner ni
inte under dagen, är det läxa att hinna med task 1-4!

## Läxa

- Ni ska ha en fungerade Databas-JSON-kedja i er Servlet till nästa gång
- Repetera Creating XML (wiki, slide och filmerna från tidigare i
  schemat)

## Om API:et och de anrop/queries som er servlet skall svara på

- Inga parametrar - Alla Assignments skall ges som svar
- `format` - värdet skall kunna vara `json` eller `xml` (bara json skall
  funka än så länge)
- `day` - om endast denna parameter anges, skall alla lärares
  assignments den dagen listas
- `substitute_id` - om endast denna parameter anges, skall denna
  vikaries assignments listas
- `substitute_id` i kombination med `day` - denna vikaries assignment
  denna dag listas

# Vecka 15, torsdag 12/4

## Mål för dagen

- Alla har stöd för XML och JDBC (databas) i sin labb-servlet
- Alla vet vad en Factory är och vad den är till för

## Tema

Gör om servleten så den läser data från databasen och skapar XML, svarar
med application/xml. Till detta kan vi använda en så kallad Factory.

## Tider för dagen

- 09.00 Föreläsning Slide: [Dynamically choosing output
  format.pdf](\_Media_Choosing_output_format.pdf.md) (OBS: 32 sidor -
  lång lektion)
  - Wikisida:
    [Java-Web:Using_a_factory_for_creating_XML_or_JSON](Java-Web_Using_a_factory_for_creating_XML_or_JSON.md)
  - Vi repeterar
    [Java-Web:Servlet_serving_XML_or_JSON](Java-Web_Servlet_serving_XML_or_JSON.md)
  - Slide:
    [Servlet_serving_XML_or_JSON.pdf](\_Media_Servlet_serving_XML_or_JSON.pdf.md)
- 10:00
  [Java-Web:Exercises\_-\_Using_a_factory_for_creating_XML_or_JSON](Java-Web_Exercises\_-\_Using_a_factory_for_creating_XML_or_JSON.md)
  - [Java-Web:Exercises\_-\_Servlet_serving_XML_or_JSON](Java-Web_Exercises\_-\_Servlet_serving_XML_or_JSON.md)
- 11:00 Handledning - skapa servleten som ska läsa från databasen och
  skapa XML som svar på:
  - substitute_id och eventuellt också day från GET-parametrarna
  - Testa denna servlet från browser, lwp-request, wget osv"

## Tips för er Servlet i labben

Om ni tycker det är för krångligt att göra som i föreläsningen, är det
helt OK om er Factory är lite "dummare" och har en `switch - case` eller
till och med IF-sats i factoryn och "hårdkodar" vilken klass som skall
returneras. Pseudo-kod:

``` Java
// format factory...
public static Formatter getFormatter(String format) {
  // if format is "xml" 
  //   return new XmlFormatter()
  // else if format is "json"
  //   return new JsonFormatter()
  // end if
}
```

Men om ni vill använda dynamisk laddning, så är det också cool. Ni kan
initialisera laddningen från servletens init()-metod och ni kan läsa
från web.xml där (web.xml kan ha element som sätter namn på klasserna
för XmlFormatter och JsonFormatter. Se [denna
servlet](https://github.com/progund/exposing-data-lab-server/blob/master/webroot/WEB-INF/classes/servlets/SystemetWebAPI.java)
för ett liknande exempel:

``` Java
// init() i servleten läser värde från web.xml första gången servleten körs och sätter värdet i System.properties:

  @Override
  public void init() throws ServletException {
    System.setProperty("ProductLine", getServletContext().getInitParameter("ProductLine"));
  }
```

I [web.xml för servleten exemplet kommer
från](https://github.com/progund/exposing-data-lab-server/blob/master/webroot/WEB-INF/web.xml)
står följande:

``` XML
  <context-param>
    <param-name>ProductLine</param-name>
    <param-value>Fake</param-value>
    <!-- <param-value>DB</param-value> -->
  </context-param>
  <servlet>
    <servlet-name>api</servlet-name>
    <servlet-class>servlets.SystemetWebAPI</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>api</servlet-name>
    <url-pattern>/search/*</url-pattern>
  </servlet-mapping>
```

Så en servlet kan läsa en "context-param" från web.xml och lagra i
system.properties. Factoryn kan sedan läsa med
`System.getProperty("namn-på-property")`

Men det är lite överkurs och som sagt är en if-sats eller switch-case
helt OK!

## Checklista för hur ni ligger till med labben

Ni borde nu kunna börja med

- [Task_5.\_Implement_the_JSON_formatter](Assignment_SubstituteTeacherScheduler.md#Task_5.\_Implement_the_JSON_formatter)
- [Task_6.\_Some_hints_for_implementing_the_XML_formatter](Assignment_SubstituteTeacherScheduler.md#Task_6.\_Some_hints_for_implementing_the_XML_formatter)

## Läxa

Inför nästa lektion ska ni förbereda er på att "parse:a" (JSON) Läs:

- [Introduction_to_JSON](Java-Web_Introduction_to_JSON.md) (fokusera
  på filmen och PDF om org.json-versionen!

Se filmerna, särskilt de om org.json-versionen av parsning:

- [Java - Parsing with org.json (Full
  playlist)](https://vimeo.com/couchmode/channels/1333865/sort:preset/250121863)

# Vecka 16, torsdag 19/4

## Mål för dagen

Alla kan använda org.json för att parsea JSON från ett Java-program

## Tema

Att från Java konsumera JSON (parse JSON to Java-objects)

## Tider för dagen

- 09:00 Parsing JSON from Java (föreläsning):
  [:Media:Parsing_JSON_from_Java.pdf](\_Media_Parsing_JSON_from_Java.pdf.md)
  (18 sidor)
  - [Parsing JSON using org.json
    (pdf)](\_Media_Org.json\_-\_parsing.pdf.md) (37 sidor)
  - Wiki-sida (med fler filmer och PDF:er för den som vill lära sig
    mer):
    [Java-Web:Introduction_to_JSON](Java-Web_Introduction_to_JSON.md)
- 10:00 Övningar och handledning
  [Java-Web:Exercises\_-\_Introduction_to_JSON](Java-Web_Exercises\_-\_Introduction_to_JSON.md)
  (fokusera på övningarna med org.json)
- 11:00 Handledning labb och övningar

## Övrigt material

Om tid finns, här är en föreläsning om parsning med enbart org.json:

- [:Media:Org.json\_-\_parsing.pdf](\_Media_Org.json\_-\_parsing.pdf.md)

Källkod:

- <https://github.com/progund/java-web/blob/master/java-json/exercises/suggested-solutions/OrgJsonMain.java>

Org.json JAR-file:

- <https://search.maven.org/remotecontent?filepath=org/json/json/20171018/json-20171018.jar>

## Läxa

- [Exercise\_-\_Introduction_to_JSON](Java-Web_Exercises\_-\_Introduction_to_JSON.md#Task_4\_-\_Part_2\_-\_org.json\_-\_Create_a_small_parser_using_the_org.json_API)
- Förbered er inför nästa veckas workshop genom att läsa här:
- [Workshop Punk API - Fetching JSON and Parsing
  JSON](Workshop_Punk_API\_-\_Fetching_JSON_and_Parsing_JSON.md)

# Vecka 17, torsdag 26/4 - Fetching JSON from Java

## Mål för dagen

Alla har skrivit en klient som pratar med deras servlet

## Tema

Skapa kommandorads- (text-based)Java-applikation som konsumerar JSON
över HTTP

## Tider för dagen

- 09:00 [Workshop Punk API - Fetching JSON and Parsing
  JSON](Workshop_Punk_API\_-\_Fetching_JSON_and_Parsing_JSON.md)
- 10:00 forts.
- 11:00 om det behövs, fortsätter workshopen, annars skriver ni en
  kommandoradsapplikation som hämtar JSON från er labb-servlet och
  presenterar olika scheman på standard out.

## Checklista för labben

Den klient ni skriver idag ska hämta JSON från er labb-servlet. Det gör
att ni kan testa och felsöka er labb med hjälp av det ni skriver idag.
Ni får också förståelse för vad er labb-servlet är till för, dvs att
erbjuda ett sätt att hämta ut viss data och skicka det i JSON.

Om någon vecka så ska vi göra samma sak med XML, dvs skriva en klient
som hämtar XML från er servlet. När den är klar, så kan ni verifiera att
er Servlet fungerar som den ska.

En annan fördel med att ni skriver applikationen idag som hämtar JSON,
är att ni ska med Henrik i slutet av kursen skriva en Android-app som
gör samma sak - pratar med er Servlet och hämtar data som JSON. Detta
blir alltså en bra förberedelse för Android-workshoparna.

## Läxa

- Om ni inte han klart att skriva en egen applikation som pratar med er
  labb-serlvet, så blir det läxa att skriva en sådan till nästa vecka

Nästa vecka ska vi lära oss att "parsea" XML, så läs:

- [Java-Web:Introduction_to_XML](Java-Web_Introduction_to_XML.md)

Se följande filmer (särskilt filmerna om att parsea XML i Java):

- [Java - Introduktion till XML (och parsning av xml - full
  playlist)](https://vimeo.com/couchmode/channels/1188501/sort:preset/199675092)

# Vecka 18, torsdag 3/5

## Mål för dagen

## Tema

## Tider för dagen

- 09:00
  [:Media:Parsing_XML_From_Java.pdf](\_Media_Parsing_XML_From_Java.pdf.md)
  - Wiki-sida:
    [Java-Web:Introduction_to_XML](Java-Web_Introduction_to_XML.md)
- 10:00 Handledning av övningar:
  [Java-Web:Exercises\_-\_Introduction_to_XML](Java-Web_Exercises\_-\_Introduction_to_XML.md)
- 11:00 Handledning av övningar och laborationen

## Läxa

Skriv en lista på saker ni behöver repetition på eller hjälp med för att
klara labben. Nästa vecka kör vi repetition och handledning eller
eventuellt om ni har något önskemål på annat.

# Vecka 19, tisdag 8/5

## Mål för dagen

Alla har skrivit en kommandoradsapplikation som hämtar XML från
labb-serlveten och skriver ut schemainformation på Standard Out.

Alla har installerat Android Studio inför nästa vecka.

## Tema

Vi skriver en applikation som hämtar XML från er labbservlet och
presenterar informationen som text på standard out.

De som är klara i tid kan förbereda nästa vecka genom att [installera
Android Studio](Android_Setting_up_your_development_environment.md).

## Tider för dagen

- 09:00
  - Alternativ 1: Vi skriver en kommandoradsapplikation som hämtar XML
    från er servlet och parsear detta till text
  - Alternativ 2: Vi skriver en webb-front-end med JavaScript och grejer
    som hämtar JSON från er servlet -
    [Web-Frontend:SubstituteTeacherScheduler](Web-Frontend_SubstituteTeacherScheduler.md)
- 10:00 [installera Android
  Studio](Android_Setting_up_your_development_environment.md) och kolla
  att det fungerar inför nästa vecka
- 11:00 Handledning eller installera Android Studio enligt ovan

## Tips om ni väljer [Web-Frontend:SubstituteTeacherScheduler](Web-Frontend_SubstituteTeacherScheduler.md)

Lägg HTML-filen i er Servlets webroot-katalog och besök sidan i er
browser på <http://localhost:8080> - annars är risken stor att er
browser klagar på cross-site-scripting och säkerhetsproblem. En webbsida
som kommer från samma server som JSON-anropet ligger på anses däremot
säkert.

## Läxa

- Alla ska ha installerat och testat att Android Studio fungerar till
  nästa vecka då Henrik kommer och kör lite Android

# Vecka 20, torsdag 17/5

The coming two sessions we will be focusing on the workshop:
[Substitute Teacher Scheduler
Android](Workshop_SubstituteTeacherSchedulerAndroid.md).

## Förberedelser

Installera Android Studio. Nu!!!!

We're going to use the following [Design
Patterns](Design_patterns\_-\_introduction.md) in this workshop. To be
prepared get familiar with them by reading the linked pages:

- [Observer](Design_patterns\_-\_Observer.md)
- [Singletone](Design_patterns\_-\_Singleton.md)
- [Builder](Design_patterns\_-\_Builder.md)

The following (non newbie) concepts will be used, so get prepared by
reading the pages below:

- [Streams and Lambda](Java_Language\_-\_Streams_and_Lambdas.md) - you
  can skip Streams for now

The following pages are a good read to get prepared:

- [Java-Web:Introduction to JSON](Java-Web_Introduction_to_JSON.md)

The following Android pages are a good read to get prepared:

- [Android:Introduction](Android_Introduction.md)
- [Android:Setting up your development
  environment](Android_Setting_up_your_development_environment.md)
- [Android basics](Android_basics.md)

## Mål för dagen

- förstått grunderna i Android
- skrivit en första app

## Tema

Introduktion till Android

## Tider för dagen

- 09:00 Android basics, Looking at the server's data using various
  clients
- 10:00 Design the UI of the app, faking server data, present the faked
  data
- 11:00 -""-

## Läxa

# Vecka 21, torsdag 24/5

## Förberedelser

## Mål för dagen

- Lägga till kod för att häma data över nätverk
- Tolka JSON

## Tema

- Ha förstått och använt nätverksprogrammering i Android med hjälp av
  Volley

## Tider för dagen

- 09:00 Fetch assignments for real
- 10:00 -""-
- 11:00 -""-

## Läxa

Läxa: "Skicka in er kod: Servlet med JDBC som svarar med XML eller JSON
Klient (kommandoradsbaserad) som läser XML och en som läser JSON (eller
samma som kan båda) Dokumentation över projektet" Planera in tid för
rättning!
