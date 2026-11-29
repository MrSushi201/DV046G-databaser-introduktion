# Inlämningsuppgift 3

## Uppgift 1: Skapa en ER-modell

I modellen ska du:

- Identifiera lämpliga entitetstyper och deras attribut
- Markera de attribut som identiferar varje entitetstyp
- Identifiera och namnge sambanden mellan entitetstyperna
- Ange begränsningarna för sambanden enligt den notation du använder, så att det framgår hur många instanser som kan delta och om deltagandet är obligatoriskt eller frivilligt
- Se till att modellen återspeglar de verksamhetsregler som beskrivs i uppgiften

De identifierade entitetstyperna och deras attribut är:

- Bostadsrättsförening
  - Id {PK}
  - Namn
  - Adress
  - Antal hus
  - Etableringsår
- Andelsägare
  - Id {PK}
  - Personnummer
  - Förnamn
  - Efternamn
  - Adress
  - Telefonnummer
- Hus
  - Id {PK}
  - Adress
  - Antal våning
  - Antal lägenhet
- Lägenhet
  - Id {PK}
  - Lägenhetsnummer
  - Antal rum
  - Totalyta
  - Våning
- Medlemskap
  - Bostadsrättsförening.Id {PK}
  - Andelsägare.Id {PK}

De identifierade sambanden mellan entitetstyperna är:
- Bostadsrättsförening : 1..* < tillhör 1..1 : Hus
- Hus : 1..* < tillhör 1..1 : Lägenhet
- Lägenhet : 1..1 < äger 0..* : Andelsägare
- Bostadsrättsförening : 1..* < medlem i 0..* : Ägare

---

## Uppgift 2: Motivera din modell

För varje samband ska du beskriva:

1. Vilka entitetstyper som ingår i sambandet
2. Hur många instanser av respektive entitetstyp som kan delta
3. Om deltagandet är obligatoriskt eller frivilligt
4. Hur verksamhetsbeskrivningen motiverar ditt val

Bostadsrättsförening-Hus: Vi har 1-till-många från bostadsrättsförening till hus. En bostadsrättsförening måste minst ha 1 hus, men från hus till bostadsrättsförening är det 1-till-1 eftersom ett hus kan endast tillhöras en bostadsrättsförening.

Hus-Lägenhet: Vi har 1-till-många från hus till lägenhet. Ett hus måste minst ha 1 lägenhet, men från lägenhet till hus är det 1-till-1 eftersom en lägenhet kan endast tillhöras ett hus.

Lägenhet-Andelsägare: Vi har obligatoriskt 1-till-1 från lägenhet till andelsägare eftersom en lägenhets kan endast ägas av en andelsägare. Men från andelsägare till lägenhet är det 1-till-många eftersom en andelsägare kan äga flera lägenheter.

Bostadsrättsförening-Andelsägare: Vi har 1-till-många från bostadsrättsförening till andelsägare och 1-till-många från andelsägare tillbaka till bostadsrättsförening eftersom en bostadsrättsförening kan ha flera medlemmar (andelsägare) och en andelsägare kan vara medlem i flera bostadsrättsförenin.

Medlemskap (Bostadsrättsförening-Andelsägare): En andelsägare kan frivilligt vara medlem i antingen 0 eller många bostadsrättsföreningar (utan att äga en lägenhet). Detta deltagande är frivilligt.

---

## Uppgift 3: Relationer och nycklar

Bostadsrättsförening(id, namn, adress, antalHus, etableringsÅr)

Andelsägare(id, personNummer, förNamn, efterNamn, adress, telefonNummer)

Hus(id, adress, antalVåning, antalLägenhet, Bostadsrättsförening.Id*)

Lägenhet(id, lägenhetNummer, antalRum, totalYta, våning, Hus.Id*, Andelsägare.Id*)

Medlemskap(Bostadsrättsförening.Id*, Andelsägare.Id*)