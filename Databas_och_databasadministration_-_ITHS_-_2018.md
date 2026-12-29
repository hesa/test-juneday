# Kurslitteratur

## Huvudbok - Introduction to databases

Den bok vi kommer syssla mest med är \[Introduction to
Databases\](Introduction_to_Databases.md) där vi lär oss att använda
SQLite3 som databashanterarare och grunderna i språket SQL. Emellertid
är alla övningar, exempel och inlämningsuppgifter skrivna utifrån att vi
använder bash (i t ex Cygwin eller terminalen i Mac OS), så det finns
inslag i schemat som länkar till andra böcker, så som \[Bash introduction\](Bash-introduction.md).

I kursens sista del kommer vi även att titta på hur man får en
Java-applikation att prata med en databas via JDBC-APIet, så där kommer
också finnas inslag som länkar till andra böcker för detta.

# Examination

## Inlämningsuppgifter

Det ingår tre obligatoriska inlämningsuppgifter i kursen. På dessa ges
betyget IG , G eller VG. För att få G på kursen måste man ha G på alla
tre inlämningsuppgifter.

För att få VG på kursen måste man ha VG på 2 st inlämningsuppgifter och
minst G på ytterligare 1 st inlämningsuppgift.

Inlämningsuppgifterna innehåller ibland inslag som inte gåtts igenom på
föreläsningarna. I förekommande fall så ges information i texten
eller/och via externa länkar. Inlämningsuppgifterna är på engelska men
finns att få på svenska vid förfrågan.

Uppgifterna rättar vi med skript, så det är väldigt viktigt att ni
följer instruktionerna till punkt och pricka. I synnerhet är det viktigt
att ni följer instruktionerna om vad filer som skall lämnas in skall
heta. Skapa filer med exakt de namn som anges i inlämningsuppgifterna.
Tänk på att bash gör skillnad på stora och små bokstäver, så filnamnen
måste matcha instruktionerna exakt. Ni förväntas arbeta med
inlämningsuppgifterna även mellan lektionstillfällena och vi
rekommenderar att ni formar studiegrupper som arbetar tillsammans och
samlar ihop eventuella frågor till samlingar i klassrummet då vi kan gå
igenom frågorna gemensamt.

# Om studietakten och studieteknik

Lektioner ges med en heldag (fredagar) och en halvdag (onsdagar). Utöver
detta förväntas ni lägga minst lika mycket tid på studier och arbete med
inlämningsuppgifter. Vi rekommenderar att ni ordnar studiegrupper där ni
träffas i skolan och arbetar med övningar och inlämningsuppgifter
tillsammans och samlar på er frågor kring moment som ni inte förstår
eller klarar av. Det kommer finnas gott om tid för laborationer och
övningsarbete på lektionstid men för att vara så effektiva som möjligt
är det bra om ni samlar på er frågor som vi kan gå igenom gemensamt
under laborationstillfällena. Det är således ingen bra idé att arbeta
hemifrån under schemalagda arbetspass, eftersom man får handledning och
genomgång av svårigheterna under laborationspassen.

Se schema för upplägget i stora drag.

Ni förväntas förbereda er inför varje schemalagd föreläsning genom att
se filmerna och läsa länkar som ges för vidaresläsning. Det framgår i
schemat vilka kapitel/sidor mm som gås igenom respektive teoripass.

De pass i schemat som benämns "Övningar" är lärarledda laborationspass
då vi dels handleder och hjälper till men också då vi går igenom frågor
som ni samlar på er under självstudier utanför schemat. Återigen, detta
gör att det *INTE* är rekommenderat att utebli från övningspassen,
eftersom det där tas upp spontan genomgång av koncept som ni upplever
som svåra. Uteblir man från övningspassen så kan man räkna med att missa
teorigenomgångar som drivs av önskemål från er.

Kort sagt, kursens upplägg bygger på att ni närvarar på samtliga
schemalagda pass samt lägger ned lika mycket tid på studier och arbete
utanför schemalagda pass. I gengäld så har ni möjlighet att förbereda er
och repetera med hjälp av filmerna. Ni har också möjlighet att styra
innehållet i eventuella extragenomgångar på övningspassen.

# Grovplanering 2018

## Onsdag den 31/10 (eftermiddag)

### Mål för dagen

Alla ska

- ha installerat SQLite på sina datorer
- ha introducerats till bash-skalet
- ha förstått upplägget på wikin

