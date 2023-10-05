# Funktions beskrivelse# 

### #initApp()
Denne funktion er hovedfunktionen i hele scripted, det er den alt kode skal gå igennem, den er kongen af controller kode og det er den der giver ordre ud til alle andre funktioner. Den snakker mellem view code og model code(fetch module) og giver dataen frem og tilbage.

### #Fetch module
Ses som et libary der indenholder alt vores data, dette skal kun tilgås fra andre funktioner og dets eneste formål er at uddele data til andre funktioner.

### # BuildCategoryNav()
Denne funktion skal modtage 2 ting for at fungere, den skal bruge alle kategorier i array form og et html tag ID, som den kan fylde view code i. 
Funktionen skal kunne loope igennem det givne array og producere en button udfra hvert object i det givne array og tildele hver button det ID det har i Arrayet. Hvert button skal derudover have en Onclick funktion der er hoisted til window level, denne onclick funktion skal returnere  ID'et fra den button der er blevet trykket på, denne skal senere bruges i BuildProductDisplay().


### # BuildProductDisplay()
Denne funktion skal modtage 2 ting for at fungere. Den skal modtage et dataobjekt(et produkt med beskrivende elementer). Derudover skal den modtage et HTML tag ID som den kan fylde view code i. Først og fremmest skal dette html TAG tømmes så det er helt clean, da vi komemr til at genbruge denne funktion gentagende gange. View code skal være lavet med template strings, på en sådan måde, at den kan modtage ethvert produkt og spytte alle under elementer af dette ud. Et af disse elementer i produkterne er et IMG tag, denne skal have en Onclick funktion, som er hoisted til window level og som returnere ID'et på det produkt der er trykket på

### # ProductCallback()
funktionen modtager callback fra onClick event på img tag i buildProductDisplay, fra dette callback skal den modtage ID'et på det givne produkt og herefter efterspørge alt info på dette produkt fra vores model code, når det er modtaget skal det sendes videre tilbage til buildProductDisplay. 


### # CategoryCallback()
funktionen modtager callback fra onclick event, fra category nav bar button, den trykkede category bliver sendt til Model code med et ønske om at få udleveret alt data i den givne category, den data bliver så sendt tilbage til den her funktion(categoryCallback()) og herefter sendt videre til buildProductDisplay.

### # BuildProduct()
Skal modtage et dataobjekt og et html Tag ID, den skal tømme det givne html tag, i det her tilfælde "productDisplay" og så fylde det med viewcode der viser det enkelte produkt i stort billede format med tilhørende beskrivelse, pris osv.
