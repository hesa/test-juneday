## Kurserna Klientprogrammering och Systemintegration

### Klientprogrammering

Från YRGOs kursplan.

#### Innehåll

Kursen behandlar mjukvaruutveckling av klienter som konsumerar
Webbtjänster i ex vis REST.

#### Mål

Efter genomgången kurs skall den studerande kunna:

- Arbeta med strukturerad programmering för att göra koden överblickbar
  och hanterlig
- Kommunicera med ämnesrelaterad terminologi
- Beskriva tekniska skillnader mellan olika gränssnitt
- Utveckla komplexa Windowsapplikationer
- Planera struktur, funktioner och gränssnittsdesign
- Förstå begreppen interaktionsmodell, människa‐dator‐interaktion
- Hantera händelser
- Felsöka och lösa problem
- Anpassa applikationsutveckling för olika plattformar
- Skriva säker kod med avseende på
  - Indatakontroll
  - URL‐kontroll
  - Datatypskontroll och Datumkontroll

### Systemintegration

Från YRGOs kursplan.

#### Innehåll

Integration mellan olika delar av ett IT-system är en allt viktigare
kompetens för en utvecklare. Det är viktigt att förstå hur kommunikation
maskin till maskin går till och vilka format som krävs för att det skall
fungera. Den dominerande databäraren för maskin till maskinintegration
är för närvarande xml. Import och export av data från och till tredje
part via xml som databärare är centralt för kursen. Detta gäller både
utifrån ett tekniskt och organisatoriskt perspektiv.

#### Mål

Kursen innehåller två huvudmoment dels hur man hanterar den sändande
parten och dels hur man hanterar den mottagande. Efter genomgången kurs
skall den studerande ha kunskaper om hur man på den sändande sidan:

- skapar xmldokument
- postar till ett transportlager ex vis folder, email eller kö
- På mottagande sida:
- tar emot, packar upp, verifierar dokumentet mot ett schema
- felhantering, importhantering

## Vårt upplägg

Vi kommer slå ihop klientprogrammering och systemintegration genom att
under terminen genomföra en längre laboration med en Servlet-baserad
tjänst som hämtar data från en databas och erbjuder klienter XML, JSON
eller CSV med den data som begärs och hämtas från databasen. En
Android-klient hämtar data och presenterar i ett Android-gränssnitt för
användaren.

I laborationen lär vi oss att utveckla och testa vår kod genom att
använda bash och kommandoradsverktyg för att testa såväl server som
klient.

All Java-utveckling (fristående applikationer och serversidan) sker med
en editor och kompilering i terminal. Eleverna får välja att använda en
IDE om de föredrar det men lärarna använder, lär ut och handleder "ren"
utveckling med editor och kompilering via terminal. För Android-delen
används Android studio.

## Moment och tekniker som tas upp i kurserna

- Skal (bash)
- Skalprogrammering
- Nätverksprogram och -verktyg
- Servlet-teknik
- JSON
- XML
- Vissa designmönster tas upp översiktligt (t ex Builder, Singleton och
  version av Factory)
- JDBC
- Android
- Trådar (översiktligt)
- Nätverksprogrammering (kortare laboration med Chat - client/server)
- Skiktad (egetnligen: lagrad) arkitektur (översiktligt)
- Class loading (översiktligt)

## Extragrejer