### Förberedelser (helst innan dagen - men det är första dagen så...)

Se filmena:

För er som är osäkra på bash (kommandotolken):

- Using bash: [(eng)](https://vimeo.com/179023407) Längd: 01:52
- File system and bash: [(eng)](https://vimeo.com/172745629) Längd:
  07:36
- Introduktion till Bash [(Swe)](https://vimeo.com/194834650) Längd:
  **14:06**

### Pass kl 13.00-14.00

- Föreläsning: Introduktion och presentation av kursen
  - Introduktion till databaser: (Föreläsningsbilder: \[Presentation
    (PDF)\](\_Media_L01_Introduction_to_databases.pdf.md)) (8 sidor)
- Övningar: Installation av Cygwin (för windowsanvändare) och SQLite3
  (gemensam aktivitet)
  - Följ instruktionerna här:
    \[Introduction_to_Databases#Your_environment\](Introduction_to_Databases.md#Your_environment)
    (särskilt instruktionerna om "additional software")
  - Verifiera att ni kan köra följande i terminalen:
    - wget
    - curl
    - unzip
  - Om du inte kan köra wget, curl, unzip, läs sidan igen och följ
    instruktionerna här
    \[Using_bash#Install_additional_software\](Using_bash.md#Install_additional_software)
    för att installera de programmen (de behövs för skriptet nedan)
  - Kör skriptet som länkas på sidan ovan (här:
    \[Introduction_to_Databases#Download_script_and_execute\](Introduction_to_Databases.md#Download_script_and_execute))

### Pass kl 14.15- 15.00

Här säkerställer vi att ni har nödvändig programvara i er datormiljö
samt smygstartar med en titt på databaser.

- Introduktion till Cygwin och bash
  - Övningar Bash \[Bash introduction\](Bash_Bash-introduction.md)(om ni
    känner er hemma på Bash, gå direkt till databasövnignen!)
  - Övningar Databas-intro: Ex01 Introduction \[Exercise Introduction to
    databases\](Database_Exercise\_-\_Introduction_to_Databases.md)

Övningarna på första databaskapitlet är egentligen en självtest på lite
terminologi och inte övnignar per se.

### Pass kl 15.15-16.00

- Föreläsning SQL SELECT (retreiving data) Slide:
  \[Föreläsnings-PDF\](\_Media_L02_Retrieving_data.pdf.md) (23 sidor)
  - Kapitel i databasboken: \[Retrieving data - SQL
    SELECT\](Database_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Övningar SELECT (endast teori) \[Exercise SQL
  SELECT\](Database_Exercise\_-\_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Gå igenom SQLite-manualens syntaxdiagram t ex [SELECT
  core](https://www.sqlite.org/syntax/select-core.html)

<!-- -->

- ha grundläggande förståelse för begreppen SQL, databas och
  databashanterare
- ha grundläggande förståelse för SELECT-satsen i SQL

Se filmena:

- [Introduktion till databaser](https://vimeo.com/194837636) Längd:
  **16:02** Motsvarande PDF: \[Presentation
  (PDF)\](\_Media_L01_Introduction_to_databases.pdf.md)
- [SQL SELECT Videoföreläsning om att hämta
  data](https://vimeo.com/194837668) Längd: **27.05** Motsvarande PDF:
  \[Föreläsnings-PDF\](\_Media_L02_Retrieving_data.pdf.md)
- Föreläsning: Introduktion och presentation av kursen
  - Introduktion till databaser: (Föreläsningsbilder: \[Presentation
    (PDF)\](\_Media_L01_Introduction_to_databases.pdf.md)) (8 sidor)
- Föreläsning SQL SELECT (retreiving data) Slide:
  \[Föreläsnings-PDF\](\_Media_L02_Retrieving_data.pdf.md) (23 sidor)
  - Kapitel i databasboken: \[Retrieving data - SQL
    SELECT\](Database_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Övningar SELECT (endast teori) \[Exercise SQL
  SELECT\](Database_Exercise\_-\_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Gå igenom SQLite-manualens syntaxdiagram t ex [SELECT
  core](https://www.sqlite.org/syntax/select-core.html)

## Fredag den 2/11 (heldag)

### Mål för dagen

Alla ska

- 

### Förberedelser

Se filmena:

För er som är osäkra på bash (kommandotolken):

- Using bash: [(eng)](https://vimeo.com/179023407) Längd: 01:52
- File system and bash: [(eng)](https://vimeo.com/172745629) Längd:
  07:36
- Introduktion till Bash [(Swe)](https://vimeo.com/194834650) Längd:
  **14:06**

### Pass kl 13.00-14.00

- Föreläsning: Introduktion och presentation av kursen
  - Introduktion till databaser: (Föreläsningsbilder: \[Presentation
    (PDF)\](\_Media_L01_Introduction_to_databases.pdf.md)) (8 sidor)
- Övningar: Installation av Cygwin (för windowsanvändare) och SQLite3
  (gemensam aktivitet)
  - Följ instruktionerna här:
    \[Introduction_to_Databases#Your_environment\](Introduction_to_Databases.md#Your_environment)
    (särskilt instruktionerna om "additional software")
  - Verifiera att ni kan köra följande i terminalen:
    - wget
    - curl
    - unzip
  - Om du inte kan köra wget, curl, unzip, läs sidan igen och följ
    instruktionerna här
    \[Using_bash#Install_additional_software\](Using_bash.md#Install_additional_software)
    för att installera de programmen (de behövs för skriptet nedan)
  - Kör skriptet som länkas på sidan ovan (här:
    \[Introduction_to_Databases#Download_script_and_execute\](Introduction_to_Databases.md#Download_script_and_execute))

### Pass kl 14.15- 15.00

Här säkerställer vi att ni har nödvändig programvara i er datormiljö
samt smygstartar med en titt på databaser.

- Introduktion till Cygwin och bash
  - Övningar Bash \[Bash introduction\](Bash_Bash-introduction.md)(om ni
    känner er hemma på Bash, gå direkt till databasövnignen!)
  - Övningar Databas-intro: Ex01 Introduction \[Exercise Introduction to
    databases\](Database_Exercise\_-\_Introduction_to_Databases.md)

Övningarna på första databaskapitlet är egentligen en självtest på lite
terminologi och inte övnignar per se.

### Pass kl 15.15-16.00

- Föreläsning SQL SELECT (retreiving data) Slide:
  \[Föreläsnings-PDF\](\_Media_L02_Retrieving_data.pdf.md) (23 sidor)
  - Kapitel i databasboken: \[Retrieving data - SQL
    SELECT\](Database_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Övningar SELECT (endast teori) \[Exercise SQL
  SELECT\](Database_Exercise\_-\_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Gå igenom SQLite-manualens syntaxdiagram t ex [SELECT
  core](https://www.sqlite.org/syntax/select-core.html)

### Filmer att se (helst före denna dag!)

- [Introduktion till databaser](https://vimeo.com/194837636)
- \[Presentation (PDF)\](\_Media_L01_Introduction_to_databases.pdf.md)

### Pass kl 09-12

- 09-10 Introduktion och presentation av kursen
  - Kapitel i databasboken: \[Database:Introduction to
    Databases\](Database_Introduction_to_Databases.md)
  - Slide "L01 Introduction to databases"
- 10-12 Installation av Cygwin och SQLite3 (gemensam aktivitet)

### Pass kl 13-16

- 13-14 Introduktion till Cygwin och bash
  - Kapitel i Bash-boken:
    \[Bash:Bash-Installation\](Bash_Bash-Installation.md)
    \[Bash:Bash-introduction\](Bash_Bash-introduction.md)
- 14.15-15.00 Övningar Cygwin/Bash LÄNK: \[Bash introduction (samma som
  ovan)\](Bash_Bash-introduction.md)(om ni känner er hemma på Bash, gå
  direkt till databasövnignen!)
  - Övningar Databas-intro: Ex01 Introduction \[Exercise Introduction to
    databases\](Database_Exercise\_-\_Introduction_to_Databases.md)

## Onsdag den 7/11 (Eftermiddag)

### Filmer att se innan denna dag

- [SQL SELECT Videoföreläsning om att hämta
  data](https://vimeo.com/194837668)
- \[Föreläsnings-PDF\](\_Media_L02_Retrieving_data.pdf.md)

### Pass kl 09-12

- 09.00 - 10.00 - Föreläsning SQL SELECT (retreiving data) Slide: "L02
  Retrieving data"
  - Kapitel i databasboken: \[Retrieving data - SQL
    SELECT\](Database_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- 10.15 - 11.00 - Slide L02 forts.
- 11.15 - 12.00 - Övningar SELECT (endast teori) \[Exercise SQL
  SELECT\](Database_Exercise\_-\_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Om tid finns över - börja med Assignment 01 - SELECT-delen
- Gå igenom SQLite-manualens syntaxdiagram

## Fredag den 9/11 (heldag)

### Filmer att se innan denna dag

Bash:

- Bash text files: [(eng)](https://vimeo.com/channels/1172077)
  [(Swe)](https://vimeo.com/channels/1171891)
- Redirection [(eng)](https://vimeo.com/channels/1118493) [Omdirigering
  (Swe)](https://vimeo.com/channels/1171874)
- Presentation \[Text
  files\](\_Media_02-Lecture-Bash_text_and_text_files.pdf.md)
- Presentation \[Bash - redirecting
  streams\](\_Media_L05-Bash-cygwin-redirecting.pdf.md)

Databas:

- Kom igång med SQLite3 [(Swe)](https://vimeo.com/194837742)
- Kom igång med SQLite3 Live-kodning
  [(Swe)](https://vimeo.com/194837717)
- Presentation (PDF) \[Getting started with SQLite3
  (Eng)\](\_Media_L03_Getting_started_with_sqlite3.pdf.md)

### Pass kl 09-12

- 09.00 - 10.00 Föreläsning \[Text
  files\](\_Media_02-Lecture-Bash_text_and_text_files.pdf.md) och
  \[Bash - redirecting
  streams\](\_Media_L05-Bash-cygwin-redirecting.pdf.md)
  - Kapitel i bashboken: \[Bash - Text files\](Bash_Bash-Text_files.md)
    och \[Bash - redirection\](Bash_Bash-Redirection.md)
- 10.15 - 11.00 Övningar text files och redirect
- 11.15 - 12.00 Föreläsning \[Getting started with SQLite3
  PDF\](\_Media_L03_Getting_started_with_sqlite3.pdf.md)
  - Kapitel i databasboken: \[Getting started with
    SQLite\](Database_Getting_started_with_SQLite.md)

### Pass kl 13-16

Eftermiddagen vigs åt övnignar i bash och SQLite3

- Övningar \[Exercise - Getting started with
  SQLite\](Database_Exercise\_-\_Getting_started_with_SQLite.md)
- Fortsätt med bashövningarna från förmiddagen om ni blir klara med
  SQLite3-övningen
- Vill ni ha mer bash, se filmerna och gör övningarna här \[Bash
  standard streams\](Bash_Bash-Standard_streams.md)

## Onsdag den 14/11 (eftermiddag)

### Filmer att se innan denna dag

- SQL UPDATE - Ändra data [(Swe)](https://vimeo.com/194837803)
- SQL UPDATE - Ändra data livekodning
  [(Swe)](https://vimeo.com/194837826)
- Föreläsnings-PDF \[Changing Data - SQL UPDATE
  (Eng)\](\_Media_L04_Changing_data.pdf.md)

### Pass kl 09-12

- 09.00 - 10.00 Föreläsning \[Changing Data - SQL
  UPDATE\](\_Media_L04_Changing_data.pdf.md)
  - Kapitel i databasboken: \[Changing rows of data - SQL
    UPDATE\](Database_Changing_rows_of_data\_-\_SQL_UPDATE.md)
- 10.15 - 12.00 Övningar UPDATE Ex04
  - Länk till övningen: \[Exercise - Changing rows of data - SQL
    UPDATE\](Database_Exercise\_-\_Changing_rows_of_data\_-\_SQL_UPDATE.md)
- If needed, hand out extra exercises

## Fredag den 16/11 (heldag)

### Filmer att se innan denna dag

- SQL DELETE - Radera rader av data [(Swe)](https://vimeo.com/194838245)
- SQL DELETE - Radera rader av data livekodning
  [(Swe)](https://vimeo.com/194838268)
- Databaser 06 - SQL - INSERT - Lägga till rader med data
  [(Swe)](https://vimeo.com/194838309)
- Databaser 06 - SQL - INSERT - Lägga till rader med data livekodning
  [(Swe)](https://vimeo.com/194838331)

### PDF:er till filmerna ovan

- Föreläsnings-PDF \[Deleting data - SQL DELETE
  (Eng)\](\_Media_L05_Deleting_data.pdf.md)
- Föreläsnings-PDF \[(Eng)\](\_MEDIA_L06_Adding_new_data.pdf.md)

### Pass kl 09-12

09.00 - 10.00 Föreläsning "Deleting data"
\[Föreläsnings-PDF\](\_Media_L05_Deleting_data.pdf.md)

- Kapitel i databasboken \[Deleting rows of data -SQL
  DELETE\](Database_Deleting_rows_of_data\_-SQL_DELETE.md)

10.15 - 12.00 Övningar DELETE

- Länk till övningskapitlet \[Exercise - Deleting rows of data -SQL
  DELETE\](Database_Exercise\_-\_Deleting_rows_of_data\_-SQL_DELETE.md)

### Pass kl 13-16

13.00 - 14.00 Föreläsning "Adding new data"
\[Föreläsnings-PDF\](\_MEDIA_L06_Adding_new_data.pdf.md)

- Kapitel i databasboken \[Adding rows with new data - SQL
  INSERT\](Database_Adding_rows_with_new_data\_-\_SQL_INSERT.md)

14.15 - 15.00 Övningar INSERT

- Länk till övningskapitlet \[Exercise - Adding rows with new data - SQL
  INSERT\](Database_Exercise\_-\_Adding_rows_with_new_data\_-\_SQL_INSERT.md)

15.15 Presentera \[Assignment 1 - The
basics\](Database_Assignment_1\_-\_The_basics.md) - Deadline 30/1.
Eleverna uppmuntras sätta fart med den.

- Handledning Assignment 1

## Onsdag den 21/11 (eftermiddag)

### Pass kl 09-12

Genomgång inför inlämning 1 och snabb repetition för dem som vill,
arbete med inlämning 1 för övriga.

Avklarade kapitel och ämnen som ingår i inlämning 1:

- SELECT
- UPDATE
- DELETE
- INSERT
- Create table from file using redirect

OBS! Deadline är på måndag, den 30/1 kl 23.55. Ni kommer behöva arbeta
även under måndagen. Sätt igång med inlämning 1 så fort ni kan.

## Måndag den 30/1 23.55

Deadline inlämning 1. Inga lektioner (det är ju måndag!).

## Fredag den 23/11 (heldag)

### Filmer att se innan denna dag

- Databaser 07 - Koppla ihop data från tabeller som hör ihop
  [(Swe)](https://vimeo.com/194838371)
- Föreläsnings-PDF: \[Related data in related tables
  (Eng)\](\_Media_L07_Related_data_in_related_tables.pdf.md)

### Pass kl 09-12

09.00 - 10.00 Föreläsning om JOIN \[Related data in related tables
(Eng)\](\_Media_L07_Related_data_in_related_tables.pdf.md)

- Kapitel i databasboken: \[Combining rows of data from related tables -
  SQL
  JOIN\](Database_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md)

10.15 - 12.00 Övningar
\[JOIN\](Database_Exercise\_-\_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md)

### Pass kl 13-16

- Fortsätt med Övningar
  \[JOIN\](Database_Exercise\_-\_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md)

## Onsdag den 28/11 (eftermiddag)

### Filmer att se innan denna dag

- Constraints - Begränsningsvillkor 1/2
  [(Swedish)](https://vimeo.com/194838411)
- Constraints - Begränsningsvillkor 2/2
  [(Swedish)](https://vimeo.com/194838444)
- Slides for the Constraints lecture \[(English
  PDF)\](\_Media_L08_Constraints.pdf.md)

### Pass kl 09-12

Föreläsning \[Constraints\](\_Media_L08_Constraints.pdf.md)

- Kapitel i databasboken: \[Adding constraints to prevent garbage
  data\](Database_Adding_constraints_to_prevent_garbage_data.md)
- Övningar begränsningsvillkor (constraints): \[Exercise - Adding
  constraints to prevent garbage
  data\](Database_Exercise\_-\_Adding_constraints_to_prevent_garbage_data.md)

## Fredag den 30/11 (heldag)

### Filmer att se före denna dag

- [Databaser - utvinna data från
  webben](https://vimeo.com/channels/1188415) "Scraping data"

### Pass kl 09-12

Föreläsning Scraping data - an example with municipalities
\[Föreläsnings-PDF\](\_Media_L09_Municipal_example.pdf.md)

### Pass kl 13-16

Övnignar \[Scraping data from the
web\](Database_Exercise\_-\_Scraping_data_from_the_web.md)

### Kapitel i databasboken

- \[Scraping data from the web\](Database_Scraping_data_from_the_web.md)
- \[Exercise - Scraping data from the
  web\](Database_Exercise\_-\_Scraping_data_from_the_web.md)

## Onsdag den 5/12 (eftermiddag)

### Filmer att se innan denna dag

- [Introduktion till JDBC 1/3 (Swedish)](https://vimeo.com/194838475)
- [Introduktion till JDBC 2/3 (Swedish)](https://vimeo.com/194838509)
- [Introduktion till JDBC 3/3 (Swedish)](https://vimeo.com/194838527)

### Pass kl 09-12

- 09.00 - 10.00 - Föreläsning - introduktion till JDBC
  \[Föreläsnings-PDF\](\_Media_L10_Accessing_databases_from_application.pdf.md)
- 10.15 - 11.00 - Övningar JDBC
- 11.15 - 12.00 - Handledning Assignment 2

#### Kapitel i databasboken

- \[JDBC introduktion\](JavaDB_Introduction_to_JDBC.md)
- \[Övningar JDBC
  introduktion\](JavaDB_Exercise\_-\_Introduction_to_JDBC.md)

Kom igång med JDBC - drivrutin mm Ni får halvfärdiga program att leka
med och lära er av.

### OBS! Deadline inlämning 2 är på måndag

- Moduler avklarade: RELATIONER, CONSTRAINTS,MUNICIPAL EXAMPLE DATABASE,
  (JDBC 1 (basic))
- Inlämning 2 heter: \[Assignment 2 - JOINs and
  Constraints\](Database_Assignment_2\_-\_JOINs_and_Constraints.md)
- *Inlämningsuppgiften innehåller delar från alla SQL-kapitel* **men
  inte JDBC**
- Presentera \[assignment 3 - SQL
  injection\](JavaDB_Assignment\_-\_SQL_injection.md)

## Måndag 13/2 Deadline Assignment 2

Inga lektioner (det är ju måndag) men glöm inte bort att deadline för
assignment 2 är idag kl 23.55!

Länk till inlämningsuppgiften: \[Assignment 2 - JOINs and
Constraints\](Database_Assignment_2\_-\_JOINs_and_Constraints.md)

## Fredag den 7/12 (heldag)

### Filmer att se innan denna dag

- JDBC - INSERT, DELETE och UPDATE 1/3
  [(Swedish)](https://vimeo.com/194838554)
- JDBC - INSERT, DELETE och UPDATE 2/3
  [(Swedish)](https://vimeo.com/194838582)
- JDBC - INSERT, DELETE och UPDATE 3/3
  [(Swedish)](https://vimeo.com/194838613)

### Pass kl 09-12

- Föreläsning JDBC INSERT, UPDATE and SQL-Injections
  \[Föreläsnings-PDF\](\_Media_L11_INSERT_and_UPDATE.pdf.md)

### Pass kl 13-16

- Övningar JDBC INSERT, UPDATE and SQL-Injections - Länk till
  övningskapitlet: \[Övning -
  JDBC-INSERT-UPDATE-SQLInjection\](JavaDB_Exercise\_-\_JDBC-INSERT-UPDATE-SQLInjection.md)

### Kapitel i databasboken

- \[JDBC-INSERT-UPDATE-SQLInjection\](JavaDB_JDBC-INSERT-UPDATE-SQLInjection.md)
- \[Övning -
  JDBC-INSERT-UPDATE-SQLInjection\](JavaDB_Exercise\_-\_JDBC-INSERT-UPDATE-SQLInjection.md)

## Onsdag den 12/12 (eftermiddag)

### Filmer att se före denna dag

- [JDBC - Att använda PreparedStatement
  (Swedish)](https://vimeo.com/194838649)

### Pass kl 09-12

- Föreläsning PreparedStatement - protect against SQL injections
  \[Föreläsnings-PDF\](\_Media_L12_PreparedStatement.pdf.md)
- Övningar PreparedStatement - Länk till övingskapitlet: \[Övning -
  PreparedStatement\](JavaDB_Exercise\_-\_PreparedStatement.md)

### Kapitel i databasboken

- \[PreparedStatement\](JavaDB_PreparedStatement.md)
- \[Övning -
  PreparedStatement\](JavaDB_Exercise\_-\_PreparedStatement.md)

## Fredag den 14/12 (heldag)

### Filmer att se innan denna dag

Ber om ursäkt, hade glömt länka dem - se dem när ni har tid!

- [Transaktioner och JDBC med SQLite
  (Swedish)](https://vimeo.com/194838677)

### Pass kl 09-12

- Kapitel i databasboken: \[Commit och
  Rollback\](JavaDB_Commit\_-\_Rollback.md)
- Lecture slides (PDF) \[Transactions - Commit and
  Rollback\](\_Media_L13-Commit-Rollback.pdf.md)

### Pass kl 13-16

Övningskapitel i databasboken: \[Övningar commit
rollback\](JavaDB_Exercise\_-\_Commit\_-\_Rollback.md)

Om ni vill så börjar ni med \[inlämning
3\](JavaDB_Assignment\_-\_SQL_injection.md) efter att ni är färdiga med
övningarna på commit/rollback.

## Onsdag den 19/12 (eftermiddag)

### Pass kl 09-12

Genomgång \[inlämning 3\](JavaDB_Assignment\_-\_SQL_injection.md)

### OBS! Deadline inlämning 3 är fredag 3/3!

## Tisdag den 28/2 (heldag)

### Pass kl 09-12

Repetition - Ni önskar innehåll! Annars blir det fritt arbete.

### Pass kl 13-16

Repetition - Ni önskar innehåll! Annars blir det fritt arbete.

## Fredag den 3/3 (förmiddag)

### Pass kl 09-12

Genomgång tenta (kan eventuellt bli en video)

Områden som ingår i tentan:

1.  Grundläggande om Databaser och Databashanterare
2.  SQLite-databashanteraren
3.  SQL - SELECT, ORDER BY, WHERE, LIMIT
4.  UPDATE
5.  DELETE
6.  INSERT
7.  Normalisering, referenser mellan tabeller
8.  Constraints och modifiers
9.  JDBC översiktligt - men läs på övningar och presentationer samt
    länkar
10. SQL-injections

Vi kommer inte tentera

- Transaktioner (COMMIT/ROLLBACK)
- bash-kommandon utom i relation till sqlite3 (ni måste t ex kunna
  starta sqlite3 från kommandoraden med och utan argument)

Det skadar inte om ni läser på bash ändå. Tidigare studenter uppgav att
de hade nytta av bash redan i nästa kurs på ITHS. Tala gärna med dem för
att få en uppfattning.

## Datum to be decided (Obetalt)

- Tentamen 09-12

## Tentagenomgång av lösningsförslag

Kommer som filmer - LINKS TODO

Exempel på resulta från en gammal tenta:

- \[Genomgång av frågor-svar från en riktigt gammal men liknande
  tenta\](\_Media_Tentagenomgång.pdf.md)
- \[Urval
  exempeltentafrågor\](\_Media_Exempelfrågor-tenta-databasdelen-tig058.pdf.md)

## Datum to be decided(Obetalt)

Omtenta 09-12

## Färdigt material

Här kan ni följa utvecklingen av vår produktion av kapitel i wikin och
material (filmer etc)

| Kapitel | Antal sidor | Artefakter |
|----|----|----|
| \[Database:Introduction to Databases\](Database_Introduction_to_Databases.md) | X pages | (Text TODO, Slides Done!, Swedish Videos done!) |
| \[Database:Exercise - Introduction to Databases\](Database_Exercise\_-\_Introduction_to_Databases.md) | 3 pages | (5 Exercises Done!) |
| \[Database:Retrieving rows of data - SQL SELECT\](Database_Retrieving_rows_of_data\_-\_SQL_SELECT.md) | X pages | (Text TODO, Slides Done!, Videos Done!) |
| \[Database:Exercise - Retrieving rows of data - SQL SELECT\](Database_Exercise\_-\_Retrieving_rows_of_data\_-\_SQL_SELECT.md) | 3 pages | (7 Exercises Done!) |
| \[Database:Getting started with SQLite\](Database_Getting_started_with_SQLite.md) | X pages | (Text TODO, Slides Done!, Swedish Videos Done!) |
| \[Database:Exercise - Getting started with SQLite\](Database_Exercise\_-\_Getting_started_with_SQLite.md) | 7 pages | (10 Exercises Done!) |
| \[Database:Changing rows of data - SQL UPDATE\](Database_Changing_rows_of_data\_-\_SQL_UPDATE.md) | X pages | (Text TODO, Slides Done!, Swedish Videos Done!) |
| \[Database:Exercise - Changing rows of data - SQL UPDATE\](Database_Exercise\_-\_Changing_rows_of_data\_-\_SQL_UPDATE.md) | 4 pages | (6 Exercises Done!) |
| \[Database:Deleting rows of data -SQL DELETE\](Database_Deleting_rows_of_data\_-SQL_DELETE.md) | X pages | (Text TODO, Slides Done!, Swedish Videos Done!) |
| \[Database:Exercise - Deleting rows of data -SQL DELETE\](Database_Exercise\_-\_Deleting_rows_of_data\_-SQL_DELETE.md) | 4 pages | (5 Exercises Done!) |
| \[Database:Adding rows with new data - SQL INSERT\](Database_Adding_rows_with_new_data\_-\_SQL_INSERT.md) | X pages | (Text TODO, Slides Done!, Swedish Videos Done!) |
| \[Database:Exercise - Adding rows with new data - SQL INSERT\](Database_Exercise\_-\_Adding_rows_with_new_data\_-\_SQL_INSERT.md) | 7 pages | (7 Exercises Done!) |
| \[Database:Assignment 1 - The basics\](Database_Assignment_1\_-\_The_basics.md) | 8 pages | (Text Done! Files uploaded to Github.com Done!) |
| \[Database:Combining rows of data from related tables - SQL JOIN\](Database_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md) | X pages | (Text TODO, Slides Done!, Videos (1 Swedish) Done!) |
| \[Database:Exercise - Combining rows of data from related tables - SQL JOIN\](Database_Exercise\_-\_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md) | 11 pages | (12 exercises Done!) |
| \[Database:Adding constraints to prevent garbage data\](Database_Adding_constraints_to_prevent_garbage_data.md) | X pages | (Text TODO, Slides Done! (English), Videos (two Swedish) Done!) |
| \[Database:Exercise - Adding constraints to prevent garbage data\](Database_Exercise\_-\_Adding_constraints_to_prevent_garbage_data.md) | 10 pages | (6 exercises Done!) |
| \[Database:Scraping data from the web\](Database_Scraping_data_from_the_web.md) | X pages | (Text TODO, Slides (Eng)Done!, Videos TODO) |
| \[Database:Exercise - Scraping data from the web\](Database_Exercise\_-\_Scraping_data_from_the_web.md) | 12 pages | (5 exercises Done!) |
| \[Database:Assignment 2 - JOINs and Constraints\](Database_Assignment_2\_-\_JOINs_and_Constraints.md) | 9 pages | (Text Done! Files uploaded to github) |
| \[JavaDB:Introduction to JDBC\](JavaDB_Introduction_to_JDBC.md) | X pages | (Text TODO, Slides Done!, Videos (3 Swedish) Done!) |
| \[JavaDB:Exercise - Introduction to JDBC\](JavaDB_Exercise\_-\_Introduction_to_JDBC.md) | 8 pages | (8 Exercises Done!) |
| \[JDBC forts och SQL injections\](JavaDB_JDBC-INSERT-UPDATE-SQLInjection.md) | X pages | (Text TODO, Slides Done!, Videos (3 Swedish) Done!) |
| \[Exercise - JDBC forts och SQL injections\](JavaDB_Exercise\_-\_JDBC-INSERT-UPDATE-SQLInjection.md) | 11 pages | (5 Exercises Done!) |
| \[JDBC - Prepared statement\](JavaDB_PreparedStatement.md) | X pages | (Text TODO, Slides Done!, Videos (1 Swedish) DONE!) |
| \[Exercise - JDBC - Prepared statement\](JavaDB_Exercise\_-\_PreparedStatement.md) | 5 pages | (8 Exercises) |
| \[COMMIT och ROLLBACK\](JavaDB_Commit\_-\_Rollback.md) | X pages | (Text TODO, Slides Done!, Videos (1 Swedish) Done!) |
| \[Övning - COMMIT och ROLLBACK\](JavaDB_Exercise\_-\_Commit\_-\_Rollback.md) | 9 pages | (5 Exercises Done!) |
| \[Assignment 3\](JavaDB_Assignment\_-\_SQL_injection.md) | X pages | (Text, Slides, Videos, Exercises) |
