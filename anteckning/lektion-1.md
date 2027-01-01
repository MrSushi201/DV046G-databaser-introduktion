# Lektion 1

## 1. Var och varför används databaser?
Databaser utgör en central del av det moderna samhället och används överallt där det finns ett behov att lagra, bearbeta och presentera data.
I vardagslivet kommer vi i kontakt med databaser vid till exempel.

- Kortbetalningar och bankomuttag
- Resebokningar och biblioteketslån
- Tecknande av bilförsäkringar och kursregistrering vid Mittuniversitetet
- Offentliga register som folkbokföringen och körkortsregistret

---

## 2. Från filbaserade system till databasbaserade system
Innan databaser slog igenom användes filbaserade system, där varje applikationsprogram hanterade sina egna filer.
Detta ledde till stora problem med dataredundans (onödig dubbellagring) och databeroende.

År 1970 publicerade E.F. Codd ett matematiskt dokument om hur stora mängder data kan lagras mer effektivt.
Utifrån detta definierades relationsmodellen, vilket lade grunden för utvecklingen av moderna relationsdatabaser.

---

## 3. Centrala begrepp och definitioner
Databas (DB): en samling logiskt relaterad data och en beskrivning av denna data (databasens schema), utformad för att uppfylla en organisations informationsbehov.
Det är en enhetlig lagring som definieras en gång och kan användas samtidigt av många användare.

Databashanterare (DBMS - Database Management System): en samlig program som gör det möjligt att skapa, använda och kontrollera åtkomsten till databaser.
DBMS håller reda på databasens schema - det vill säga vilka tabeller och kolumner som finns samt vilka datatyper som får lagras.

---

## 4. Hur en förfrågan bearbetas i ett DBMS
När en användare vill hämta data ur databsen sker det i fyra steg.

1. Förfrågran: användaren ställer en fråga med hjälp av ett frågespråk (t.ex. SQL)
2. Analys: DBMS tar emot frågan och analyserar vad som ska göras
3. Mappning: DBMS undersöker schemat och mappar från det externa schemat ner till hur data faktiskt lagras fysiskt (det interna schemat)
4. Exekvering: DBMS utför de nödvändiga operationerna och levererar resultatet till användaren

---

## 5. Databasmodeller (implementationsmodeller)
Relationsmodellen: den mest använda databasmodellen idag.
Data och samband representeras uteslutande som tabeller med rader och kolumner.
Tabeller kopplas samman med hjälp av primärnycklar (PK) och främmande nycklar (FK).

Andra modeller: det finns även implementationsmodeller baserade på objektorienterade koncept, såsom objektorienterade databaser och objekt-relationella databaser.

---

## 6. Konceptuell datamodellering: ER-modellen
För att skapa en övergripande beskrivning av verksamhetens information används konceptuella modeller, där ER-modellen (Entity-Relationship) är den vanligaste.
ER-modellen bygger på tre grundpelare:

1. Entitet: ett objekt eller föremål från den verkliga världen som vi vill lagra information om (t.ex. en person eller en postort)
2. Attribut: egenskaper som beskriver en entitet (t.ex. förnamn, efternamn, adress)
3. Samband: kopplingar mellan entiteter (t.ex. att en person "bor på" en Postort, vilket typiskt är ett ett-till-många-samband).

---

## 7. Arkitektur: Klient/Server-modellen

I ett typiskt databassystem delas funktionaliteten upp:

- Klienten: samlar in sökningar och data från användaren, förbereder en SQL-fråga och skickar den över nätvkeret till servern
- Servern: väntar på förfrågningar, bearbetar SQL-frågan mot databasen och skickar tillbaka resultatet till klienten, som i sin tur visar det för användaren.

---

## 8. Introduktion till databaser

I första lektionen kommer vi bekanta oss med några grundläggande databasbegrepp som databasmodell, databasarkitektur, databas och databashanterare.
Vi kommer även kort att ta en titt på den idag mest använda databasmodellen, nämligen relationsmodellen.

---

