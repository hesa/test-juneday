# TODO

# Kurslitteratur

## Huvudbok - Introduction to databases

Den bok vi kommer syssla mest med är \[Introduction to
Databases\](Introduction_to_Databases.md) där vi lär oss att använda
SQLite3 som databashanterarare och grunderna i språket SQL. Emellertid
är alla övningar, exempel och inlämningsuppgifter skrivna utifrån att vi
använder bash (i t ex Cygwin eller terminalen i Mac OS), så det finns
inslag i schemat som länkar till andra böcker, så som \[Bash
introduction\](Bash-introduction.md).

# Examination

## Inlämningsuppgifter

Det ingår ett antal obligatoriska inlämningsuppgifter i kursen. På dessa
ges endast betyget IG eller G <s>VG</s>.

<s>För att få VG på kursen måste man ha VG på alla
inlämningsuppgifter.</s> (Kontrollera med Vincent.)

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

Lektioner ges med en halvdag (tisdageftermiddagar) i veckan utsträckt
över cirka 10 veckor. Utöver detta förväntas ni lägga minst lika mycket
tid på studier och arbete med inlämningsuppgifter. Vi rekommenderar att
ni ordnar studiegrupper där ni träffas i skolan och arbetar med övningar
och inlämningsuppgifter tillsammans och samlar på er frågor kring moment
som ni inte förstår eller klarar av. Det kommer finnas gott om tid för
laborationer och övningsarbete på lektionstid men för att vara så
effektiva som möjligt är det bra om ni samlar på er frågor som vi kan gå
igenom gemensamt under laborationstillfällena. Det är således ingen bra
idé att arbeta hemifrån under schemalagda arbetspass, eftersom man får
handledning och genomgång av svårigheterna under laborationspassen.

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

## Tisdag den 25/9

### Mål för dagen

Alla ska

- ha installerat SQLite på sina datorer
- ha grundläggande förståelse för begreppen SQL, databas och
  databashanterare
- ha introducerats till bash-skalet
- ha grundläggande förståelse för SELECT-satsen i SQL
- ha förstått upplägget på wikin

### Förberedelser (helst innan dagen - men det är första dagen så...)

Se filmena:

