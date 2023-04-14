
### Dokumentasjon
Dette er en side om dokumentasjon, eller<br>
kanskje mer noen personlige betraktninger fra repo-eier.

Det er 14.04.23 og jeg har nettopp avsluttet et<br>
retro-møte, der et av temaene som ble tatt opp var <br>
"intern dokumentasjon", eller var det introspektiv <br>
dokumentasjon? 

Ekstern dokumentasjon, dvs. Altinn Docs, er velkjent, <br>
og der har Rune, vår Herkules, tatt verden på sine brede <br>
skuldre og gjort kolossale mengder bidrag. Men, som han <br>
tørt kommenterte selv da han viste frem repo for Docs,<br>
der en ser **antall bidrag** fra ulike folk, det går fort <br>
nedover...

Dette at bare noen få bidrar til dugnaden,<br> 
var også mine tanker da jeg var innom Altinn Docs <br>
for mitt ene bidrag. I møtet sa også Espen noe lignende<br>
at han også hadde et eneste bidrag der. Men han leser Docs<br>
ganske ofte, mens Rune lurer på "om noen faktisk leser".<br>

Temaet om at Open Source ånden fordrer at folk bidrar til dokumentasjon<br>
er også noe jeg har tatt opp på møter med Roberto.<br>
Mitt beskjedne forslag, i Charge of the Light Brigade ånd,<br>
var at ledelses-lagene burde hver uke sette av en time til <br>
å lese dokumentasjon, og så fikse en liten feil eller to. <br>
Ledere er jo ofte opptatte, så dette har de nok ikke tid til.

På Digdir Dagar seminar i Bergen, ble det en ganske god<br>
diskusjon om intern dokumentasjon, der spesielt folk fra Leikanger<br>
var aktive. Leikangers eksterne dokumentasjon er også ganske god

I open session diskuterte vi hva som burde dokumenteres, hvordan det skulle dokumenteres<br>
hvem som trengte denne dokumentasjon (hvem er brukerne) etc etc,<br> 
men også hvorfor DET IKKE BLIR GJORT.

Det finnes gode hensikter, greit, men det finnes også negative insentiver,<br>
dis-insentiver, for å finne opp et nytt ord, som hindrer at folk bidrar.<br>
I identifisere insentivene for å bidra, men også dis-insentivene for (ikke) å bidra,<br>
er antagelig en viktig oppgave. 

Mangel på god dokumentasjon er også et gammelt, velkjent problem.<br> 
Helt siden 70-tallet har det vært skrevet<br>
om dokumentasjonsproblemet i forbindelse med produksjon av software.<br>

En av mine personlige favoritter er Fred Brooks, en av lederne i utviklingen <br>
av IBMs operativsystemer, og forfatter av "The Man-Month Myth",<br> 
og uttrykket "the tar pit". <br>

Brooks påpekte at selv i selveste IBM, i de største, dyreste, viktigste prosjektene,<br>
så fikk men ikke folk til å skrive god dokumentasjon.<br>

Brooks sin løsning var å vise selv hvordan man skulle skrive dokumentasjon,<br>
han ville gå foran med sitt eksempel, å lede med eksempel.<br>
Men, som vi vet 50 år senere, løsningen virket ikke. Problemet var for vanskelig.

I Retromøtet i dag var vi også innom at det finnes ulike kulturer for dokumentasjon<br>
i ulike miljøer. Jeg har allerede nevnt Leikanger, som har åpenbart en annen kultur for<br> 
dokumentasjon enn Oslo-miljøet.

I en annen dikotomi, et ord for Feinschmeckere, så ser vi forskjell på dokumentasjon i C# <br>
i backend, der man faktisk kommenterer kode (litt), mens i Frontend-miljøer er koden kjemisk<br>
renset for kommentarer. Faktisk er det en faux pas å skrive kommentarer i koden i Frontend-miljø.<br>
Men hvorfor er det sånn? Kan det være feil bruk av ord, som dikotomi, Feinschmecker og faux pas?<br>
Og/eller er det også sosiale mekanismer, uskrevne regler, og insentiv-strukturer?

Da jeg utfordret utviklere fra Leikanger på kommentarer i kode, så steilet faktisk de også.<br>
I den grad sindige sogninger bruker uttrykket "nei, vettu hva!", så gjorde de det.<br>
Men hvorfor? Det er et velkjent problem at dersom man har kode et sted, og dokumentasjon <br>
et annet sted, så vil disse to konstruktene drive fra hverandre. Endringer et sted blir <br>
ikke oppdatert et annet sted. Den uunngåelige konklusjonen er null kommentarer. Man kan<br>
matematisk bevise at dersom det er null dokumentasjon, så kan ikke dokumentasjon og kode <br>
bli asynkron. Fra spøk til alvor, dokumentasjon er mye vanskeligere enn man skulle tro. 

Det er på tide å bli litt mer konkret. Hva er dokumentasjon. Så nå skal jeg forsøke bruke Wikis <br>
liste-funksjon.

1. Ekstern dokumentasjon: dette er sånt som Altinn Docs, som våre eksterne kunder kan se, og <br>
kanskje få lyst til å bruke våre tjenester. Sånn formulert er ekstern dokumentasjon et være eller
ikke være for Altinn og Digdir. 

2. Intern dokumentasjon: Dette spenner mye rart, fra 

a) den mye omtalte Baksida, som ingen vet hva er,

b) og uoversiktlige Slack kanaler fyllt opp av utflytende prat, med noen gullkorn,

c) via GitHub repo type README sider, 

d) issue tekster og epics tekster,

e) Pull Request beskrivelser,

f) ned til kommentarer innad i koden, der det står hva intensjonen med en blokk med kode, 

g) helt ned til SELVE KODEN, som er formet slik at den er selvdokumenterende, 
der variabler er gitt informative navn, i stedet for let X = 42;

Besserwissere liker her å referere til Jon Kjetils Lov:<br>
Det er bare to ting i informatikk som er vanskelig: I) Gi navn til ting,<br>
II) Cache invalidation.

Inspirert av av Runes kommentarer møtet,<br> 
om det vanskelige i å vite hva man skulle dokumentere,<br>
så vil undertegnede her gjerne bidra med en annen lov:<br> 

**Det vanskeligste i dokumentasjon er å vite hva andre ikke vet,**<br>
**spesielt dersom man selv ikke vet hva man vet.**<br>

* Holens addendum: Jo mer du vet, jo vanskeligere blir oppgaven.

Denne loven er i slekt med Donald Rumsfelds Kvadrantlov:
1) You have the known knowns.
2) You have the known unknowns.
3) You have the unknown knowns.
4) Last, and worst, you have your unknown unknowns.

Dette siste var det Donald mente var problemet i Irak.

"He is so far around the bend, <br>
that he can't even see the bend from there..."

Vi som har drevet med undervisning er akutt opptatt<br>
av varianter av dette temaet. Det er kolossalt vanskelig<br>
å forstå hva det er eleven ikke forstår. 





