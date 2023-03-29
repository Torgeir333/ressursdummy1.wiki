``## Sammendrag av viktige momenter fra Figma Kickoff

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

{
	"title": {
		"en": "Humbug Registry",
		"nb": "Tulleregisteret",
		"nn": "Tulleregisteret"
	},
    "testProperty": 1,
	"sector": null,
	"status": null,
	"validTo": "9999-12-31T23:59:59.997",
	"homepage": null,
	"isPartOf": null,
	"keywords": null,
	"validFrom": "2020-03-04T18:04:27.27",
	"identifier": "appid-400",
	"isComplete": false,
	"description": {
		"en": "Humbug Registry",
		"nb": "Tulleregisteret",
		"nn": "Tulleregisteret"
	},
	"resourceType": "MaskinportenSchema",
	"thematicArea": null,
	"isPublicService": true,
	"rightDescription": {
		"en": "Gives access to silly things.",
		"nb": "Gir tilgang til tullete ting.",
		"nn": "Gir tilgang til tullete ting."
	},
	"resourceReferences": [
		{
			"reference": "8f08210a-d792-48f5-9e27-0f029e41111e",
			"referenceType": "DelegationSchemeId",
			"referenceSource": "Altinn2"
		},
		{
			"reference": "nav:paa/v1/luring",
			"referenceType": "MaskinportenScope",
			"referenceSource": "Altinn2"
		},
		{
			"reference": "AppId:400",
			"referenceType": "ServiceCode",
			"referenceSource": "Altinn2"
		},
		{
			"reference": "1",
			"referenceType": "ServiceEditionCode",
			"referenceSource": "Altinn2"
		}
	],
	"hasCompetentAuthority": {
		"orgcode": "PAA",
		"organization": "985399077",
		"name": {
		"en": "DEPARTMENT OF HUMBUG",
		"nb": "PÅFUNNSETATEN",
		"nn": "PÅFUNNSETATEN"
		}
	}
}

Prøver igjen:

`{
	"title": {
		"en": "Humbug Registry",
		"nb": "Tulleregisteret",
		"nn": "Tulleregisteret"
	},
    "testProperty": 1,
	"sector": null,
	"status": null,
	"validTo": "9999-12-31T23:59:59.997",
	"homepage": null,
	"isPartOf": null,
	"keywords": null,
	"validFrom": "2020-03-04T18:04:27.27",
	"identifier": "appid-400",
	"isComplete": false,
	"description": {
		"en": "Humbug Registry",
		"nb": "Tulleregisteret",
		"nn": "Tulleregisteret"
	},
	"resourceType": "MaskinportenSchema",
	"thematicArea": null,
	"isPublicService": true,
	"rightDescription": {
		"en": "Gives access to silly things.",
		"nb": "Gir tilgang til tullete ting.",
		"nn": "Gir tilgang til tullete ting."
	},
	"resourceReferences": [
		{
			"reference": "8f08210a-d792-48f5-9e27-0f029e41111e",
			"referenceType": "DelegationSchemeId",
			"referenceSource": "Altinn2"
		},
		{
			"reference": "nav:paa/v1/luring",
			"referenceType": "MaskinportenScope",
			"referenceSource": "Altinn2"
		},
		{
			"reference": "AppId:400",
			"referenceType": "ServiceCode",
			"referenceSource": "Altinn2"
		},
		{
			"reference": "1",
			"referenceType": "ServiceEditionCode",
			"referenceSource": "Altinn2"
		}
	],
	"hasCompetentAuthority": {
		"orgcode": "PAA",
		"organization": "985399077",
		"name": {
		"en": "DEPARTMENT OF HUMBUG",
		"nb": "PÅFUNNSETATEN",
		"nn": "PÅFUNNSETATEN"
		}
	}
}`





