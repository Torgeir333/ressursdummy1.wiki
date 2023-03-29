## Sammendrag av viktige momenter fra Figma Kickoff

Ordet/begrepet er "Ressurs":
<hr>

Q: Hvordan kan brukerne misforstå ordet?

A: "Det er mange måter å bruke ordet på, <br>
og forskjellig forståelse for begrepet fra person til person."<br>

<hr>

Q: Hvordan bruker dere ordet i prosjektet?

A: "Intern bruk: Det er et objekt som tjenesteeier skal kunne beskrive/endre i vårt GUI som endrer i en underliggende JSON fil. Filen beskriver blant annet ressurstype og tittel som tilsier hva ressursen er. En ressurs vil ha en policy."

<hr>

Q: Hva betyr ordet for fagfolk?

A: "Ressurs i denne sammenheng, et virtuelt objekt som det er ønskelig å knytte beskrivelser og regler til. Dette kan være en tjeneste, API eller applikasjon"

<hr> 

Q: Hva betyr ordet for brukerne/innbyggerne?

A: "Stort sprik i hva en ressurs kan bety. For noen kan en ansatt og organisasjonens midler være ressurser, for andre kan det være naturressurser"

<hr>

Q: Hvilke alternative ord og uttrykk kan de ta i bruk?

A: "Autorisasjonsressurs som et mer begrenset begrep?"

<hr>

### Kommentar: 
"Problematisk - overload
Ordet ressurs blir ofte misbrukt i organisasjoner og privat sammenheng"

<hr>

Redaktørs anmerkning: Personlig så ble følgende dialog et gjennombrudd for meg:

NN1: Q: "Hva er en ressurs?"<br>
NN2: A: "Vel... for meg er det først og fremst en json fil."

Og hva er en json fil? Det er krøllparantes nøkkelord : verdiord sluttkrøllparantes. <br>
Så enkelt. Så vanskelig. Slik ser dette objektet ut i sin enkleste form:

{ nøkkel: verdi }

Man kan også sette inn flere nøkkel:verdi par, skilt med komma (,) slik:

{ key1 : value1, key2: value2 }

Man kan også skrive json på flere linjer, slik:

{<br>
  key1 : value1,<br>
  key2 : value2,<br>
  key3 : value3<br>
}<br>

Kan kan også nøste et objekt inni et annet objekt:

{ <br>
  key1 : value1,<br>
  key2 : {<br>
    key21 : value21,<br>
    key22 : value22<br>
  },<br>
  key3 : key3<br>
}<br>

Som man ser så vil ikke engang Wiki beskrive json/objekter pent.

Her er et forslag til et ressursobjekt (kred: Alexandra, fra Localhost repo):







