# Lektion 4 - ER-modellering 2

## Super- och subentitetstyper

I en datamodell kan det finnas attribut som endast är relevanta för vissa entiteter av en entitetstyp.
Det kan också finnas samband där endast vissa av entiteterna ska kunna delta.
I sådana fall kan entitetstypen delas upp i en eller flera mer specialiserade entitetstyper.
På så sätt kan dessa skillnader och begränsningar uttryckas explicit i ett ER-diagram.

En superentitetstyp är en generell entitetstyp som beskriver de attribut och samband som är gemensamma för flera mer specialiserade entitetstyper.
En subentitetstyp är en specialisering av en superentitetstyp och kan ha egna attribut och delta i samband som inte gäller för alla entiteter i superentitetstypen.
En subentitetstyp ärver samtidigt de attribut och samband som definieras för superentitetstypen.

Att utgå från flera entitetstyper med gemensamma egenskaper och identifiera en gemensam superentitetstyp kallas generalisering.
Den motsatta processen, att utgå från en mer generell entitetstyp och identifiera mer specifika subentitetstyper, kallas specialisering.

I UML-notation visas en superentitetstyp och dess subentitetstyper som separata entitetstyper, där relationen mellan dem representeras med en generalisering.
Generaliseringen visas som en linje med en ofylld triangel som pekar mot superentitetstypen.

---

### Generalisering och specialisering

Generalisering och specialisering är två olika processer för att identifiera och organisera super- och subentitetstyper.
Processerna leder till samma typ av struktur, men utgår från olika perspektiv.

---

#### Specialisering

Vid specialisering utgår vi från en generell entitetstyp och identifierar grupper av entiteter med egenskaper som skiljer de från övriga entiteter.
Dessa grupper representeras som subentitetstyper till den ursprungliga superentitetstypen.
Specialisering är därför en top-down process, där en generell entitetstyp delas upp i mer specifka entitetstyper.

---

#### Generalisering

Vid generalisering utgår vi i stället från flera entitetstyper och identifierar attribut och samband som är gemensamma för de.
De gemensamma egenskaperna samlas i en ny superentitetstyp, medan de ursprungliga entitetstyperna blir subentitetstyper.
Generalisering är därför en bottom-up process, där flera specifika entitetstyper förenas genom en mer generell entitetstyp.

När en superentitetstyp och dess subentitetstyper har identifierats placeras de gemensamma attributen och sambanden i superentitetstypen.
Attribut och samband som endast gäller för en viss subentitetstyp placeras i den aktuella subentitetstypen.
Det minskar onödig upprepning och gör det tydligare vilka egenskaper som gäller generellt och vilka som endast gäller för vissa typer av entiteter.

I UML-notation visas generaliseringen med heldragna linjer och en ofylld triangel som pekar mot superentitetstypen.
Subentitetstyperna ansluts till generaliseringen och placeras vanligtvis under superentitetstypen.
Denna symbol visar att subentitetstyperna är mer specifika varianter av superentitetstypen.

I UML används ofta begreppen superklass och subklass för denna struktur.
I detta lektionsmaterial används i stället superentitetstyp och subentitetstyp för att tydliggöra att diagrammet beskriver en datamodell.

---

#### Restriktioner vid generalisering och specialisering

Vid generalisering och specialisering kan olika restriktioner användas för att ange hur entiteter i en superentitetstyp får tillhöras dess subentitetstyper.
Restriktioner beskriver dels om en entitet får tillhöra flera subentitetstyper samtidigt, dels om varje entitet måste tillhöra någon av subentitetstyperna.

Dessa två typer av restriktioner är oberoende av varandra och kan kombineras.

---

#### Disjunkt restriktion

En disjunkt restriktion innebär att en entitet i superentitetstypen får tillhöra HÖGST en av subentitetstyperna.

Om Person exempelvis har subentitetstyperna Kund, Anställd, och Aktieägare innebär en disjunkt restriktion att samma person inte samtidigt kan tillhöra flera av dessa subentitetstypern.