### 8.1. Var används databaser?
Databaser har under lång tid varit en väldigt viktig del för att klara av vardagslivet i ett modernt samhälle.
Under loppet av en dag kommer många av oss att utföra eller vara involverad i aktiviteter som på något sätt kan sammankopplas med en databas.
Vid alla dessa aktiviteter, och många fler, finnas det ett behov av att lagra relevant data för aktiviteten. 

Databaser används överallt där det finns ett behov av att lagra data och där lagrade data behöver bearbetas, användas eller presenteras på olika sätt.

Det är inte bara stora företag eller organisationer som har behov av att lagra data i databaser.
Även mindre företag, föreningar eller privatperson kan ha nytta av en databas.

Att skapa och lagra data i en databas är inte någon ny företeelse som enbart kan kopplas till den elektroniska tidsåldern.
Redan långt innan datorer fanns var ett vanligt sätt att lagra data, på ett systematiskt sätt, att använda ett så kallat kartotek.
I ett kartotek lagras data oftast på kort av papper som sedan sorterades i alfabetiskt eller numerisk ordning.

Senare, när den tekniska utveckligen gjorde det möjligt för större företag och organisationer att lagra och behandla stora mängder data med en dator, introducerades de så kallade filbaserade systemen.
Dessa system kom helt att ersätta de manuella kartoteken.

---

### 8.2. Filbaserade system
Det som kännetecknar ett filbaserat system är att data lagras i många olika filer och att ett antal olika klientprogram i sin tur använder dessa filer för att utföra diverse tjänster, som att producera rapporter, åt användarna av programmen.

Varje program definierar och styr sina egna data.
Detta är vad vi kan kalla ett decentraliserat system där till exempel varje avdelning i ett företag har sin egen uppsättning av data och program.

Från de filbaserade systemen introducerasdes begrepp som data, fält (field), post (record) och fil (file), vilka beskrivs nedan:

- Data: ett tecken, det vill säga en bokstav, en siffra 0 tills 9 eller en symbol
- Fält: innehåller ett antal tecken som har en viss innebörd. Till exempel ett namn, ett tal, en tidpunkt, en adress
- Post: en uppsättning fält som hör ihop med varandra. Till exempel namn och adress för en viss person
- Fil: ett antal poster som relaterar till varandra på ett naturligt sätt. Till exempel alla medlemmar i en idrottsförening, alla anställda i ett företag, alla produkter i ett lager

En fil är en samling poster som innehåller logiska data.
Varje post består av en logisk uppsättning fält.
Varje fält representerar egenskaper som tillhör objekt från den verkliga världen.

Exempel på innehåll i en fil som lagrar data om medlemmar i en idrottsförening kan se ut så här:

"""
Namn; Adress; Telefon; Födelseår; Sektion
Kalle Svensson; Storgatan 1; 123456; 1977; Innebandy
Maria Bergfors; Trossgränd 11; 070123456; 1994; Curling
"""

---

### 8.3. Begränsningar
Filbaserade system har ett antal begränsningar.
Data ligger ofta isolerade i separata filer och det kan vara svårt att komma åt och kombinera data från olika filer.
Det är även lätt att data dubbellagras, vilket leder till redundans.
Det vill säga att samma data lagras i många olika filer.
Här finns det då stor risk att data blir inkonsistent, den innehåller motsägelser.
Vi uppdatarar data i en fil, men glömmer att uppdatera samma data som finnas lagrat i en annan fil.

En annan begränsning är att definitionen av data, det vill säga innebörden av data definieras i applikationsprogrammet och inte definieras oberoende och separat.
Därmed blir data beroende av programmet för att kunna användas.
Programmet i sin tur är även beroende på hur data i filen lagras.
Vi kan till exempel inte ändra på ordningen av fälten i en post utan att uppdatera programmet samtidigt så att det kan hantera ändringen.

I applikationsprogrammet är möjligheten att bearbeta data på ny olika sätt ofta begränsat.
Vilka olika typer av rapporter som till exempel kan sammanställas av data är fast och behöver slutanvändaren en ny typ av rapport måste ett nytt program utvecklas eller det befintliga uppdateras.

