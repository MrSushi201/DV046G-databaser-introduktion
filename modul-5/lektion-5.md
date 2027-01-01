# Lektion 5 - Normalisering

## Normalisering
Normalisering är en metod för att utforma relationsdatabaser så att samma uppgift inter lagras i onödan på flera ställen.
Det minskar risken för fel när vi lägger till, ändrar eller tar bort data.
Vi börjar med att undersöka vilka kolumner i en tabell som bestämmer värdena i andra.
Om analysen visar att tabellen blandar uppgifter som hör ihop på olika sätt kan vi dela upp den i mindre tabeller.

Att normalisera innebär att vi följer en uppsättning regler som delas i så kallade normalformer.
Varje normalfom ställer specifika krav på hur tabeller ska utformas, och ju högre normalform, desto strängare blir kraven.
Vanligtvis räcker det att normalisera till tredje normalformen, men i praktiken strävar vi ofta efter Boyce-Codd normalform (BCNF), som är en utökad variant av den tredje normalformen.
Det finns även en fjärde och femte normalform, men dessa används främst i avancerade scenarier och ingår inte i denna kurs.

För att avgöra vilken normalform en tabell uppfyller utgår vi från verksamhetsreglerna, alltså reglerna för vilka kombinationer av värden som får förekomma.
De visar vilka attribut som tillsammans kan identifiera en rad (kandidatnycklar) och vilka värden som bestämmer andra värden (funktionella beroenden).
Kolumnnamn och exempelrader kan ge ledtrådar, men de räcker inte för att avgöra vilken normalform som gäller.
Med reglerna som grund kan vi se om tabellen behöver delas upp för att undvika att samma uppgift lagras på flera ställen.

Som nämnts tidigare normaliserar vi för att undvika lagring av onödig information och för att minska risken för inkonsistenta data, det vill säga data som inte stämmer överens mellan olika delar av databasen.
Normaliserade tabeller gör det dessutom enklare att underhålla databasen och kan i vissa fall minska lagringsutrymmet, vilket är mest relevant för mycket stora databaser.

I praktiken leder ett välgjort ER-diagram ofta till en lösning som redan är normaliserad, utan att vi aktivt behöver tänka på normaliseringsprocessen.
Därför är det nästan viktigare att fokusera på att skapa förnuftiga tabeller än att strikt följa metoden steg för steg.

Använd normalisering som en kvaltietskontroll när tabellerna utformas, innan databasen tas i bruk.
Då är det lättare att rätta till exempelvis en uppgift som annars skulle behöva hållas uppdaterad på flera ställen.
Att fånga sådana problem tidigt gör också databasen lättare att underhålla när den väl är i drift.

Normalisering är ett stöd när vi utformar en databas, inte ett krav på att varje tabell ska uppfylla den högsta möjliga normalformen.
Hur långt vi behöver gå beror på vilka problem vi vill lösa och vilka regler databasen behöver upprätthålla.

En ytterligare uppdelning kan minska upprepningen av uppgifter, men den kan också göra vissa verksamhetsregler svårare att kontrollera.
Om de viktigaste problemen redan är lösta kan det därför vara rimligt att stanna vid en lägre normalform.

När vi väljer normalform väger vi därför nyttan av en ytterligare uppdelning mot de nackdelar den kan medföra.
Om vi stannar vi en lägre normalform bör vi kunna motivera valet och förklara hur vi hanterar de problem som kan finnas kvar.

---

## Funktionella beroenden

Ett funktionellt beroende beskriver relationen mellan kolumner i en tabell.
När vi analserar en tabell i detalj upptäcker vi ofta att vissa kolumners värden baseras på värdet i andra kolumner.

Ett exempel är att ett visst värde i en kolumn tillåter högsts ett värde i den andra.
Vi skriver därför A -> B när värdet A entydigt bestämmer värdet på B. Pilen läses "A bestämmer B".
Den beskriver vilka värden som får förekomma tillsammans i en tabell, inte hur databasen räknar fram eller fyller i ett värde.

Attributen eller kombinationen av attribut på vänster sida i ett funktionellt beroende kallas determinant.
En determinant kan bestämma några attribut utan att identifiera hela raden.
En supernyckel bestämmer däremot alla attribut i tabellen.
En kandidatnyckel är en minimal supernyckel; tar vi bort något av dess attribut kan den inte längre identifiera raden.
Primärnyckeln är den kandidatnyckel vi säljer som tabellens huvudnyckel.

