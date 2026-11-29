# Lektion 3

## Inledning

En lyckad databaslösning är starkt beroende av korrekt organiserad data och genomtänkt planering redan från start.
Med hjälp av en konceptuell datamodell kan vi identifiera de viktigaste byggstenarna (entitetstyperna) och förstå hur de hänger ihop (relationerna) i den verklighet vi vill beskriva.
Ett ER-diagrma (Entitity-Relationship) hjälper oss att visualisera denna modell genom att tydligt visa strukturen, de olika sambanden och vilka egenskaper (attribut) som behövs.

I den här lektionen går vi igenom grunderna i ER-modellering.
Du kommer att lära dig hur du översätter affärsregler till diagram och hur dessa diagram i sin tur översätts till ett korrekt relationsschema i en databas.

Vi rekommenderar att du använder det kostnadsfria verktyget draw.io för att rita dina diagram, men det går självklart bra att vnända annan programvara om du föredrar det.
Du får välja mellan att rita enligt Chen-notation (som används i kursboken Databasteknik) och UML-notation (Unified-Modeling-Language).
Kursmaterialet finns publicerat i två separata versioner.

Lektionens inlämningsuppgift ska lösas i samma grupp som i inlämningsuppgift 2.

## Konceptuell datamodellering

Relationsmodellen beskriver data i databasen som en uppsättning relationer (tabeller).
Sambanden mellan raderna i relationerna baseras på referensintegritet (främmande nycklar).
I större projekt, som omfattar ett stort antal relationer, kommer det dock att vara svårt att skapa en fullständig databas bara med hjälp av tillvägagångssättet relationsmodellen ger oss.
Därför finns det så kallade konceptuella datamodeller vi kan använda oss av i stället. Det är mycket lättare att använda dessa konceptuella datamodeller för att representera mycket komplexa verkligheter vi önskar att lagra data om.

De mest populära konceptuella modelleringstekniken är baserad på Entity-Relationship-modellen (ER-modellen).
Det är viktigt att känna till att konceptuella datamodeller är helt oberoende av vilken DBMS vi väljer att implementera databasen i och vilken plattform samt hårdvara som väljs för att köra DBMS på.
Det spelar ingen roll om databasen kommer att implementeras på en PC, arbetsstation eller UNIX-dator.
Teoretiskt är detta mycket viktigt, eftersom vi väljer arkitekturen, RDBMS och OS baserat på storleken på databasen, användning och komplexitet.
Men tyvärr verkar det som många företag i praktiken väljer först den fysiska miljön som plattform och verktyg, innan de lär sig att använda den och för vilket ändamål.

Datamodellering ger självklart inte ett fullständigt svar på alla sådana faktorer, men det visar åtminstone komplexiteten i databasstrukturen.
En datamodell kan också säga något om storleken av databasen: hur många entitetestyper som måste användas och hur många entiteter av varje typ ska lagras?

ER-modellen är nära knuten till relationsmodellen, eftersom de båda modellerna använder vissa begrepp som är lika.
En ER-modell skulle dock även kunna användas för att konstruera andra typer av databaser, till exempel en objektorienterad databas.

## Varför ER-diagram är viktiga

Många har ofta svårt med att förstå varför det är så viktigt att konstruera ER-diagram.
Vissa föredrar i stället att uforma tabellerna direkt i den databashanterare som ska användas.
Anledningen till detta kan vara bristen på förståelse av följande två punkter:

- Verkligheten som ska avbildas saknar komplexitet
- Många tror att ER-modellering är alltför abstrakt. De kan inte föreställa sig verkligheten i abstrakta termer. De föredrar tydliga uppgifter där lösningen redan är synliga

En förutsättning för att skapa ett bra ER-diagram får vi om verkligheten som modelleras är så komplex att den är svår att förklara för någon utomstående hur den fungerar.
Då kan ett ER-diagram användas vid kommunikationen mellan uppdragsgivaren och systemutvecklarna.
Därför är det en fördel att känna till datamodellering även om man du aldrig kommer att utveckla ett databassystem själv.

Poängen med att skapa ER-diagram är inte att göra utvecklingen av databaser mer komplex.
Snarare tvärtom.
Genom att lära dig ER-modellering kommer du att få det lättare att utveckla en bra databas med databasstrukturen i åtanke.

## Entitetstyper och entiteter

En entitetstyp är en abstraktion av ett koncept, en sak, en person eller ett föremål i den verklighet vi vill modellera.
För att bli en entitetstyp måste den ha en klar avgränsning i problemdomänen och uppfattas ha en självständig existens.

När man läser en textuell beskrivning av ett system representeras entitetstyperna nästan alltid av substantiv.
Entitetstyper står sällan isolerade, utan samspelar och har relationer med andra entitetstyper.

En entitetstyp fungerar som en gemensam mall eller ritning för en hel grupp av föremål från den verkliga världen som delar exakt samma egenskaper, vilka vi kallar attribut.

I en ER-modell är det alltid entitetstyperna vi beskriver och ritar ut, inte de enskilda föremålen.
En entitet är en specifik, unik förekomsts eller "instans" av en entitetstyp.
Alla konkreta föremål som har samma uppsättning attribut tillhör samma entitetstyp.

Sambandet mellan en entitetstyp och dess unika entiteter.
Ibland har entiteter inom samma grupp olika roller i verkligheten, vilket gör att de behöver delas upp.
Olika entiteter kan till exempel ha olika roller som kräver unik information.

I en utökad ER-modell kan vi hantera detta genom att skapa subtyper (undergrupper) till en gemgensam supertyp.
Detta koncept är identiskt med arv inom objektorienterad programmering, där subtyperna ärver alla gemensamma attribut från supertypen men har egna unika egenskaper.

När vi ritar ER-diagram är det enbart entitetstyperna vi ritar, aldrig de enskilda entiteterna.
Symbolen för en entitetstyp är en rektanel där namnet på entitetstypen skrivs med sotr begynnelsebokstav i singular.

### Svaga och starka entitetstyper

En stark entitetstyp har en helt självständig existens och är inte beroende av några andra entitetstyper i modellen för att kunna existera.
Den identifieras alltid av en egen, unik primärnyckel.
När vi ritar ER-diagram med UML-notation markeras detta genom att vi skriver {PK} direkt efter det attribut som utgör nyckeln.

En entitetstyp översätts till en tabell i relationsmodellen.

Entitetstyp (PK, attribut1, attribut2, ..., attributN).

En svag entitetstyp är helt beroende av en eller flera andra entitetstyper för sin existens och sin identitet.