Samma data som lagras i olika filer kan vi inte garantera är kompatibla med varandra.
Data kan vara lagrad i olika filformat och data kanske inte är uppbyggd på exakt samma sätt.
Applikationsprogrammen kunde även vara skrivna i olika programspråk som tolkar och hanterar datatyper på annorlunda sätt.

---

### 8.4. Datababaserade system
För att komma till rätta med de problemen filbaserade system led av utvecklades så småningom databasbaserade system.
1970 skrev E.F. Codd ett dokument i vilket han med matematik beskrev ett sätt att lagra stora mängder data på smartare sätt.
Utifrån detta dokument definierades relationsmodellen, vilekt i sin tur innebar utvecklingen av relationsdatabaserna.

Databaserna ersatte de filbaserade systemen som tekniskt sett är en databas en betydligt mer avancerad lösning.
En databas (DB) kan definieras som en samling av logiska data som hör ihop och en beskrivning av samma data, som avser att uppfylla de informationskrav som finns i en organisation.
En databas är en typ av en enhetlig lagring av data, definierade en gång och som kan användas samtidigt av många olika slutanvändare.

---

### 8.5. Databashanterare
En databashanterare (DBMS, Database Management System) är en samling program som gör det möjligt att skapa och använda databaser samt kontrollera åtkomsten till data på olika sätt.
DBMS håller reda på databasens struktur, vilka tabeller den innehåller (data lagras i tabeller, mer om det senare), vilka kolumner tabellerna innehåller och bilka typ av data vi kan lagra i dessa.
Detta kallas för databasens schema och bestämmer alltså vilka data som kan lagras i databasen.

DBMS är användarens gränssnitt mot databasen och genom DBMS kan användare till exempel ställa olika frågor mot databasen för att söka bland de data som finns lagrat.
Förenklat sett kan en sådan förfrågan gå till så här:

1. En användare efterfrågar data från databasen och ställer en fråga, en sökning i databasen, med hjälp av ett frågespråk (till exempel SQL, Structured Query Language)
2. DBMS tar emot frågan och analyserar den (vad ska göras?)
3. DBMS undersöker schemat och gör en mappning från detta till hur data faktiskt är lagrat rent fysiskt (en mappning mellan de externa schemat ner till det interna schemat)
4. DBMS utför nu de nödvändiga operationerna för att få fram de data som efterfrågades och leverara dessa till användaren

---

### 8.6. Vad innehåller ett DBMS?
En databashanterare innehåller många olika delar och erbjuder många olika tjänster åt slutanvändare.
Ett DBMS innehåller bland annat ett datadefinitionsspråk (DDL, Data Definition Language) och ett datamanipuleringsspråk (DML, Data Manipulation Language).
SQL är ett exempel på båda dessa typer av språk. Det vill säga SQL innehåller både DDL och DML.

DDL använder vi för att definiera databasens struktur, vilka tabeller, kolumner och datatyper med mera som ska användas.
DML använder vi för att komma åt och ändra på data i databasen.
Vi ställer frågor som kan lägga till, uppdatera, ta bort och hämta data från databasen.

Ett DBMS måste också innehålla en systemkatalog i vilken metadata om databasen lagras.
Metadata är data om data, det vill säga data som beskriver annan data.
I databassammanhang innehåller metadata beskrivningar av data som lagras.
Det kan vara namn på själva databaserna, namn på alla tabeller i databaserna, namn på alla attribut/kolumner i tabellerna, vilken datatyp som används, vilka eventuella begränsningar som gäller för data och så vidare.
Information vilka användare som har tillgång till databasen samt vilka data de kommer åt och vad användaren kan göra med detta (läsa, skriva, uppdatera).
Systemkatalogen lagras också som tabeller vilket innebär att det går att ställa frågor till den på samma sätt som till databasens övriga tabeller.
Dessutom måste ett DBMS bestå av mekanismer som stöder dataintegritet, säkerhet, säkerhetskopiering, optimering och mycket annat.

---

### 8.7. Applikationsprogram
DBMS är som sagt användarens gränssnitt mot databasen.
Ofta används en specifikt framtagen applikation, med ett grafiskt användargränssnitt (GUI), för att använda de funktioner DBMS tillhandahåller.
GUI anpassas till de krav som en specifik grupp av slutanvändare har.
En grupp av slutanvändare kan till exempel få information om anställda i företaget medan en annan grupp får information om produkter företaget producerar.