Vi vill få in förslag i hopp om att kunna följa upp dessa. Kolla
följande länk:
[Yrgo2017](https://docs.google.com/document/d/14-PfUtruNGQpScl68khAW-0qPU-37m5hX6BvI3uBvNE/edit?usp=sharing)

Peta in dina önskemål (gärna med motivation) direkt i dokumentet!!!

## "Kapitel" i Wiki-böckerna att läsa

### Kapitel (under utveckling)

| Kapitel | Antal sidor (vid utskrift) | Artefakter | Lecture date |
|----|----|----|----|
| [Bash-Installation](Bash_Bash-Installation.md) | X pages | (Text Done!, Slides N/A, Videos (1 English, 2 Swedish) Done!, Exercises N/A) | 2017-01-18 |
| [Bash-introduction](Bash_Bash-introduction.md) | X pages | (Text Done!, Slides N/A, Videos (2 English, 1 Swedish )Done!, 6 Exercises Done!) | 2017-01-18 |
| [Bash - Files and Folders](Bash\_-\_Files_and_Folders.md) | 5 pages | (Text Done!, Slides Done!, Videos Done!, Exercises Done!) | 2017-01-25 |
| [Bash-structure](Bash_Bash-structure.md) | 7 pages | (Text Done!, Slides N/A, Live coding Videos (1 English, 1 Swedish) Done!, 3 Exercises Done!) | 2017-01-25 |
| [Bash-Standard streams](Bash_Bash-Standard_streams.md) | 10 pages | (Text Done!, Slides Done!, Videos 2+5 Swedish Done!) | 2017-01-25 |
| [Scripts - Introduction](MoreBash_Scripts\_-\_Introduction.md) | X pages | (Text Done!, Slides Done!, Videos Done!, Exercises Done!) | 2017-02-01 |
| [Exercises - Scripts - Introduction](MoreBash_Exercises\_-\_Scripts\_-\_Introduction.md) | 4 pages | (5 Exercises done) | 2017-02-01 |
| [Control flow](MoreBash_Control_flow.md) | 4 pages | (Text Done!, Slides Done!, Videos Done!) | 2017-02-01 |
| [Exercises - Control flow](MoreBash_Exercises\_-\_Control_flow.md) | 11 pages | (15 Exercises done) | 2017-02-01 |
| [Output and return](MoreBash_Output_and_return.md) | X pages | (Text Done!, Slides Done!, Videos Done!) | 2017-02-01 |
| [Exercises Output and return](MoreBash_Exercises\_-\_Output_and_return.md) | 4 pages | (6 Exercises done) | 2017-02-01 |
| [Network Tools](MoreBash_Network_Tools.md) | X pages | (Text Done!, Slides Done!, Videos Done!) | 2017-02-08 |
| [Exercises - Network Tools](MoreBash_Exercises\_-\_Network_Tools.md) | 12 pages | (32 Exercises Done!) | 2017-02-08 |
| [Scraping data from the web](Database_Scraping_data_from_the_web.md) | X pages | (Text Done!, Slides Done!, Videos Done! (4 Swedish)) | 2017-02-08 |
| [Exercise - Scraping data from the web (tv.nu)](Database_Exercise\_-\_Scraping_data_from_the_web.md) | 12 pages | (12 Exercises Done!) | 2017-02-08 |
| [Introduction to XML](Java-Web_Introduction_to_XML.md) | X pages | (Text Done!, 2 Slides Done!, 3 Videos Done!) | 2017-02-08 |
| [Exercises - Introduction to XML](Java-Web_Exercises\_-\_Introduction_to_XML.md) | 7 pages | (7 Exercises Done!) | 2017-02-08 |
| [Introduction to JSON](Java-Web_Introduction_to_JSON.md) | X pages | (Text Done!, 2 Slides Done!, 5 Videos Done!) | 2017-02-08 |
| [Exercises - Introduction to JSON](Java-Web_Exercises\_-\_Introduction_to_JSON.md) | 11 pages | (6 Exercises) | 2017-02-08 |
| [Introduction to layered architectures](JavaDB_Introduction_to_layered_architectures.md) | X pages | (Text Done!, Slides Done!, Videos Done! (1 videolecture in 6 parts, Swedish), links Done!) | 2017-02-22 |
| [Exercises - Introduction to layered architectures](JavaDB_Exercises\_-\_Introduction_to_layered_architectures.md) | 9 pages | (6 Exercises Done!) | 2017-02-22 |
| [Database:Getting started with SQLite](Database_Getting_started_with_SQLite.md) | X pages | (Text Done!, Slides Done!, 2 Swe Videos Done!) | 2017-02-22 |
| [Exercise - Database:Getting started with SQLite](Database_Exercise\_-\_Getting_started_with_SQLite.md) | X pages | (Exercises Done!) | 2017-02-22 |
| [Introduction to Winstone](Java-Web_Introduction_to_Winstone.md) | X pages | (Text Done!, Slides Done! (Eng), Videos Done!) | 2017-02-22 |
| [Exercise - Introduction to Winstone](Java-Web_Exercise\_-\_Introduction_to_Winstone.md) | 10 pages | (6 Exercises Done!) | 2017-02-22 |
| [Introduction to JDBC](JavaDB_Introduction_to_JDBC.md) | X pages | (Text Done!, Slides Done!, Swedish Videos Done!) | 2017-03-01 |
| [Exercise - Introduction to JDBC](JavaDB_Exercise\_-\_Introduction_to_JDBC.md) | 8 pages | (8 Exercises Done!) | 2017-03-01 |
| [Creating XML from Java](Java-Web_Creating_XML_from_Java.md) | X pages | (Text Short..., Slides Done!, Videos Done!) | 2017-03-01 |
| [Exercises - Creating XML from Java](Java-Web_Exercises\_-\_Creating_XML_from_Java.md) | 8 pages | (6 Exercises Done!) | 2017-03-01 |
| [Creating JSON from Java](Java-Web_Creating_JSON_from_Java.md) | X pages | (Text Done!, Slides Done!, Videos Done!) | 2017-03-01 |
| [Exercise - Creating JSON from Java](Java-Web_Exercise\_-\_Creating_JSON_from_Java.md) | 7 pages | (5 Exercises Done!) | 2017-03-01 |
| [Using a factory for creating XML or JSON](Java-Web_Using_a_factory_for_creating_XML_or_JSON.md) | X pages | (Text Done!, Slides Done!, Videos Done!) | 2017-03-08 |
| [Exercise - Using a factory for creating XML or JSON](Java-Web_Exercises\_-\_Using_a_factory_for_creating_XML_or_JSON.md) (may be removed) | 5 pages | (Exercises Done!) | 2017-03-08 |
| [Servlet serving XML or JSON](Java-Web_Servlet_serving_XML_or_JSON.md) | X pages | (Text **TODO**, Slides Done!, Videos Done!, Links **TODO**) | 2017-03-08 |
| [Exercise - Servlet serving XML or JSON](Java-Web_Exercises\_-\_Servlet_serving_XML_or_JSON.md) | X pages | (Exercises Done! (very simple exercise) | 2017-03-08 |
| [Android:Introduction](Android_Introduction.md) | X pages | (Text: Done, Videos: Done) | 2017-03-15 |
| [Android:Setting up your development environment](Android_Setting_up_your_development_environment.md) | X pages | (Exercises **TODO**) | 2017-03-15 |
| [Android basics](Android_basics.md) | X pages | (Text: Done!, Slides: Done!, Videos: Done) | 2017-03-15 |
| [Exercises on Android Basics](Android_Exercises_Android_basics.md) | X pages | (Exercises: Done, Solutions: Done) | 2017-03-15 |
| [Resources](Android_Resources.md) | X pages | (Text **short**, Slides Done! (11 pages), Videos Done!) | 2017-03-15?????? |
| [Declare - Typing variables](MoreBash_Declare\_-\_Typing_variables.md) | X pages | (Text (short), Slides Done!, Videos done) | 2017-04-26 |
| [Exercises - Declare - Typing variables](MoreBash_Exercises\_-\_Declare\_-\_Typing_variables.md) | X pages | (Exercises **TODO**) | 2017-04-26 |
| [Bash Functions - Introduction](MoreBash_Functions\_-\_Introduction.md) | X pages | (Text (short), Slides Done!, Videos done!) | 2017-04-26 |
| [Exercises - Bash Functions - Introduction](MoreBash_Exercises\_-\_Functions\_-\_Introduction.md) | X pages | (Exercises **TODO**) | 2017-04-26 |
| [Servlet - HTTP response codes](Java-Web_Servlet\_-\_HTTP_response_codes.md) | X pages | (Text **TODO**, Slides Done!, Videos done!, Links: Started) | 2017-05-03 |
| [Exercise - Servlet - HTTP response codes](Java-Web_Exercises\_-\_Servlet\_-\_HTTP_response_codes.md) | X pages | (Exercises **Done!**) | 2017-05-03 |
| [RequestDispatch](Java-Web_RequestDispatch.md) | X pages | (Text **TODO**, Slides Done!, Videos **TODO**) | 2017-05-03 |
| [Exercise - RequestDispatch](Java-Web_Exercises\_-\_RequestDispatch.md) | X pages | (Exercises **Done!**) | 2017-05-03 |
| [TODO](TODO.md) | X pages | (Text, Slides, Videos, Exercises) | date |

# Preliminär planering och schema

## 2017-01-18 - Kursintroduktion och installation av Cygwin

### Filmer att se innan denna dag

- [Bash installation chapter](Chapter_Bash-Installation.md)
- [Bash introduction chapter](Chapter_Bash-introduction.md)

### Förmiddag

- Presentation av alla (lärare och elever) i kursen
- Introduktion till kursen
- [Bash installation chapter](Chapter_Bash-Installation.md) (45m)
  - Install [Cygwin](Cygwin.md) if you are running Windows - if you
    are running GNU/Linux or Mac OS, you don't need this!
  - Install packages in [Cygwin](Cygwin.md) or if you are running
    GNU/Linux or Mac OS on your computer:
    - bc
    - sqlite3
    - perl-libwww-perl
    - zip
    - unzip
    - tree
    - telnet
    - nc (netcat)
    - wget
    - w3m
    - curl
    - tar, gz
    - cal
- Install an [editor](editor.md) - e.g.
  [Atom](Editor.md#Atom_editor)
- Make sure Java is on the PATH - try `java -version` and
  `javac -version`

### Eftermiddag

- [Bash introduction chapter](Chapter_Bash-introduction.md) (45min)
- Läs [Why not an IDE](Why_not_IDE.md). Diskussion efter genomläsning.
- Läs [Java](Java.md). Diskussion efter genomläsning.
- Diskussion om önskemål på kursinnehåll.

## 2017-01-25

### Filmer att se innan denna dag

- [Bash - Files and Folders](Bash\_-\_Files_and_Folders.md)
- [Bash structure - keep your files in order](Bash_Bash-structure.md)
- [Bash - Standard streams](Bash_Bash-Standard_streams.md)

### Förmiddag

- [Bash - Files and Folders](Bash\_-\_Files_and_Folders.md) (45 min)
  (inc. exercises)
- [Bash structure - keep your files in order](Bash_Bash-structure.md)
  (inc. exercises)
- [Bash - Standard streams](Bash_Bash-Standard_streams.md) (45 min)
  (inc. exercises)

### Eftermiddag

- [Bash - Standard streams](Bash_Bash-Standard_streams.md) (45 min)
  (inc. exercises)

## 2017-02-01

### Filmer att se innan denna dag

- [More bash - Introduction to
  Scripts](MoreBash_Scripts\_-\_Introduction.md)
- [Control flow](MoreBash_Control_flow.md)

### Förmiddag

- [More bash - Introduction to
  Scripts](MoreBash_Scripts\_-\_Introduction.md)
  - [Exercises - Introduction to
    Scripts](MoreBash_Exercises\_-\_Scripts\_-\_Introduction.md)

### Eftermiddag

- [Control flow](MoreBash_Control_flow.md)

## 2017-02-08

Kommentar: tuff dag `;-)`

### Filmer att se innan denna dag

Filmer länkas från följande kapitel

- [Scripts - Network Tools](MoreBash_Scripts\_-\_Network_Tools.md)
- [Scraping data from the web](Database_Scraping_data_from_the_web.md)
- [Introduction to XML](Java-Web_Introduction_to_XML.md)
- [Introduction to JSON](Java-Web_Introduction_to_JSON.md)

### Förmiddag

- 09.00 - 09.30 [Scripts - Network
  Tools](MoreBash_Scripts\_-\_Network_Tools.md)
- 09.30 - 10.00 [Exercises - Scripts - Network
  Tools](MoreBash_Exercises\_-\_Scripts\_-\_Network_Tools.md)
- 10.15 - 11.00 Bash (and databases) - [Scraping data from the
  web](Database_Scraping_data_from_the_web.md)
- 11.15 - 12.00 Övningar - [Exercise - Scraping data from the
  web](Database_Exercise\_-\_Scraping_data_from_the_web.md)

### Eftermiddag

- 13.00 - 13.30 [Introduction to XML](Java-Web_Introduction_to_XML.md)
- 13.30 - 14.00 Övningar [Exercises - Introduction to
  XML](Java-Web_Exercises\_-\_Introduction_to_XML.md)
- 14.15 - 15.00 [Introduction to
  JSON](Java-Web_Introduction_to_JSON.md)
- 15.15 - 16.00 Övningar [Exercises - Introduction to
  JSON](Java-Web_Exercises\_-\_Introduction_to_JSON.md)

## 2017-02-15

**Sportlov** Lärarna kommer inte vara på plats denna vecka. I stället
får ni i uppgift att säkerställa att ni är "ikapp".

Se till att ni har:

- Sett alla filmer från alla tidigare kapitel
  - [Bash - filer och kataloger](https://vimeo.com/199628779)
  - [Order and creating files (eng)](https://vimeo.com/channels/1117565)
    [Struktur och ordning (Swe)](https://vimeo.com/channels/1171900)
  - [Standard streams (eng)](https://vimeo.com/channels/1118581)
  - [Introduktion till strömmar
    (swe)](https://vimeo.com/channels/1118573)
  - [Bash - introduktion till
    skript](https://vimeo.com/channels/1187203)
  - [Bash - ett mer avancerat
    skript](https://vimeo.com/channels/1187206)
  - [Bash - flödeskontroll (swe)](https://vimeo.com/199641262)
  - [Databaser - utvinna data från webben (Vimeo-kanal, 4
    delar)](https://vimeo.com/channels/1188415)
  - [Video lectures: Introduktion till XML + Parse:a XML från Java (i
    två delar)](https://vimeo.com/channels/1188501)
  - [Vimeo channel - Java - Introduktion till
    JSON](https://vimeo.com/channels/1188518)

<!-- -->

- Gjort alla övningar från alla tidigare föreläsningar (se schema för
  vilka övningar det gäller)

Självklart förstår vi att ni kanske kör fast eller har frågor om
övningarna. Samla ihop alla frågor så tar vi det nästa
lektionstillfälle!

Det är viktigt att alla är "ikapp" inför nästa vecka! Samla på er frågor
så löser vi eventuella oklarheter nästa gång vi träffas!

## 2017-02-22

### Filmer att se innan denna dag

- [Getting started with
  SQLite](Database_Getting_started_with_SQLite.md)
- [Introduction to layered
  architectures](JavaDB_Introduction_to_layered_architectures.md)
- [Introduction_to_Winstone](Java-Web_Introduction_to_Winstone.md)

### Förmiddag

- 09.00 - 09.30 [Getting started with
  SQLite](Database_Getting_started_with_SQLite.md)
- 09.30 - 10.00 [Exercise - Getting started with
  SQLite](Database_Exercise\_-\_Getting_started_with_SQLite.md)
- 10.15 - 11.00 [Introduction to layered
  architectures](JavaDB_Introduction_to_layered_architectures.md)
- 11.15 - 12.00 [Exercises - Introduction to layered
  architectures](JavaDB_Exercises\_-\_Introduction_to_layered_architectures.md)

### Eftermiddag

- 13.00 - 14.00
  [Introduction_to_Winstone](Java-Web_Introduction_to_Winstone.md)
- 14.15 - 15.00 [Exercise - Introduction to
  Winstone](Java-Web_Exercise\_-\_Introduction_to_Winstone.md)

Övrig tid ägnas åt att komma ikapp med övningar (handledning) samt att
komma igång med inlämningsuppgiften

## 2017-03-01

### Filmer att se innan denna dag

Filmer länkas från följande kapitel:

- [Introduction to JDBC](JavaDB_Introduction_to_JDBC.md)
- [Creating XML from Java](Java-Web_Creating_XML_from_Java.md)
- [Creating JSON from Java](Java-Web_Creating_JSON_from_Java.md)

### Förmiddag

- 09.00 - 10.00 [JavaDB:Introduction to
  JDBC](JavaDB_Introduction_to_JDBC.md)
- 10.15 - 11.00 [Exercise - Introduction to
  JDBC](JavaDB_Exercise\_-\_Introduction_to_JDBC.md)

### Eftermiddag

- 13.00 - 13.30 [Creating XML from
  Java](Java-Web_Creating_XML_from_Java.md)
- 13.30 - 14.00 [Exercises - Creating XML from
  Java](Java-Web_Exercises\_-\_Creating_XML_from_Java.md)
- 14.15 - 15.00 [Creating JSON from
  Java](Java-Web_Creating_JSON_from_Java.md)
- 15.15 - 16.00 [Exercises - Creating JSON from
  Java](Java-Web_Exercise\_-\_Creating_JSON_from_Java.md)

## 2017-03-08

### Filmer att se innan denna dag

Filmer länkas från följande kapitel:

- [Using a factory for creating XML or
  JSON](Java-Web_Using_a_factory_for_creating_XML_or_JSON.md)
- [Servlet serving XML or
  JSON](Java-Web_Servlet_serving_XML_or_JSON.md)

### Förmiddag

- 09.00 - 10.00 [Using a factory for parsing XML or
  JSON](Java-Web_Using_a_factory_for_creating_XML_or_JSON.md)
- 10.15 - 12.00 [Exercise - Using a factory for parsing XML or
  JSON](Java-Web_Exercises\_-\_Using_a_factory_for_creating_XML_or_JSON.md)

### Eftermiddag

- 13.00 - 14.00 [Servlet serving XML or
  JSON](Java-Web_Servlet_serving_XML_or_JSON.md)
- 14.15 - 16.00 [Exercise - Servlet serving XML or
  JSON](Java-Web_Exercises\_-\_Servlet_serving_XML_or_JSON.md)

## 2017-03-15

### Prepare

- installera Android Studio

### Filmer att se innan denna dag

Kolla igenom följande kapitel:

- [Android:Introduction](Android_Introduction.md)
- [Android:Setting up your development
  environment](Android_Setting_up_your_development_environment.md)
- [Android basics](Android_basics.md)
- [Exercises on Android Basics](Android_Exercises_Android_basics.md)

#### Förmiddag

- 09.00 - 09.15: Kort om projektet
- 09.15 - 09.45: Föreläsning / Android: Android introduction
  - Kapitel: [Android:Introduction](Android_Introduction.md)
- 10.00 - 10.45: Övning / Verifiera installation av Android Studio
  - Kapitel: [Android:Setting up your development
    environment](Android_Setting_up_your_development_environment.md)
- 11.00 - 11.45: Föreläsning / Android: Android basics
  - Kapitel: [Android basics](Android_basics.md)
- 11.45 -12.00: Valfritt arbete

#### Eftermiddag

- 13.00 - 13.45: Övning / Android:Exercises_Android_basics
  - [Exercises on Android Basics](Android_Exercises_Android_basics.md)
- 14.00 - 14.45: Live-kodning / Android:Exercises_Android_basics
- 15.00 - 15.45: Valfritt arbete

## 2017-03-22

### Filmer att se innan denna dag

Check out the videos in the following chapters:

- [Resources](Android_Resources.md)
- [Adding views](Android_Adding_views.md)

### Förmiddag

- 09.00 - 09.45
  - [Resources](Android_Resources.md)
- 10.00 - 10.45
  - [Exercises on Resources](Android_Exercises_Resources.md)
- 11.00 - 11.45
  - You decide

### Eftermiddag

- 13.00 - 13.45
  - [Adding views](Android_Adding_views.md)
- 14.00 - 14.45
  - [Exercises on Adding views](Android_Exercsises_Adding_views.md)
- 15.00 - 15.45
  - You decide

## 2017-03-29

### Filmer att se innan denna dag

Check out the videos in the following chapters:

- [ListView](Android_ListView.md)
- [Your own classes](Android_Your_own_classes.md)

### Förmiddag

- 09.00 - 09.45
  - [Android:ListView](Android_ListView.md) (finished, enjoy!)
- 10.00 - 10.45
  - Project work
- 11.00 - 11.45
  - You decide

### Eftermiddag

- 13.00 - 13.45
  - [Your own classes](Android_Your_own_classes.md)
- 14.00 - 14.45
  - [Exercises on Your own
    classes](Android_Exercsises_Your_own_classes.md)
- 15.00 - 15.45
  - You decide

Moving forward:

- Lektion 20 Android: Storage, database (90 min)

<!-- -->

- Lektion 21 Android: Storage, database and layers (45 min)

## 2017-04-05

### Filmer att se innan denna dag

- Alla filmer på [Android:Activity], d v s
  [Android:Activity](https://vimeo.com/album/4516074)

### Förmiddag

- [Android:Activity](http://virt08.itu.chalmers.se/mediawiki/index.php/Android:Activity)
  (1-4)
- Projektarbete med handledning

### Eftermiddag

- [Android:Activity](http://virt08.itu.chalmers.se/mediawiki/index.php/Android:Activity)
  (5-7)
- Projektarbete med handledning

## 2017-04-12

*PÅSKLOVsvecka*

Lärarna är ej på plats denna vecka. I stället får ni i hemuppgift att
säkerställa att ni sett alla föreläsningsfilmer från samtliga tidigare
lektioner samt gjort alla övningsuppgifter. Naturligtvis är det normalt
att köra fast eller inte förstå alla övningar eller lösningsförslag.
Skriv ned alla frågor så att vi kan ta dem gemensamt vid nästa
lektionstillfälle och reda ut eventuella oklarheter.

Det är viktigt att alla har gjort samtliga övningar (i den mån ni inte
kört fast) samt sett alla föreläsningsfilmer. Vi vill vara så effektiva
som möjligt under de dagar då vi träffas, så ni får bidra med att ha
läst på, sett filmerna och försökt göra övningarna samt vara så
specifika som möjligt med de frågor ni har när ni kört fast eller inte
förstått.

Alla övningar och föreläsningar bygger på att ni har de kunskaper som vi
övat på och undervisat om i föregående lektioner. Ju längre man väntar
med att fråga, desto svårare blir det att komma vidare. Försök att inte
halka efter med övningar och filmerna så att vi kan fokusera vår
handledning på aktuella ämnen.

Vi vet att det är en tuff kurs och att det kan kännas mycket. Arbeta
därför gärna ihop mellan lektionerna och hjälp varandra. Det är inte
fusk att fråga en klasskamrat när man kör fast! Det är däremot ert eget
ansvar att ni lär er av den hjälp ni får. Det är ofta så att man lär sig
själv mycket genom att förklara för andra. Så att göra övningar och
labben i grupp brukar vara lärorikt för dem som svarar på frågor såväl
som för dem som ställer frågorna!

Ibland är det naturligtvis även så att våra uppgifter eller laborationer
är otygligt formulerade. Det kan vara en orsak till att man kör fast -
man förstår helt enkelt inte vad det är vi vill att ni ska göra. Genom
att arbeta i grupp så kan det vara skönt att höra om fler inte förstått
våra formuleringar - eller få en förklaring till hur andra tolkat vad vi
skrivit. Vi tar gärna emot förslag på hur vi kan bli tydligare!

## 2017-04-19

### Filmer att se innan denna dag

- [Threads](Android_Thread.md)
- [Storage](Android_Storage.md)

### Förmiddag

- [Threads](Android_Thread.md)
- Inlämningsuppgiften

### Eftermiddag

- [Storage](Android_Storage.md)
- Inlämningsuppgiften

## 2017-04-26

### Filmer att se innan denna dag

Filmer länkas från följande kapitel:

- [More Bash - Declare - Typing
  variables](MoreBash_Declare\_-\_Typing_variables.md)
- [More Bash - functions, an
  introduction](MoreBash_Functions\_-\_Introduction.md)

### Förmiddag

- [More Bash - Declare - Typing
  variables](MoreBash_Declare\_-\_Typing_variables.md)
  - [Exercises - More Bash - Declare - Typing
    variables](MoreBash_Exercises\_-\_Declare\_-\_Typing_variables.md)

### Eftermiddag

- [More Bash - functions, an
  introduction](MoreBash_Functions\_-\_Introduction.md)
  - [Exercises - More Bash - functions, an
    introduction](MoreBash_Exercises\_-\_Functions\_-\_Introduction.md)
- Resterande tid ägnas åt inlämningsuppgiften - vi handleder och svarar
  på frågor

## 2017-05-03

### Filmer att se innan denna dag

Filmer länkas från följande kapitel:

- [Servlet - HTTP response
  codes](Java-Web_Servlet\_-\_HTTP_response_codes.md)
- [RequestDispatch](Java-Web_RequestDispatch.md)

### Förmiddag

- 09.00 - 10-00 [Servlet - HTTP response
  codes](Java-Web_Servlet\_-\_HTTP_response_codes.md)
- 10.15 - 11.00 Övningar response codes TODO

### Eftermiddag

- 13.00 - 14.00 [RequestDispatch](Java-Web_RequestDispatch.md)
  (front-end servlet skickar vidare) TODO
- 14.15 - 15.00 Övningar request dispatch TODO

Resterande tid ägnas till handledning för inlämningsuppgiften

## 2017-05-10

Rapportskrivning

## 2017-05-12

Deadline för inlämningsuppgiften

## 2017-05-17

### Filmer att se innan denna dag

- Ingen film denna dag

### Förmiddag

- Labbpresentationer - ni presenterar era lösningar

### Eftermiddag

- Labbpresentationer - ni presenterar era lösningar

## Laboration (inlämningsuppgift)

### Laborationsuppgift

- [Klientprogrammering:Laboration](Klientprogrammering_Laboration.md)
  (sida med laborationsuppgiften)
- [Student Data API](\_Media_StudentAPI.pdf.md) (PDF med
  API-beskrivning)

# Möjliga extraföreläsningar när tid finns

Här finns lite extraföreläsningar att välja bland om det blir tid över
eller om önskemål från eleverna uppstår.

## Kort introduktion till AJAX

- En kort introduktion till AJAX
  - En webbsida som föreslår namn allteftersom man skriver in text -
    servlet som back-end.
  - En webbsida som visar hur långt det är tills bussen kommer - servlet
    som back-end
  - Samma som ovan men busshållplatserna och riktning väljs från lista
    och knappar
  - AJAX som använder en XML-fil som back-end

## Nätverk och trådar

- En chat-server skriven i Java och klienter skrivna i Java

# Course TODO

Den här sektionen är en lista att beta av för att se till att allt
material blir gjort. Främst är det viktigt att alla moment i labben har
en motsvarande föreläsning, film och övningar.

## Videos for existing pages (sort list in priority order later)

See table above instead. Green means Done!, Yellow means Partly done.
White means TODO. Red means run, son! Numbers add up to nothing.

## Android part

- Make chapter pages and exercises for the needed lectures related to
  the lab:
  - Henrik fyller på här

## Bash part

- Make chapter pages and exercises for the needed lectures related to
  the lab:
  - TODO: identifiera vilka bash-kunskaper som är nödvändiga för labben
