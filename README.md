# Individuell projektreflektion – Fullstack webbapplikation med TypeScript

## Del 1 – Individuell arbetsinsats

### 1. Vilka ansvarsområden har du haft under projektet och vilka delar av applikationen har du själv bidragit till att utveckla?

Jag började med frontend under de första veckorna eftersom det var där jag kände mig mest bekväm. Jag tycker mycket om att designa och kunna se ett tänkt slutresultat att arbeta mot. Därför började jag med att bygga upp ett komponentbibliotek med bland annat knappar, menyer och produktgrids, så att vi enklare kunde sätta ihop de sidor vi behövde.

Jag tog ansvar för produktkorten på menyn, både utseendet och funktionaliteten. De utvecklades från enkla kort till att hantera tillval och lägga produkterna med rätt val i kundvagnen, som jag också byggde. Därefter arbetade jag med checkoutsidan, frontendgränssnittet för AI-funktionen och grunden till adminsidan.

Mot slutet gick jag över till backend och byggde endpoints för att hämta personal och ändra deras roller och aktiva status, med tillhörande behörighetskontroller. Jag arbetade även med möjligheten för kunden att välja att få en orderbekräftelse via mejl. Mitt arbete har därför gått från ett tydligt fokus på design och frontend till att även omfatta backend och hur delarna hänger ihop.

### 2. Vilken del av din egen arbetsinsats är du mest nöjd med och varför?

Jag är mest nöjd med hur vi tillsammans fick orderstatusen att uppdateras live på kundens orderbekräftelse med hjälp av WebSockets. Jag tog själv initiativ till hur det skulle presenteras och byggde frontenddelen. Med mindre justeringar fungerade kopplingen, och jag tycker att resultatet blev snyggt, rent och tydligt för kunden.

Jag är också nöjd med gränssnittet för AI-funktionen. Jag byggde inte promptarna eller hela funktionens beteende, men utifrån gruppens diskussioner tog jag fram ett frontendförslag med tanken att det skulle vara enkelt att koppla till backend. Det fungerade sedan utan några större problem.

Även adminöversikten är jag nöjd med, trots att jag gärna hade haft mer tid till den. Jonathan och Alexander har vidareutvecklat det jag påbörjade på ett väldigt bra sätt. Det känns roligt att ha byggt grunder som både fungerat med backend och som andra kunnat arbeta vidare med.

### 3. Beskriv ett konkret problem som du själv stött på under utvecklingen. Hur gick du tillväga för att lösa det?

Ett konkret problem var att göra det möjligt för kunden att välja att få en orderbekräftelse via mejl. Vi hade diskuterat funktionen i gruppen, men ingen hade riktigt tagit tag i den, så jag började undersöka vad som behövdes.

Det största hindret var min egen okunskap. Jag hade aldrig arbetat med detta tidigare och visste inte var jag skulle börja. Jag sökte information på Google, läste dokumentation och ställde många frågor till ChatGPT för att förstå hur det fungerade och sedan bygga lösningen steg för steg.

En särskild utmaning var att styra när mejlet skulle skickas: det skulle ske på kundens begäran, inte automatiskt, och samma begäran skulle inte leda till flera utskick. Det krävde mer arbete än jag först hade föreställt mig. Till slut fick jag funktionen att fungera, och jag är mycket nöjd med att ha tagit den från en diskussion till en fungerande del av applikationen.

## Del 2 – Samarbete och arbetsprocess

### 4. Hur har gruppens agila arbetssätt fungerat i praktiken? Vad har fungerat bra och vad hade kunnat förbättras?

I det stora hela tycker jag att vårt agila arbetssätt har fungerat bra. Vi har haft standups varje morgon, även om jag själv har försovit mig och missat ungefär hälften av dem. Vi har också löpande stämt av med varandra och frågat när något varit oklart.

Eftersom vi var fyra i gruppen delade vi upp oss i två par, ett med fokus på backend och ett på frontend. Vid varje veckas retrospective diskuterade vi om någon ville byta område, eftersom vi såg värdet i att få erfarenhet av båda delarna. Jag upplever att uppgiftsfördelningen inom paren har hjälpt oss att undvika krockar, behålla fokus på sprinten och hjälpa varandra framåt.