En applikation brukar traditionellt sett inte vara en del av själva DBMS utan är separata applikationer skrivna i ett programmeringsspråk.
Nu för tiden erbjuder faktiskt många DBMS möjligheten att skapa applikationer direkt i DBMS.
En användare kan till exempel skapa applikationer direkt i DBMS som innehåller formulär för att presentera och lägga till data.

Ett annat vanligt sätt att komma åt en databas är via applikationer som körs på en webbserver.
Med hjälp av tekniker som HTML, PHP och ASP med mera kan det grafiska användargränssnittet nås via hemsidor på internet.

Även om applikationer kan användas för att komma åt data i en databas erbjuder okcås DBMS denna möjlighet.
På olika sätt kan vi skapa nya databaser och tabeller samgt lägga till och ta bort data med mera direkt från DBMS.

---

### 8.8. Roller i ett databassystem
I ett databassystem finns ett antal olika grupper av användare.
En databasadministratör (DBA) och dataadministratör (DA) har det fulla tekniska och operativa ansvaret för DBMS.
I hans/hennes arbete kommer följande att vara viktigt:

- Att definiera det konceptuella schemat, att avgöra vilken information som ska lagras i databasen. Detta kallas logiska eller konceptuell databasdesign
- Att definiera det interna schemat, att besluta hur data ska representeras i databasen, så kallade fysisk databasdesign
- Kommunicera med och utbilda slutanvändare. För att få information om vilken typ av data slutanvändarna har behov av att lagra samt lära dem hur applikationerna ska användas
- Att definiera och utföra säkerhets- och integritetskontroller
- Att definiera och utföra rutiner för säkerhetskopiering och återställning av data
- Att övervaka databasens prestanda och säkerställa driften av DBMS

Andra grupper av användare är programmerare av de olika applikationer och givetvis slutanv'ndarna som ska använda databasen.

---

### 8.9. Kontroll av redundant data
Väldigt ofta använder olika applikationer samma data i en databas.
Ett företag kan ha en applikation som hanterar lönerna för de anställda, en annan applikation för att hantera kunder och ännu en för att hantera varje säljares vinst.
Alla dessa applikationer använder data om anställda och kunder.
En databas kan med andra ord användas i ett fleranvändarsystem.
Detta måste hanteras på ett säkert sätt och är en uppgift för DBMS.

Fördelen med att använda ett DBMS är att data om anställda och kunder lagras i bara en databas på ett ställe.
På detta sätt kan vi undvika att data dubbellagras (redundans) och eventuella förändringar som görs i data kommer alla användare av databasen att se direkt.

Ett problem med de filbaserade systemen var att samma data kunde lagras i olika filer, vilket ledde till dataredundans.
Samma data kan finnas i flera olika filer som i sin tur kan innebära att dataintegriteten förloras; samma person har fått två olika telefonnummer i två olika filer.
Hur ska vi säkerställa att samma data uppdateras överallt?
Vad ska hända när vi ta bort data?
Om en säljare avslutar sin anställning på ett företag, vad ska hända med alla kunder säljaren hade?

Frågeställningarna ovan kan vara svåra att hantera sp här i början.
Poängen är att när vi konstruera en databas måste dessa typer av frågeställningar beaktas.
Genom att använda ett DBMS kan vi lättare undvika en del av problemen som nämns ovan.

---

### 8.10. Effektiv hantering av data
En mycket viktig egenskap hos ett DBMS är att de har optimerade algoritmer för att lagra och inte minst söka efter data på det fysiska lagringsmediet.
Ett DBMS kommer alltid att försöka använda det mest snabba och effektiva sättet att hantera data i databasen.
Om du till exempel skapar ett eget filbaserat system, måste du själv skriva dessa algoritmer för att hämta data.
Är du en professionall programmerare kommer du säkert att kunna skriva mycket effektiva sökalgoritmer som kan mäta sig mot de ett DBMS använder.
Att i stället lagra data i en databas är i de flesta fallen en mycket enklare lösning.

