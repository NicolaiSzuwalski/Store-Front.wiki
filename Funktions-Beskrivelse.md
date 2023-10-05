# Funktions beskrivelse# 

### #initApp()
Denne funktion er hovedfunktionen i hele scripted, det er den alt kode skal gå igennem, den er kongen af controller kode og det er den der giver ordre ud til alle andre funktioner. Den snakker mellem view code og model code(fetch module) og giver dataen frem og tilbage.

### # BuildCategoryNav()
Denne funktion skal modtage 2 ting for at fungere, den skal bruge alle kategorier i array form og et html tag ID, som den kan fylde view code i. 
Funktionen skal kunne loope igennem det givne array og producere en button udfra hvert object i det givne array og tildele hver button det ID det har i Arrayet. Hvert button skal derudover have en Onclick funktion der er hoisted til window level, denne onclick funktion skal returnere  ID'et fra den button der er blevet trykket på, denne skal senere bruges i BuildProductDisplay().


### # BuildProductDisplay()
Denne funktion skal modtage 2 ting for at fungere. Den skal modtage et dataobjekt(et produkt med beskrivende elementer). Derudover skal den modtage et HTML tag ID som den kan fylde view code i. View code skal være lavet med template strings, på en sådan måde, at den kan modtage ethvert produkt og spytte alle under elementer af dette ud. Et af disse elementer i produkterne er et IMG tag, denne skal have en Onclick funktion, som er hoisted til window level. 

### # ProductCallback()



### # CategoryCallback()
funktionen modtager callback fra onclick event, fra category nav bar button

### # BuildProduct()
Skal modtage et dataobjekt og et html Tag ID, den skal tømme det givne html tag, i det her tilfælde "productDisplay" og så fylde det med viewcode der viser det enkelte produkt i stort billede format med tilhørende beskrivelse, pris osv.