Kommunikationen hade kunnat bli tydligare kring återkoppling. Ibland kunde jag känna mig lite ensam i arbetet när jag inte fick respons på något jag skrev eller på en PR jag lagt upp. Samtidigt kunde jag själv bli så fokuserad att jag inte tittade på Discord. Jag uppfattade därför inte tystnaden som ointresse, utan som att vi hade olika arbetstider och sätt att fokusera.

En enkel bekräftelse på att ett meddelande eller en PR hade setts, även om återkopplingen fick vänta, hade kunnat minska osäkerheten. För egen del hade jag också kunnat bidra genom att delta mer regelbundet på våra standups.

### 5. Hur har du upplevt samarbetet kring kod med hjälp av Git? Beskriv gärna en konkret situation där ert arbetssätt har underlättat eller försvårat utvecklingen.

Jag tycker att samarbetet med Git har fungerat bra. Innan vi började kom vi överens om hur vi skulle använda Git och vår projektboard, och vi har hållit oss till det arbetssättet genom projektet. Våra personliga sätt att arbeta med Git stämde också väl överens, vilket jag tror underlättade samarbetet.

När det har uppstått mergekonflikter har vi kunnat lösa dem ganska enkelt med hjälp av Git och kommunikation. När något blivit fel har rättelser också kommit in snabbt.

En sak som var ny för oss alla var kravet på att ytterligare en person skulle godkänna varje PR före merge. Det gav en trygghet att någon mer granskade ändringarna och hade koll på vad som kom in i kodbasen. Samtidigt kunde det bromsa arbetet när en PR väntade på godkännande och ingen hade tid att granska den.

### 6. Vilken roll har du haft i gruppen, och hur har du bidragit till gruppens arbete utöver ditt eget kodskrivande?

Jag började i en ganska inlyssnande roll och tog inte så mycket plats med egna idéer. Jag kom med förslag när jag kände att jag hade något att bidra med. Under projektets gång har jag blivit mer aktiv, tagit fler initiativ och tagit på mig större ansvar när jag sett att det behövts.

Utöver kodskrivandet har jag bidragit med designförslag och ett öppet förhållningssätt till det gemensamma arbetet. Jag har varit noga med att säga att både min kod och mina designer får förändras och utvecklas om någon ser en bättre lösning. För mig har det varit viktigt att det jag bygger ska vara något gruppen kan arbeta vidare med tillsammans.

### 7. Om gruppen skulle påbörja ett nytt projekt tillsammans imorgon, vad skulle du vilja förändra i ert arbetssätt och varför?

Om vi skulle påbörja ett nytt projekt tillsammans imorgon skulle jag vilja vara mer aktiv i backend-arbetet redan från början. Jag tycker att vårt arbetssätt har fungerat bra och skulle därför inte vilja förändra det särskilt mycket. Däremot skulle jag vilja ta mer plats själv, bidra med fler idéer och våga ta ansvar tidigare.

Jag har stor respekt för mina gruppmedlemmar och deras kunskaper, men under projektet har jag insett att jag också kan mer än jag tror och att mina idéer är lika mycket värda som deras. Ibland behöver jag lite längre tid för att hitta fram till det jag kan, men det betyder inte att kunskapen saknas. Den insikten skulle jag vilja ta med mig in i nästa projekt.

## Del 3 – Tekniska lösningar

### 8. Ge ett konkret exempel från den kod du själv har arbetat med där TypeScript har underlättat utvecklingen eller hjälpt dig att upptäcka ett problem.

Jag ska erkänna att jag avskydde TypeScript i början, men nu tycker jag att det är ett väldigt bra stöd. Felmeddelandena påminner mig om sådant jag annars hade kunnat missa och behövt felsöka längre.

Ett konkret exempel är arbetet med produktkortens props. Genom att definiera deras typer blir det tydligt vilken data kortet behöver och vad som måste skickas från en annan komponent. Det hjälper mig att förstå både komponentens ansvar och hur informationen flödar genom applikationen.

Det passar mitt sätt att tänka kring kod. TypeScript har gjort sambanden mellan komponenterna tydligare, och jag upplever att förståelsen för dataflödet har klickat på ett sätt som den inte gjort tidigare.