---

### 8.11. Structured Query Language
En annan viktig egenskap hos ett DBMS är stödet för ett frågespråk, vanligtvis Structured Quary Language (SQL).
Detta gör det möjligt att komma åt och uppdatera data i databasen på ett relativt enkelt och effektivt sätt.
Om du en gång har lärt sig att använda SQL kan du använda den på olika plattformar så länge DBMS stöder det.
Denna typ av standardiserat frågespråk finns inte bland de traditionella programmeringsspråken.

---

### 8.12. ANSI/SPARC-arkitekturen
ANSI/SPARC är en förkortning för American National Standard Institute / Standard Planning and Requirements Committee och är en arkitektur som användas av många DBMS.
Målet är att separera varje användares vy av databasen från hur databasen fysiskt är implementerad (hur data lagras).
En användare behöver inte känna till hur data är organiserat eller lagras för att använda den.
Om tabellerna i databasen växer i antal kolumner eller rader, ska inte det påverka användarens befintliga vyer av data i databasen.
För att uppnå detta skiljer ANSI/SPARC mellan fysisk och logisk representation av data: fysisk och logisk dataoberoende.

ANSI/SPARC-arkitekturen är indelead i tre nivåer som beskrivs av var sitt schema.
I varje nivå är det samma data som används, men som representeras på olika sätt.
De tre nivåerna är: extern, logisk och intern.
Mellan varje nivå sker det en mappning mellan nivåernas olika scheman.

---

#### 8.12.1. Extern nivå
Detta är den nivå som finns närmast användaren.
Det är användarens syn på databasen.
Denna nivå beskriver endast den del som relevant för varje användare.
En användare har kanske endast åtkomst till del av en tabell, medan en annan användare kommer åt hela tabellen.
En slutanvändare använder något frågespråk för att kommunicera med databasen, vanligtvis SQL.
SQL innehåller två underspråk (Data Sub Language, DSL), Data Definition Language (DDL) och Data Manipulation Language (DML).
Det kan finnas många olika externa vyer av samma data.
Den externa nivån är oberoende av den logiska nivån.
DBA kan göra ändringar i den logiska nivån som kommer att återspeglas i den externa nivån utan att göra några ändringar i den.

---

#### 8.12.2. Logisk nivå
Den logiska (konceptuella) nivån är en koppling mellan den externa nivån och den interna nivån.
Denna nivå reåresenterar alla relationer, attribut, samband, användare, säkerhets- och integritetsregler med mera i databasen.
Det är denna nivå en DBA arbetar med.

---

#### 8.12.3. Intern nivå
Denna nivå representerar det närmaste vi kommer den fysiska lagringen av data.
Denna nivå säger något om hur data lagras i databasen.
Som användare märker man inte så mycket av denna nivå.
Här kan man till exempel ändra och optimera sätt att lagra data på för att uppnå bättre prestanda.
Den interna nivån vet dock inget om hur data i databasen organiseras på till exempel hårddisken i form av diskblock och disksidor.

---

### 8.13. Datamodeller och konceptuell modellering
En datamodell är en integrerad samling av begrepp som beskriver data, förh¨ållandet mellan data och regler som är förknippade med data i en organisation.
Den försöker ge en abstraktion av den verklighet vi vill lagra data om.
Verkligheten är så komplex att den information vi kan lagra i en databas bara kommer att vara en förenkling av den.
Ju bättre informationen är strukturerad, desto lättare är det dock att tillgodogöra sig de möjligheter en databas erbjuder, som sökning och analys av data.
Därför är det bra att ha en klar och tydlig bild över vilken information vi vill ha i databasen.
En datamodell är tänkt att ge en sådan översikt.
I denna kurs är det två datamodeller vi tittar närmare på, nämligen relationsmodellen och Entity-Relationship-modellen (ER-modellen).
Både dessa modeller har vissa gemensamma drag.

