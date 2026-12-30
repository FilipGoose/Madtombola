# Ugens madtombola

En lille web-app, der trækker 1–7 aftensmadsretter, med højst 2 retter af samme type og aldrig den samme fisk to gange.

- Opskrifter direkte i appen, skaleret til antal personer
- Søg og vælg selv en ret til en bestemt dag
- Tilberedningstid på alle retter og "nemme dage" med hurtige retter
- Fravælg allergener (gluten, mælk, æg, fisk, skaldyr, nødder, jordnødder, soja, selleri, sennep, sesam)
- Vælg opskrifter fra Valdemarsro eller Gourministeriet – hver ret linker til en bestemt opskrift
- Madspildsdag: sidste dag er en opskrift, appen laver ud fra ugens rester
- Egne retter: indsæt et opskriftslink, så henter appen navn, tid, type og indkøb
- Indkøbsliste, hvor man kan fjerne varer og tilføje egne – prisen findes automatisk
- Ugens tilbud hentes fra eTilbudsavis (Tjek), og man kan se tilbuddene pr. supermarked. Appen udregner, hvilken kæde der samlet er billigst (inkl. Nemlig.com med fragt)

## Data
Alt gemmes lokalt i browseren under nøglen `madtombola.v1`. Nye versioner bruger samme nøgle og flytter gamle data med. Brug "Gem backup" under Retter for at have en kopi.

## Eksterne tjenester
- Tilbud: `squid-api.tjek.com` (eTilbudsavis)
- Læsning af opskriftslinks: `r.jina.ai`

## Installér på telefonen
Åbn https://filipgoose.github.io/Madtombola/ i Safari (iPhone) eller Chrome (Android):
- iPhone: Del-knappen → "Føj til hjemmeskærm"
- Android: menuen ⋮ → "Installér app"