- [Introduktion till databaser](https://vimeo.com/194837636) Längd:
  **16:02** Motsvarande PDF: \[Presentation
  (PDF)\](\_Media_L01_Introduction_to_databases.pdf.md)
- [SQL SELECT Videoföreläsning om att hämta
  data](https://vimeo.com/194837668) Längd: **27.05** Motsvarande PDF:
  \[Föreläsnings-PDF\](\_Media_L02_Retrieving_data.pdf.md)

För er som är osäkra på bash (kommandotolken):

- Using bash: [(eng)](https://vimeo.com/179023407) Längd: 01:52
- File system and bash: [(eng)](https://vimeo.com/172745629) Längd:
  07:36
- Introduktion till Bash [(Swe)](https://vimeo.com/194834650) Längd:
  **14:06**

### Pass 1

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

### Pass 2

Här säkerställer vi att ni har nödvändig programvara i er datormiljö
samt smygstartar med en titt på databaser.

- Introduktion till Cygwin och bash
  - Övningar Bash \[Bash introduction\](Bash_Bash-introduction.md)(om ni
    känner er hemma på Bash, gå direkt till databasövnignen!)
  - Övningar Databas-intro: Ex01 Introduction \[Exercise Introduction to
    databases\](Database_Exercise\_-\_Introduction_to_Databases.md)

Övningarna på första databaskapitlet är egentligen en självtest på lite
terminologi och inte övnignar per se.

### Pass 3

- Föreläsning SQL SELECT (retreiving data) Slide:
  \[Föreläsnings-PDF\](\_Media_L02_Retrieving_data.pdf.md) (23 sidor)
  - Kapitel i databasboken: \[Retrieving data - SQL
    SELECT\](Database_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Övningar SELECT (endast teori) \[Exercise SQL
  SELECT\](Database_Exercise\_-\_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
- Gå igenom SQLite-manualens syntaxdiagram t ex [SELECT
  core](https://www.sqlite.org/syntax/select-core.html)

## Tisdag den 02/10

### Mål för dagen

Alla ska:

- Vara bekväma med att arbeta med textfiler i bash
- Vara bekanta med omdirigering av standardströmmar i bash
- Kunna starta SQLite interaktivt och via omdirigering av strömmar
  - Starta med argument av en databas `sqlite3 my_database`
  - Starta med omdirigering av stdin från fil
    `sqlite3 my_database < my_sql_commands.sql`
  - Starta med en pipe från tidigare kommando
    `cat my_sql_commands | sqlite3 my_database`

### Förberedelser innan denna dag

Tänk på att ju fler som ser filmerna, desto snabbare kan vi köra
föreläsningen och desto bättre frågor har ni att ställa.

***'Bonus:** Här finns ett kompendium om att arbeta i terminalen med
skalet Bash med mera: \[Datorkunskap för
IT-studenter.pdf\](\_Media_Datorkunskap_för_IT-studenter.pdf.md) . Det
kommer att gå att köpa men studenter på Yrgo Webbutvecklare 2018 kan få
PDF-versionen (betaversion) kostnadsfritt att använda som
bredvidläsning.*

Se följande filmer om bash (kanaler på vimeo):

- Bash text files: [(eng)](https://vimeo.com/channels/1172077)
  [(Swe)](https://vimeo.com/channels/1171891)
- Redirection [(eng)](https://vimeo.com/channels/1118493) [Omdirigering
  (Swe)](https://vimeo.com/channels/1171874)

Lista på enstaka filmer att se:

- Grep: [(eng)](https://vimeo.com/179039196) Längd: 2:46
- Sort: [(eng)](https://vimeo.com/179039197) Längd: 1:57
- Zip and unzip: [(eng)](https://vimeo.com/179039195) Längd: 4:26
- Zcat and zgrep: [(eng)](https://vimeo.com/179039193) Längd: 2:24
- Bash - arbeta med textfiler 1/3 [(Swe)](https://vimeo.com/194834575)
  Längd: **10:09**
- Bash - arbeta med textfiler 2/3 [(Swe)](https://vimeo.com/194834548)
  Längd: 8:37
- Bash - arbeta med textfiler 3/3 [(Swe)](https://vimeo.com/194834537)
  Längd: 3:53
- Redirects: [(eng)](https://vimeo.com/179171190) Längd: 6:37
- Redirecting stdin - read from file instead of keyboard:
  [(eng)](https://vimeo.com/179171187) Längd: 6:29
- Bash omdirigering 1/2 [(Swe)](https://vimeo.com/194834524) Längd: 6:06
- Bash omdirigering 2/2 [(Swe)](https://vimeo.com/194834506) Längd: 1:36

Läs igenom följande presentationer (bekanta er med orden)

- Presentation \[Text
  files\](\_Media_02-Lecture-Bash_text_and_text_files.pdf.md)
- Presentation \[Bash - redirecting
  streams\](\_Media_L05-Bash-cygwin-redirecting.pdf.md)

Se följande filmer om SQLite:

- Kom igång med SQLite3 [(Swe)](https://vimeo.com/194837742) Längd:
  **22:56** - Motsvarande presentation (PDF) \[Getting started with
  SQLite3 (Eng)\](\_Media_L03_Getting_started_with_sqlite3.pdf.md)
- Kom igång med SQLite3 Live-kodning
  [(Swe)](https://vimeo.com/194837717) Längd: **16:12**

### Pass 4

Föreläsning:

- \[Text files\](\_Media_02-Lecture-Bash_text_and_text_files.pdf.md) (9
  sidor) och
- \[Bash - redirecting
  streams\](\_Media_L05-Bash-cygwin-redirecting.pdf.md) (12 sidor)

Övningar:

- \[Bash - Text files\](Bash_Bash-Text_files.md) och
- \[Bash - redirection\](Bash_Bash-Redirection.md)

Föreläsning

- \[Getting started with SQLite3
  PDF\](\_Media_L03_Getting_started_with_sqlite3.pdf.md) (13 sidor)

### Pass 5

Resten av dagen vigs åt övnignar i bash och SQLite3

- Övningar \[Exercise - Getting started with
  SQLite\](Database_Exercise\_-\_Getting_started_with_SQLite.md)
  - När ni är klara, se övning nr 9 som ber er att göra om \[SELECT
    övningarna\](Database_Exercise\_-\_Retrieving_rows_of_data\_-\_SQL_SELECT.md)
    fast med en riktig databas denna gång.
- Fortsätt med bashövningarna från förmiddagen om ni blir klara med
  SQLite3-övningen

Bonus för de som vill ha mer om bash:

- Vill ni ha mer bash, se filmerna och gör övningarna här \[Bash
  standard streams\](Bash_Bash-Standard_streams.md)

### Extra

Om vi hinner:

- \[:Media:Lecture-standard-streams-in-bash-etc
  (1).pdf\](\_Media_Lecture-standard-streams-in-bash-etc\_(1).pdf.md)

För referens:

[Typer i MariaDB](https://mariadb.com/kb/en/library/data-types/)

När ni går över till att använda MariaDB så kan ni kolla på länken ovan
för att läsa på vad för typer som finns för kolumner och uttryck i den
databasen. Det är betydligt fler än vad som finns i SQLite3 som används
i denna kurs. Spar länken som referens för framtiden.

Tips till er som kör Atom/Sublime:

Se till att ni kan starta Atom eller Sublime från terminalen. Det
underlättar enormt när ni ska skapa filer i någon katalog. Ni kan då stå
i t ex hemkatalogen och skapa en fil i `databaskurs/` som heter test.sql
på följande vis:

``` Bash
$ atom databaskurs/test.sql
```

I exemplet ovan, så startar atom och skapar filen på rätt ställe när ni
sparar. Om filen redan finns (t ex nästa dag när ni vill fortsätta med
filen), så öppnas atom med den filen uppe för redigering. Samma gäller
Sublime.

För att detta ska vara möjligt, så måste ni ha sökvägen till atom eller
sublime i er PATH. Det är lite olika hur man sätter PATH i Windows med
Cygwin, Windows med Ubuntu for windows och i Mac OS. Konsultera en
klasskamrat, en lärare eller en sökmotor för att ta reda på hur man gör.
Vi har en del information på sidan \[Editor\](Editor.md).

## Tisdag den 09/10

### Mål för dagen

Alla ska:

- Ha grundläggande kunskaper i att förändra data med SQL:
  - UPDATE - uppdatera kolumner i rader
  - DELETE - radera rader
  - INSERT - lägga till nya rader
- Vara medvetna om inlämning 01

### Förberedelser

Se följande filmer:

- SQL UPDATE - Ändra data [(Swe)](https://vimeo.com/194837803) Längd:
  **10:24** Motsvarande föreläsnings-PDF \[Changing Data - SQL UPDATE
  (Eng)\](\_Media_L04_Changing_data.pdf.md)
- SQL UPDATE - Ändra data livekodning
  [(Swe)](https://vimeo.com/194837826) Längd: **14:21**
- SQL DELETE - Radera rader av data [(Swe)](https://vimeo.com/194838245)
  Längd: 07:02 Motsvarande föreläsnings-PDF \[Deleting data - SQL DELETE
  (Eng)\](\_Media_L05_Deleting_data.pdf.md)
- SQL DELETE - Radera rader av data livekodning
  [(Swe)](https://vimeo.com/194838268) Längd: **17:02**
- Databaser 06 - SQL - INSERT - Lägga till rader med data
  [(Swe)](https://vimeo.com/194838309) Längd: 06:49 Motsvarande
  föreläsnings-PDF \[(Eng)\](\_MEDIA_L06_Adding_new_data.pdf.md)
- Databaser 06 - SQL - INSERT - Lägga till rader med data livekodning
  [(Swe)](https://vimeo.com/194838331) Längd: **12:29**

### Pass 6

- Föreläsning - PDF: \[Changing Data - SQL
  UPDATE\](\_Media_L04_Changing_data.pdf.md) (10 sidor)
  - Kapitel i databasboken: \[Changing rows of data - SQL
    UPDATE\](Database_Changing_rows_of_data\_-\_SQL_UPDATE.md)
- Övningar SQL UPDATE: \[Exercise - Changing rows of data - SQL
  UPDATE\](Database_Exercise\_-\_Changing_rows_of_data\_-\_SQL_UPDATE.md)

### Pass 7

- Föreläsning - PDF: \[SQL DELETE\](\_Media_L05_Deleting_data.pdf.md) (6
  sidor)
  - Kapitel i databasboken \[Deleting rows of data -SQL
    DELETE\](Database_Deleting_rows_of_data\_-SQL_DELETE.md)
- Övningar SQL DELETE: \[Exercise - Deleting rows of data -SQL
  DELETE\](Database_Exercise\_-\_Deleting_rows_of_data\_-SQL_DELETE.md)

### Pass 8

- Föreläsning - PDF: \[SQL INSERT\](\_MEDIA_L06_Adding_new_data.pdf.md)
  (5 sidor)
  - Kapitel i databasboken \[Adding rows with new data - SQL
    INSERT\](Database_Adding_rows_with_new_data\_-\_SQL_INSERT.md)
- Övningar INSERT: \[Exercise - Adding rows with new data - SQL
  INSERT\](Database_Exercise\_-\_Adding_rows_with_new_data\_-\_SQL_INSERT.md)
- Presentera/påminn om \[Assignment 1 - The
  basics\](Database_Assignment_1\_-\_The_basics.md) - **Deadline
  22/10**. Eleverna uppmuntras sätta fart med den.

### Övrigt

- Handledning Assignment 1

## Tisdag den 16/10

### Pass 9

Genomgång inför inlämning 1 och snabb repetition för dem som vill,
arbete med inlämning 1 för övriga.

Avklarade kapitel och ämnen som ingår i inlämning 1:

- SELECT
- UPDATE
- DELETE
- INSERT
- Create table from file using redirect

OBS! Deadline är nästa pass! Ni kommer behöva arbeta även under dagarna
inför nästa pass. Sätt igång med inlämning 1 så fort ni kan.

## Måndag den 22/10 kl 23.55

Deadline inlämning 1. Inga lektioner (det är ju måndag!).

## Tisdag den 23/10

### Mål för dagen

Alla ska

- Vara medvetna om inlämning 2
- Känna till grunderna för SQL JOIN

### Förberedelser

Se:

- Databaser 07 - Koppla ihop data från tabeller som hör ihop
  [(Swe)](https://vimeo.com/194838371) Längd: **24:08** - Motsvarande
  föreläsnings-PDF: \[Related data in related tables
  (Eng)\](\_Media_L07_Related_data_in_related_tables.pdf.md)

### Pass 10

- Föreläsning om JOIN \[Related data in related tables
  (Eng)\](\_Media_L07_Related_data_in_related_tables.pdf.md) (15 sidor)
  - Kapitel i databasboken: \[Combining rows of data from related
    tables - SQL
    JOIN\](Database_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md)
- Övningar \[SQL
  JOIN\](Database_Exercise\_-\_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md)

### Pass 11

- Fortsätt med Övningar
  \[JOIN\](Database_Exercise\_-\_Combining_rows_of_data_from_related_tables\_-\_SQL_JOIN.md)

## Tisdag den 30/10

### Filmer att se innan denna dag

- Constraints - Begränsningsvillkor 1/2
  [(Swedish)](https://vimeo.com/194838411) längd: **12:25**
- Constraints - Begränsningsvillkor 2/2
  [(Swedish)](https://vimeo.com/194838444) längd: **12:23**

Läs igenom:

- Slides for the Constraints lecture and films: \[(English
  PDF)\](\_Media_L08_Constraints.pdf.md)

Frivillig läsning: Ni kommer använda MariaDB i kommande kurser. Vissa
saker skiljer sig lite från SQLite. Här är lite extra läsning som ni kan
gå tillbaka till i kommande kurser!

- \[MariaDB constraints
  triggers\](Database_MariaDB_constraints_triggers.md) (ni behöver inte
  förstå allt, men läs igenom det)
- \[Enum in MariaDB\](Database_MariaDB_Enum.md) (ni behöver inte förstå
  allt, men läs igenom det)

### Pass 12

- Föreläsning \[Constraints\](\_Media_L08_Constraints.pdf.md) (23 sidor)
  - Kapitel i databasboken: \[Adding constraints to prevent garbage
    data\](Database_Adding_constraints_to_prevent_garbage_data.md)
- Övningar begränsningsvillkor (constraints): \[Exercise - Adding
  constraints to prevent garbage
  data\](Database_Exercise\_-\_Adding_constraints_to_prevent_garbage_data.md)
- Föreläsning \[Short presentation on CREATE TABLE syntax
  (PDF)\](\_Media_Extra-lecture-Create-table.pdf.md) (5 sidor) Hur
  skapar man egentligen egna tabeller? - en kort introduktion med
  vidareläsningslänkar
- Bonusföreläsning (om vi hinner) \[Simulating enum types in SQLite as a
  form of constraint (PDF/extra
  lecture)\](\_Media_DB_SQLite-Simulating_enums.pdf.md) (6 sidor)

### Om tid finns över och intresse hos eleverna finns

För referens: Ni kommer använda MariaDB i kommande kurser. Här är lite
referensmaterial för sådant som skiljer sig lite mellan SQLite och
MariaDB vad gäller constraints:

- Läsning för referens: \[MariaDB constraints
  triggers\](Database_MariaDB_constraints_triggers.md) hur man använder
  constraints i MariaDB
- Läsning för referens: \[Enum in MariaDB\](Database_MariaDB_Enum.md)
  hur man använder Enum i MariaDB

## Tisdag den 6/11

### Mål för dagen

Alla ska

- Vara bekanta med hur man kan skrapa data från en webbsida
- Hur man kan lagra sådan data i en databas
- Ha kommit igång med inlämning 2 (scraping data ingår inte i den)

### Föreberedelser

- [Databaser - utvinna data från
  webben](https://vimeo.com/channels/1188415) "Scraping data"
  - Fyra filmer i kanalen ovan. Längd på filmerna: 7:22 + 5:49 + 6:23 +
    7:51

### Pass 13

Föreläsning Scraping data - an example with municipalities
\[Föreläsnings-PDF\](\_Media_L09_Municipal_example.pdf.md) (26 sidor)

- Vi visar hur man kan hämta data från en webbsida och med lite
  bash-kunskaper skapa en databas med data från webbsidan.

### Pass 14

- Övningar \[Scraping data from the
  web\](Database_Exercise\_-\_Scraping_data_from_the_web.md) Hämta
  TV-tablå från tv.nu

### Kapitel i databasboken

- \[Scraping data from the web\](Database_Scraping_data_from_the_web.md)
- \[Exercise - Scraping data from the
  web\](Database_Exercise\_-\_Scraping_data_from_the_web.md)

### Presentation assignment 2

- Länk till inlämningsuppgiften: \[Assignment 2 - JOINs and
  Constraints\](Database_Assignment_2\_-\_JOINs_and_Constraints.md)
  (Deadline 6/12)

Handledning och frågor om uppgiften.

## Tisdag den 13/11

### Mål för dagen

- Vi är i princip klara med "all" teori kring databaser, så denna dag är
  mer fördjupning - så ett mål är att ni ska känna er fördjupade
- Att ni har reflekterat lite om problemlösning
- Att ni har en överblick över extramaterialet vi skrivit för er, som
  visar på vissa skillnader mellan MariaDB/MySQL och SQLite
- Att ni har koll på grunderna i HTTP
- Att ni har sett kod som via PHP läser in data från en databas och
  presenterar dessa data som HTML
- Att alla har koll på inlämning 2 och vad den kräver och innebär (säg
  till annars!!!)

### Pass 15

- Get a random value from an array in PHP
  - \[Slides - Getting random value from
    array\](\_Media_Get_a_random_value_from_an_array.pdf.md)
  - \[Code example\](PHP_Get_random_value_from_array.md)
- Introduktion till MariaDB infor kommande kurser
  - \[Getting started with
    MariaDB\](\_Media_Getting_started_with_MariaDB.pdf.md) (18 sidor) -
    Extra material for students/readers who wish to learn also a little
    about MariaDB/MySQL (examineras inte, Bonus!)
  - Overview of extra pages with comparisons between SQLite3 and MariaDB
- \[Introduktion till HTTP\](HTTP.md), Kopplingen Databas och webb osv
  (ingår inte i inlämningsuppgiften, examineras inte - Bonus!)
  - HTTP - \[Slides - introduction to
    HTTP\](\_Media_Introduction_to_HTTP.pdf.md)
    - [Vimeo channel (5 videos)](https://vimeo.com/channels/1317674)
    - \[examples and exercises\](HTTP\_-\_Exercises.md)
    - Elever: Ni ska installera libwww-perl och köra HEAD GET POST osv.
      Även telnet och curl kan vara användbart.
  - Vi visar kod igen för koppa upp sig mot en databas från SQLite3
    - Källkod finns här:
      [Github](https://github.com/progund/web-misc/tree/master/php/systemet)
  - Övning: Skriv en databas med några tabeller och värden. Skriv en
    PHP-sida som visar tabellernas innehåll som HTML
  - Övning (överkurs): Skriv ett formulär som låter användaren ge några
    kriterier för databasfrågan
  - Övning (överkurs): Gör så att php-sidan inte är känslig för
    SQL-injections

### Angående inlämning 2

- Chans att jobba med inlämning 2 samt ställa frågor
- Moduler avklarade: RELATIONER, CONSTRAINTS,MUNICIPAL EXAMPLE DATABASE
  (Scraping)
- Inlämning 2 heter: \[Assignment 2 - JOINs and
  Constraints\](Database_Assignment_2\_-\_JOINs_and_Constraints.md)
- *Inlämningsuppgiften innehåller delar från alla SQL-kapitel* **men
  inte PHP-DB**

## Tisdag den 20/11

- To be decided - Kom gärna med önskemål!

### Filmer att se innan denna dag

- Inga ännu

### Eventuellt

- Förslag: Upphovsrätt och licenser (t ex för fri programvara/open
  source)
- Förslag: Ni får en databas med systembolagets alla produkter från
  lärarna. Ni skriver en PHP-sida som presenterar produkterna i en
  tabel.
  - Överkurs: Man ska kunna filtrera produkterna på t ex max pris
- \[Föreläsning SQL-Injections\](\_Media_L12_PreparedStatement.pdf.md)
  (PDF)
- Övningar SQL-Injections - Länk till övningskapitlet: TODO: skriv
  övningar i SQL injections som inte är Java-specifika!
  - Finns ett proof-of-concept för PHP med SQL-injection vulnerability
    [Github.com](https://github.com/progund/web-misc/tree/master/php/sql-injection)

## Måndag 26/11 Deadline Assignment 2

Inga lektioner (det är ju måndag) men glöm inte bort att deadline för
assignment 2 är idag kl 23.55!

## Tisdag den 27/11

\[Reflektionsinlämningsuppgiften\](\_Media_Reflektionsuppgift_YRGO_Webbutvecklare_databaser_2018.pdf.md).
Deadline 6/12. Ursäkta att det dröjde.

### Några exempel på php mm

Här är några korta exempel (kan komma att ändras, förbättras eller
läggas till fler):

- Upload image (litet exempel med många brister men ett exempel ändå)
  samt litet skript som gör POST av fil med curl till php-skriptet
  - [image-upload på vår
    github](https://github.com/progund/web-misc/tree/master/php/image-upload)
  - Läs: [php.net - file-upload post
    method](http://php.net/manual/en/features.file-upload.post-method.php)
- Litet login-exempel med många brister (bara för att visa er hur man
  kan använda script) - databasen har lösenord i klartext ;-)
  - [create-user-login på vår
    github](https://github.com/progund/web-misc/tree/master/php/create-user-login)
    Kollar om användaren redan finns, login kollar om användarnamn och
    lösenord stämmer, några skript också
- Litet image processing-exempel (imagemagick) för att skapa thumbnails
  av stora bilder, skapa HTML från bash
  - [image-processing på vår
    github](https://github.com/progund/web-misc/tree/master/image-processing)
  - Se även PHP-versionen av imagemagick:
    [PHP.net](http://php.net/manual/en/imagick.examples-1.php)

## Översikt, material

<table>
<thead>
<tr>
<th style="text-align:left;"><p>Kapitel</p></th>
<th style="text-align:right;"><p>Antal sidor<br />
(vid utskr)</p></th>
<th style="text-align:left;"><p>Artefakter</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>[Database:Introduction to
Databases](Database_Introduction_to_Databases.md)</p></td>
<td style="text-align:right;"><p>3 pages</p></td>
<td><p>(Text: 3 pages, Slides: 8 pages, Swedish Video: 16
minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Introduction to
Databases](Database_Exercise_-_Introduction_to_Databases.md)</p></td>
<td style="text-align:right;"><p>3 pages</p></td>
<td><p>5 Exercises</p></td>
</tr>
<tr>
<td><p>[Database:Retrieving rows of data - SQL
SELECT](Database_Retrieving_rows_of_data_-_SQL_SELECT.md)</p></td>
<td style="text-align:right;"><p>2 pages</p></td>
<td><p>(Text TODO, Slides: 23 pages, Video: 27 minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Retrieving rows of data - SQL
SELECT](Database_Exercise_-_Retrieving_rows_of_data_-_SQL_SELECT.md)</p></td>
<td style="text-align:right;"><p>3 pages</p></td>
<td><p>7 Exercises</p></td>
</tr>
<tr>
<td><p>[Database:Getting started with
SQLite](Database_Getting_started_with_SQLite.md)</p></td>
<td style="text-align:right;"><p>2 pages</p></td>
<td><p>(Text TODO, Slides: 13 pages, 2 Swedish Videos: 23 + 16
minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Getting started with
SQLite](Database_Exercise_-_Getting_started_with_SQLite.md)</p></td>
<td style="text-align:right;"><p>7 pages</p></td>
<td><p>10 Exercises</p></td>
</tr>
<tr>
<td><p>[Database:Changing rows of data - SQL
UPDATE](Database_Changing_rows_of_data_-_SQL_UPDATE.md)</p></td>
<td style="text-align:right;"><p>2 pages</p></td>
<td><p>(Text TODO, Slides: 10 pages, Swedish Video: 24 minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Changing rows of data - SQL
UPDATE](Database_Exercise_-_Changing_rows_of_data_-_SQL_UPDATE.md)</p></td>
<td style="text-align:right;"><p>4 pages</p></td>
<td><p>6 Exercises</p></td>
</tr>
<tr>
<td><p>[Database:Deleting rows of data -SQL
DELETE](Database_Deleting_rows_of_data_-SQL_DELETE.md)</p></td>
<td style="text-align:right;"><p>2 pages</p></td>
<td><p>(Text TODO, Slides: 6 pages, Swedish Video: 7 minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Deleting rows of data -SQL
DELETE](Database_Exercise_-_Deleting_rows_of_data_-SQL_DELETE.md)</p></td>
<td style="text-align:right;"><p>4 pages</p></td>
<td><p>5 Exercises</p></td>
</tr>
<tr>
<td><p>[Database:Adding rows with new data - SQL
INSERT](Database_Adding_rows_with_new_data_-_SQL_INSERT.md)</p></td>
<td style="text-align:right;"><p>2 pages</p></td>
<td><p>(Text TODO, Slides: 5 pages, 2 Swedish Videos: 7 + 12
minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Adding rows with new data - SQL
INSERT](Database_Exercise_-_Adding_rows_with_new_data_-_SQL_INSERT.md)</p></td>
<td style="text-align:right;"><p>7 pages</p></td>
<td><p>7 Exercises</p></td>
</tr>
<tr>
<td><p>[Database:Assignment 1 - The
basics](Database_Assignment_1_-_The_basics.md)</p></td>
<td style="text-align:right;"><p>8 pages</p></td>
<td><p>(Text Done! Files uploaded to Github.com Done!)</p></td>
</tr>
<tr>
<td><p>[Database:Combining rows of data from related tables - SQL
JOIN](Database_Combining_rows_of_data_from_related_tables_-_SQL_JOIN.md)</p></td>
<td style="text-align:right;"><p>2 pages</p></td>
<td><p>(Text TODO, Slides: 15 pages, Video: 24 minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Combining rows of data from related tables -
SQL
JOIN](Database_Exercise_-_Combining_rows_of_data_from_related_tables_-_SQL_JOIN.md)</p></td>
<td style="text-align:right;"><p>11 pages</p></td>
<td><p>12 exercises</p></td>
</tr>
<tr>
<td><p>[Database:Adding constraints to prevent garbage
data](Database_Adding_constraints_to_prevent_garbage_data.md)</p></td>
<td style="text-align:right;"><p>2 pages</p></td>
<td><p>(Text TODO, Slides: 23 pages (English), 2 Videos: 12 + 12
minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Adding constraints to prevent garbage
data](Database_Exercise_-_Adding_constraints_to_prevent_garbage_data.md)</p></td>
<td style="text-align:right;"><p>10 pages</p></td>
<td><p>6 exercises</p></td>
</tr>
<tr>
<td><p>[Database:Scraping data from the
web](Database_Scraping_data_from_the_web.md)</p></td>
<td style="text-align:right;"><p>2 pages</p></td>
<td><p>(Text TODO, Slides: 26 pages, 4 Videos: 7 +6 + 6 + 8
minutes)</p></td>
</tr>
<tr>
<td><p>[Database:Exercise - Scraping data from the
web](Database_Exercise_-_Scraping_data_from_the_web.md)</p></td>
<td style="text-align:right;"><p>12 pages</p></td>
<td><p>5 exercises</p></td>
</tr>
<tr>
<td><p>[Database:Assignment 2 - JOINs and
Constraints](Database_Assignment_2_-_JOINs_and_Constraints.md)</p></td>
<td style="text-align:right;"><p>9 pages</p></td>
<td><p>(Text Done! Files uploaded to github)</p></td>
</tr>
<tr>
<td><p><strong>Totalt antal</strong></p></td>
<td style="text-align:right;"><p><strong>97</strong> text pages</p></td>
<td><p>9 slides of totally <strong>129</strong> pages, 15 videos of
totally <strong>207</strong> minutes,<br />
9 exercise chapters with a total of 63 exercises</p></td>
</tr>
</tbody>
</table>