---

#### Överlappande restriktion

En överlappande restriktion innebär att en entitet i superentitetstypen får tillhöra flera subentitetstyperna samtidigt.

En Person kan exempelvis vara både Kund och Anställd eller både Anställd och Aktieägare.

---

#### Fullständig restriktion

En fullständig restriktion innebär att varje entitet i superentitetstypen måste tillhöra minst en av subentitetstyperna.

Om specialiseringen av Person är fullständig måste alltså varje Person vara Kund, Anställd och Aktieägare, eller tillhöra flera av dessa om specialiseringen samtidigt är överlappande.

---

#### Partiell restriktion

En partiell restriktion innebär att en entitet i superentitetstypen inte behöver tillhöra någon av subentitetstyperna.

Det kan därför finnas en Person som varken är Kund, Anställd eller Aktieägare.

De två typerna av restriktioner kan kombineras, vilket ger fyra möjliga kombinationer.

---

#### Mer generellt kring restriktionerna

| --- | Disjunkt | Överlappande |
| Partiell (incomplete) | Tillhör 0 eller 1 subentitetstyp | Tillhör 0 till flera subentitetstyper |
| Fullständig (complete) | Tillhör exakt 1 subentitetstyp | Tillhör 1 till flera subentitetstyper |

Exempel på olika kombinationer av restriktioner

- Disjunkt och partiell: Ett fordon kan inte vara både en personbil och en lastbil samtidigt (disjunkt). Däremot kan det finnas andra fordon i registret, som motorcyklar eller släpvagnar, som inte tillhör någon av de angivna subentitetstyperna (partiell)

- Överlappande och partiell: En person på ett universitet kan vara enbart student, enbart anställd, eller både student och anställd samtidigt (överlappande). Dessutom kan personen vara en utomstående gästföreläsare eller alumn som varken är student eller anställd (partiell)

- Disjunkt och fullständig: En betalning i systemet kan inte genomföras med två metoder samtidigt (disjunkt), och det finns inga "ospecificerade" betalningar utan ett betalningssätt (partiell)

- Överlappande och fullständig: På en marknadsplats (som Blocket eller Tradera) måste en registrerad användare antingen kunna köpa eller sälja för att kontot ska fylla någon funktion (fullständig), men samma person kan agera både köpare och säljare samtidigt (överlappande)

---

#### Exempel

Ett exempel är där Person är superentitetstyp och Lärare, Elev och Förälder är subentitetstyper.
De attribut som är gemensamma för alla personer definieras i Person, medan attribut som endast är relevanta för en viss subentitetstyp definieras där.

Specialiseringen i exemplet är partiell och överlappande.
Den är partiell eftersom det kan finnas personer som varken är Lärare, Elev eller Förälder.
Den är överlappande eftersom samma person kan tillhöra flera subentitetstyper samtidigt, exempelvis vara både Lärare och Förälder.

Genom att samla de gemensamma attributen i Person behöver samma information inte definieras på nytt i varje subentitetstyp.
Samtidigt kan varje subentitetstyp innehålla de attribut och samband som endast är relevanta för den typen.

---

#### Översättning till relationsmodellen

När ER-modellen översätts till relationsmodellen kan superentitetstypen och subentitetstyperna representeras med separata relationer.
Superentitetstypens primärnyckel används då även som primärnyckel i respektive subentitetstyp och fungerar samtidigt som främmande nyckel till superentitetstypens relation.

Exempelvis:

Person (personnummer {PK}, förnamn, efternamn, adress)
Lärare (personnummer {PK, FK}, kontorstelefon, utbildningsnivå)
Elev (personnumer {PK, FK}, födelsedag, språk)
Förälder (personnumer {PK, FK}, hemtelefon, sysselsättning, civilstatus)

Här är personnummer primärnyckel i Person.
I Lärare, Elev och Förälder är personummer både primärnyckel och främmande nyckel som refererar till Person.
En post i exempelvis Lärare kan därför endast representera en person som också finns i Person.

---