I tabellen Postort har vi två kolumner: postnummer och ort, där postnummer är primärnyckeln.
Här är postnummer en determinant.
Om vi vet postnumret kan vi alltid avgöra vilken ort det gäller.
Däremot fungerar det inte tvärtom eftersom en ort kan ha flera olika postnummer.
Detta funktionella beroende "postnummer bestämmer ort" uttrycks så här:
"postnummer --> ort".

Ett annat exempel är sammansatta attribut som kan fungera som en determinant.
I tabellen Timdebitering består primärnyckeln av två kolumner: klientnr och ansnr.
Det är kombinationen av vilken klient och vilken anställd som avgör hur många timmar som ska debiteras.
Detta funktionella beroende uttrycks så här:
{klientnr, ansnr} --> timmar

---

## Normalformer

Som nämnst tidigare innebär normalisering att vi delar upp befintliga tabeller i nya tabeller geno matt följa en uppsättning regler.
Dessa regler definieras i olika normalformer som vi nu ska titta närmare på.

---

### Onormaliserad form (UNF)

En onormaliserad tabell innehåller det som kallas repeterande grupper.
I Studerat finns en rad per student.
I kolumnen kurskod kan en enda cell innehålla flera kurskoder, till exempel DT022G och DT013G.
Detta är ett exempel på en repterande grupp; flera kursuppgifter har lagts i samma cell i stället för att få varsin rad.

Det vi behöver göra är att omvandla tabellen till första normalformen (1NF), där varje kolumn innehåller ett enda värde per rad och inga upprepade grupper förekommer.

---

### Första normalformen (1NF)

I första normalformen (1NF) innehåller varje cell ett enda värde inom kolumnens domän.
Värdet kan variera mellan raderna; en cell kan till exempel innehålla kurskoden DT022G och en annan DT013G.
Däremot får en cell inte innehålla en "lista" med flera kurskoder som ska hanteras var för sig.

När varje cell innehåller ett enda värde kan vi ställa nästa fråga: räcker en del av en kandidatnyckel för att bestämma någon av de övriga uppgifterna?
Ett sådant beroende är partiellt om en äkta delmängd av kandidatnyckeln bestämmer attributet.
När vi testar 2NF letar vi efter sådana beroenden för attribut som inte ingår i någon kandidatnyckel.

För att testa nästa normalform frågar vi inte om hela nyckeln bestämmer övriga attribut, det gör den redan.
Vi frågar om en av de ensamt räcker för att bestämma något av de.

---

### Andra normalform (2NF)

En tabell är i andra normalformen (2NF) om den är i 1NF och varje attribut som inte ingår i någon kandidatnyckel är fullständigt funktionellt beroende av varje kandidatnyckel.
Ett beroende är fullständigt när hela kandidatnyckeln behövs för att bestämma attributets värde.
Om en del av nyckeln räcker är beroendet i stället partiellt.
Ett sådant partiellt beroende bryter mot 2NF när attributet inte ingår i någon kandidatnyckel.
Därför granskar vi alla kandidatnycklar, inte bara primärnyckeln.

En tabell kan vara i 2NF men ändå bryta mot 3NF.

---

### Tredje normalformen (3NF)

En tabell är i tredje normalformen (3NF) om den är i 1NF och varje icke-trivialt funktionellt beroende X -> A uppfyller minst ett av två villkor:

1. X är en supernyckel, eller
2. A ingår i minst en kandidatnyckel

I praktiken kan vi börja med attribut som inte ingår i någon kandidatnyckel.
Om ett sådant attribut står till höger i ett icke-trivialt beroende, måste vänsterledet vara en supernyckel, alltså kunna identifiera hela raden.
Det räcker därför inte att tabellen uppfyller 2NF; attributet kan fortfarande bestämmas av något som inte är en supernyckel.

För att nå 3NF måste vi dela upp tabellen på samma sätt som vi gjorde för att nå BCNF.
Det vill säga; vi flyttar de beroende attributen till en ny tabell tillsammans med den del som bestämmer de, det vill säga beroendets determinant.
Determinanten blir primärnyckel i den nya tabellen och finns kvar i den ursprungliga tabellen som främmande nyckel.

---

### Boyce-Codds normalform (BCNF)

Om en tabell uppfyller 3NF och har endast en kandidatnyckel, uppfyller den automatiskt BCNF.
I praktiken motsvarar 3NF och BCNF varandra i sådana fall.
Däremot, om tabellen har flera kandidatnycklar eller en sammansatt kandidatnyckel, är 3NF inte alltid tillräckligt för att uppfylla BCNF.
Därför är BCNF främst relevant för tabeller med komplexa nyckelstrukturer.