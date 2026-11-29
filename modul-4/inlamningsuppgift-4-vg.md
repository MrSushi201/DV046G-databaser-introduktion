# Inlämningsuppgift 4: ER-modellering 2

## Uppgift: Föreningsdatabas

Du ska ta fram en ER-modell för en idrottsförening.
Databasen ska användas för att bland annat hålla reda på föreningens alla medlemmar, sektioner, och vilka medlemmar som är med i vilka sektioner.
En kravinsamling har gett följande information som databsen minst ska hantera.

### Personer och roller

Databasen ska innehålla information om alla personer som på något sätt är involverade i föreningen.
Följande data ska registreras för de olika personerna:

- Person: ett unikt id, förnamn, efternamn, gatuadress, postnummer, e-postadress och lösenord
  - Administratör: förnamn, efternamn, gatuadress, postnummer, e-postadress, lösenord och arvode
  - Medlem: förnamn, efternamn, gatuadress, postnummer, e-postadress, lösenord, medlemsnummer och medlemskapsdatum
  - Ledare: förnamn, efternamn, gatuadress, postnummer, e-postnummer, lösenord, medlemsnummer, medlemskapsdatum och utbildning

Varje person ska vara medlem, administratör för den planerade webbplatsen eller både medlem och adminstratör.

En medlem kan i sin tur vara en ledare, men behöver inte vara det.

Utöver den persondata som nämnts tidigare ska även postort kunna lagras för alla personer.

---

### Sektioner och medlemskap

Föreningen har ett antal olika sektioner för de olika sporterna föreningen håller på med.
I dagsläget finns det en fotbolls-, en ishocket- och en gymnastiksektion, men fler kan tillkomma i framtiden.

För varje sektion ska sektionens namn lagras i databasen tillsammans med en beskrivning av sektionen.
Även datum (ej tid) för när sektionen bildades ska lagras.
Varje sektion har en ledare som ansvarar för sektionen.

Varje medlem ska tillhöra minst en sektion och kan tillhöra flera.
En sektion kan ha noll, en eller flera medlemmar.

Varje sektion ska ha exakt en ansvarig ledare.
Varje ledare ska ansvara för exakt en sektion.
Databasen behöver inte lagra historik över tidigare ledaruppdrag.

---

### Medlemsavgifter och betalningar

Föreningen fastställer varje år en avgift medlemmarna ska betala i medlemsavgift.
Vilken denna avgift är samt för vilket år avgiften gäller ska lagras i databasen.
Avgiften är samma oavsett hur många sektioner en medlem är med i.

När en medlem har betalat medlemsavgiften för ett år ska det datum då betalningen gjordes registreras i databasen.
Det ska vara möjligt att se vilka år en viss medlem har betalat medlemsavgiften för.

En medlem kan ha betalat flera olika årsavgifter och en årsavgift kan vara betald av flera olika medlemmar.

---

### Nyheter

På webbplatsen kommer nyheter att publiceras.
För varje nyhet ska rubrik, text och tidpunkten då nyheten skrevs lagras.
Det ska också gå att ange en starttidpunkt och en sluttidpunkt för visningen på webbplatsen.
Om starttidpunkt saknas börjar nyheten visas direkt.
Om sluttidpunkt saknas visas nyheten tills vidare.
Samtliga tidpunkter omfattar både datum och klockslag.

Det är endast ledare som kan skriva nyheter.
En ledare kan skriva flera olika nyheter, men behöver inte skriva några nyheter alls.
Vidare är en nyhet skriven av endast en ledare.

En nyhet tillhör alltid en viss sektion (publiceras på den sektionens sida) och varje sektion kan ha ingen, en eller flera nyheter publicerade.

---

### Inloggningsförsök

Den planerade webbplatsen kommer att ha en inloggningsfunktion.
För varje inloggningsförsök ska den angivna e-postadressen, IP-adressen, tidpunkten och uppgift om huruvida inloggningen lyckasdes registreras.
Detta gäller även om den angivna e-postadressen inte tillhör någon registrerad person.

---

## Skapa en ER-modell

---

## Relationer och nycklar

Översätt din ER-modell till relationsmodellen

Person (<u>id</u>)