Relationsmodellen är till viss del baserad på matematisk mängdlära (relation är den matematiska termen för tabell).
Relationsmodellen är den modell många stora DBMS baseras på och kallas då för relationsdatabashanterare (RDBMS).
Denna modell är en så kallad implementationsmodell, en modell som implementeras (används) av en DBMS.
Relationsdatamodellen beskriver ett sätt att se på data från en logisk synvinkel.
Tre aspekter av data tas upp i modellen: datastrukturer, datamanipulation och dataintegritet.

ER-modellen är andra sidan en så kallad konceptuell datamodell, och används för datamodellering oavsett vilken DBMS vi använder för att förverkliga databasen i.
Vi använder en konceptuell modell för att snabbt och tydligt visa den verklighet vi försöker modellera.
En konceptuell modell måste översätts till den implementationsmodell DBMS använder.

---

### 8.14. Implementationsmodeller
Det finns ett antal olika implementationsmodeller och tidigare var den hierarkiska datamodellen och nätverksmodellen vanliga.
Nu förtiden är dock relationsmodellen som är den mest förekommande implementationsmodellen i en DBMS.

---

#### 8.14.1. Relationsmodellen
Relationsmodellen bygger på begreppet från matematiska relationer.
Data och samband representeras som tabeller och bara tabeller, som alla har ett antal kolumner och rader.

Tabeller kopplas samman med hjälp av primärnycklar och främmande nycklar.

Utöver relationasmodellen finns även databser som använder en implementationsmodell baserad på objektorienterade koncept.
Två exempel är objektorienterade databaser och objekt-relationella databaser.

---

### 8.15. Konceptuella datamodeller
En konceptuell datamodell kan vi använder för att skapa en beskrivning av hur någonting fungerar.
Det finns olika typer av konceptuella modeller, men när vi pratar om databaser är det oftast ER-modellen som används.

---

#### 8.15.1. ER-modellen
ER-modellen innehåller entiteter och samband mellan entiteter.
En entitet är föremål eller objekt från den verkliga världen som vi önksar lagra information om i databasen.

En entitet har vissa egenskaper som representeras genom ett antal attribut.
Traditionellt är dessa verkliga fakta om objektet i verkligheten som efternamn, förnamn, adress och telefonnummer.
Utöver detta kan en entitet delta i en eller flera samband med andra entiteter.

Det är viktigt att skilja mellan entitetstyper och förekomster av entiteter.
En entitet är av en viss entitetstyp.
Entitetstypen säger något om vilka data vi kan lagra, vilka typer av samband som tillåts och hur förekomsterna ska identiferas i databasen.
Förekomsten "Eva Andersson" är av en viss entitetstyp som vi kan kalla "Person".
Förekomsten "217 75" är av en annan entitetstyp som vi kan kalla "Postort".
Mellan dessa entitetstyper tillåts ett samband av typen ett-till-många.
En förekomst av entitetstypen "Person" bor på en viss postort, och en förekomst av entitetstypen "Postort" kan vara hem för många personer.

---

### 8.16. Klient/Server-modellen

Ett vanligt sätt att sätta upp ett satabassystem är att dela upp systemet i en klientdel och en serverdel.
Data lagras i en databas på serverdelen och en eller flera klienter ansluter till servern och hämtar data från denna.
På klienten körs ett program som samlar in data och frågor från användaren, förbereder dem för servern och gör sen en förfrågan (med SQL) till servern.
Servern väntar på förfrågningar från klienter och när en sådan kommer analyserar och bearbetar servern förfrågan och skickar tillbaka ett resultat till servern.
Klienten tar emot resultatet och visar detta för användaren i programmet.

En sådan modell har flera fördelar:

- Klient- och serverdelen kan köras på olika plattformar
- Nätverkstrafiken minskar (jämför med andra modeller). Endast förfrågan och resultat skickas över nätverket
- Klientapplikationer kan skrivas i olika språk och anpassas för olika plattformar
- Datbaasen kan göras åtkomlig för alla och överallt (via till exempel webbläsare och mobiltelefoner)
- Servern kan vara dedikerad till att enbart hantera databasen vilket leder till ökad effektivitet. Det är även enkelt att i efterhand bygga ut servern med nya och bättre hårdvara allteftersom behov uppstå

---