### 9. Beskriv ett tekniskt beslut som du har varit delaktig i. Varför valde ni den lösningen och hur ser du på beslutet i efterhand?

Ett tekniskt beslut jag var delaktig i var hur vi avgränsade AI-funktionen. Ursprungligen var tanken att kunden skulle använda AI för att komponera en egen korv. Vi landade i stället i att Nisse-boten tar fram ett förslag på en korvmeny utifrån kundens önskemål, exempelvis glutenfritt bröd eller en kryddigare smak.

Vi kände en viss tidspress och prioriterade en fungerande, avgränsad funktion framför en mer öppen lösning som riskerade att likna ännu en chatbot med fel och brister. Jag deltog i diskussionerna och byggde frontendgränssnittet, medan andra ansvarade för promptarna och backenddelen.

I efterhand tycker jag att det var ett bra beslut. Funktionen kan vidareutvecklas, men fungerar bra redan nu och har samma humor och ton som resten av applikationen. Den känns som en naturlig del av den Nisse-kultur vi har skapat, snarare än något vi lagt till bara för att uppfylla ett krav.

### 10. Vilka säkerhetsmässiga brister eller förbättringsmöjligheter ser du i er färdiga applikation? Hur skulle du vilja åtgärda dessa?

Vi har lagt behörighetskontrollerna i backend, så att åtkomsten inte bara beror på vad som visas i frontend. Personalens inloggningsuppgifter kontrolleras där, och skyddade anrop kontrollerar att kontot finns, är aktivt och har rätt roll. Exempelvis får endast administratörer hantera personal.

I mitt arbete upptäckte jag att en giltig token inte räcker som kontroll, eftersom ett konto kan ha inaktiverats eller fått en annan roll efter inloggningen. Därför lade jag till kontroller mot databasen och såg till att öppna personalanslutningar via WebSockets kopplas från vid sådana ändringar genom personalens PATCH-endpoint.

Jag känner mig däremot inte tillräckligt erfaren för att bedöma hela applikationens säkerhet. Ett nästa steg skulle vara att granska att samtliga skyddsvärda endpoints har rätt kontroller och testa obehöriga anrop systematiskt. Det vi har testat ger trygghet i de delarna, men innebär inte att hela applikationen är säker.

## Del 4 – AI-driven utveckling

### 11. Vilka AI-verktyg har du använt under projektet och hur har du integrerat dem i ditt eget arbetsflöde?

Jag har framför allt använt ChatGPT som hjälpreda, bollplank och extralärare. Jag har gjort mina skolprojekt och egna projekt tillgängliga för den, så att den kan hjälpa mig att hålla överblick och skriva statusuppdateringar om vad jag arbetar med och hur jag har tänkt. Det hjälper mig att återuppta arbetet när jag växlar mellan projekt.

Jag använder också ChatGPT för att hitta exempel från sådant jag byggt tidigare när jag inte minns hur något fungerar. När jag behöver förstå ett område bättre får den förklara flera gånger, ge övningar och kodexempel eller hänvisa till dokumentation. På så sätt använder jag den både under utvecklingen och för att träna sådant jag känner mig osäker på.

I det här projektet har jag även provat Lovable för första gången, främst som inspiration och för att få idéer. Jag tror däremot inte att jag kommer fortsätta använda det särskilt mycket. Jag upplever att det tar prompten och gör för mycket åt mig. Jag vill behålla själva kodskrivandet och förståelsen för det jag bygger, även om AI kan producera en lösning mycket snabbare. Annars riskerar jag att tappa förmågan att läsa koden och förstå varför lösningen ser ut som den gör.

### 12. Beskriv ett konkret tillfälle där du har använt AI för att utveckla en funktionalitet eller lösa ett problem. Hur gick du tillväga och hur säkerställde du att resultatet fungerade som avsett?

Ett konkret tillfälle var när jag skulle bygga möjligheten att skicka en orderbekräftelse via mejl till kunden. Jag hade aldrig gjort det tidigare och saknade exempel från mina egna projekt att utgå från. Därför använde jag ChatGPT både för att förstå hur det fungerade och för att få konkreta lösningsförslag med förklaringar till varför koden behövdes.

Jag bad om en liten del i taget, så att jag själv kunde skriva in koden och testa innan jag gick vidare. För varje del kontrollerade jag både om den fungerade och hur den betedde sig. Jag testade bland annat att mejlet skickades på kundens begäran och att samma begäran inte ledde till flera utskick.

Jag tycker att arbetssättet fungerade väldigt bra. Det gav mig möjlighet att bygga vidare på sådant jag hade kontrollerat och samtidigt förstå lösningen steg för steg. Genom projektet och stödet från ChatGPT lärde jag mig något som jag annars kanske inte hade kommit på att undersöka själv.

### 13. Hur har användningen av AI påverkat ditt lärande, din produktivitet och din förståelse för koden? Upplever du att det finns situationer där du hade lärt dig mer genom att arbeta utan AI?

I början av utbildningen var jag väldigt restriktiv med AI. Jag ville lära mig allt utantill och kunna skriva koden flytande. Ju mer vi lärde oss, desto svårare blev det däremot att hålla allting i huvudet. Då började jag använda ChatGPT som stöd för att hitta tillbaka till sådant jag redan arbetat med. Jag byggde upp ett referensbibliotek av mina egna projekt och kompletterade med lektionsanteckningar och videor från genomgångarna.

Jag har märkt att jag lär mig bäst genom att göra själv. Att bara titta på exempel ger mig inte lika mycket som att skriva, testa och lösa problem praktiskt. Därför använder jag AI för att få övningar, repetera veckans innehåll och få utmaningar som hjälper mig vidare. Förståelsen kommer framför allt när jag själv arbetar med koden och kan ställa följdfrågor om det jag inte förstår.

Min produktivitet har ökat eftersom jag snabbare hittar informationen jag behöver. Jag skulle kunna arbeta ännu snabbare genom att låta AI bygga mer åt mig, men då tror jag att jag skulle lära mig mindre. I situationer där jag accepterar en färdig lösning utan att själv försöka eller förstå den hade jag sannolikt lärt mig mer genom att arbeta utan AI.

Jag önskar ibland att jag kunde komma ihåg allt, men jag har behövt hitta ett arbetssätt som fungerar för mig. Målet är att AI ska hjälpa mig att hitta och förstå kunskapen, samtidigt som jag behåller det praktiska arbetet själv.

## Del 5 – Personlig utveckling

### 14. Inom vilka områden upplever du att du har utvecklats mest under projektet, och vilka områden känner du att du fortfarande behöver utvecklas inom?

Jag upplever att jag har utvecklats mest i att förstå dataflödet genom applikationen. Jag kan fortfarande behöva stanna upp och fråga var informationen kommer ifrån och varför vi använder den på ett visst sätt, men TypeScript har hjälpt mig att se sambanden mycket tydligare.

Den förståelsen har också gjort mig bättre på att dela upp koden i mindre, mer lättlästa delar som tillsammans bildar en helhet. När jag förstår hur informationen rör sig blir det lättare att avgöra vad varje del ska ansvara för.

Jag vill fortsätta utvecklas inom både TypeScript och Tailwind, som vi valde att använda i projektet. Även om jag kan arbeta med dem finns det mycket kvar att lära.

Framför allt behöver jag stärka mina JavaScript-grunder. Det var där jag under utbildningen började känna att det blev svårare att hänga med, och den osäkerheten har funnits kvar. Därför försöker jag träna på JavaScript varje dag för att få en stabilare grund att bygga vidare på.

### 15. Om du fick ge dig själv ett råd inför projektstarten för fyra veckor sedan, vad skulle det vara och varför?

Mitt råd till mig själv skulle vara: ta det lugnt. Projektet fick en lite skakig start, men det var inget jag behövde stressa upp mig över. Jag har stor respekt för mina gruppmedlemmar och deras kunskaper, men det de kan kan jag också lära mig, om jag ger det tid och vågar försöka.

Man kan inte automatiskt cykla bara för att man fyller fem år. Det gäller även programmering. Att ha kommit en viss bit i utbildningen betyder inte att allt redan måste sitta. Jag behöver fortsätta öva och låta förståelsen växa fram.
