---
name: arsoppgjor
description: Går gjennom årsoppgjøret i Roret — det som ikke er bokført eller avstemt, mellomkontoer, MVA-terminene, avskrivninger, anleggsregisteret mot hovedboka, gamle kundefordringer og årets resultat — retter det brukeren vil ha rettet, og viser hvor langt aksjonærregisteroppgaven, skattemeldingen, generalforsamlingen og årsregnskapet er kommet, med frist og hva brukeren selv må gjøre. Lager også SAF-T-fila til revisoren eller Skatteetaten. Sender aldri noe. Bruk denne når brukeren spør «hvor langt er vi med årsoppgjøret», «hva gjenstår for 2026», «er vi klare for skattemeldingen», vil avslutte året, legge inn et driftsmiddel i anleggsregisteret, sjekke avskrivningene, se aksjeeierne, eller trenger SAF-T.
---

# Årsoppgjør

Målet er et regnskap som er klart for årsoppgjøret, og en bruker som vet hva
som gjenstår og når. **Du sender aldri noe.** Aksjonærregisteroppgaven,
skattemeldingen og årsregnskapet er bindende, og sendes av et menneske som
logger inn i Altinn.

Ta regnskapet først. Endres noe etter at skattemeldingen er laget, må den
lages på nytt.

## Steg 1: Status

Bli enige om året. «Året» er det regnskapsåret slutter i.

```
arsoppgjor_status(year=<år>, company_id=<id>)
```

Si `antakelser` til brukeren, for eksempel at organisasjonsformen mangler. Er
`aaret_er_over` usann, er tallene foreløpige.

## Steg 2: Regnskapet

Hvert punkt i `kontroller` er «ok», «se_paa» eller «ikke_sjekket». «se_paa»
betyr at noen bør se på det, ikke at det er feil. Ta dem i denne rekkefølgen:

| Kontroll | Det du gjør |
|---|---|
| `utkast` | Skal bilagene med i året, må de bokføres: `hent_utkastfakturaer`, så `bokfor_flere_bilag` |
| `bank` | Ta linjene med `avstem-bank` |
| `mellomkontoer` | `sok_posteringer(kontoer=["<konto>"], date_to="<til>", company_id=<id>)` viser hva som ligger igjen. Er det banklinjer, avstemmes de. Mangler den ene siden av en overføring, spør hvor pengene kom fra |
| `mva_levert`, `mva_endret` | Gå til `mva-termin` for terminen. `venter_paa_svar` er sendt, men ikke levert før Skatteetaten har svart. `foer_roret` er terminer fra før selskapet begynte i Roret: spør om de er levert |
| `avskrivninger` | Steg 3 |
| `anlegg_mot_hovedbok` | Steg 3 |
| `reskontro_uten_kontakt` | `rydd-reskontro` |
| `gamle_kundefordringer` | Spør hva kunden har sagt, og se `hent_purringer`. Skal noe føres som tap, slå opp vilkårene for fradrag og for å få MVA-en tilbake med `lov_oppslag` først |
| `resultat` | Til slutt. Brukeren trykker **Opprett avslutningsbilag** på skattemeldingen i Roret |

Dette ser ikke verktøyet. Spør brukeren, én ting om gangen:

- Er alle bilagene for året kommet inn? Se `innkjop_per_leverandor` for faste
  leverandører som mangler en måned.
- Er varelageret telt ved årets slutt?
- Er det kostnader eller inntekter som hører til et annet år (periodisering)?
- Har selskapet lån til eller fra eiere, ansatte eller nærstående?
- Stemmer lønnen med a-meldingene, og er feriepengene satt av?

Rett det brukeren vil ha rettet med `rett_bilag`, `reverser_bilag` eller
`opprett_posteringsbilag`. Er året låst, kan ingenting føres i det.

## Steg 3: Anlegg og avskrivninger

```
hent_anleggsmidler(year=<år>, company_id=<id>)
```

- **Forfalt og ikke bokført** (`ikke_bokfort`): Roret bokfører avskrivningene
  av seg selv hver dag. Er noe blitt liggende, foreslå
  `bokfor_avskrivninger(til_dato="<siste dag i året>", company_id=<id>)`.
- **Hovedboka stemmer ikke med registeret** (`per_konto`): har kontoen mer enn
  registeret, er et kjøp trolig bokført uten at anlegget er lagt inn. Finn det
  med `sok_posteringer`, les bilaget, og foreslå
  `registrer_anleggsmiddel(navn=…, kostpris=…, dato=…, profil_id=…)`. Tomter og
  annet som ikke avskrives, kan stå slik.
- **Profilen** bestemmer kontoene og hvor lenge det avskrives. Velg blant
  `profiler` i svaret, og spør når du er i tvil.

Slå opp grensen for hva som må aktiveres, med `lov_oppslag` (skatteloven
§ 14-40). Registreringen bokfører ikke selve kjøpet: det må stå på
eiendelskontoen fra før.

Avskrivningene i regnskapet følger hvor lenge tingen varer. Saldoavskrivningen
for skatt regnes for seg, i skattemeldingen.

## Steg 4: Innsendingene

Vis `innsendinger` som en tabell, den første fristen først:

```
## Årsoppgjøret 2026 for Eksempel AS
| Frist | Hva | Status | Det som gjenstår |
|---|---|---|---|
| 1. februar 2027 | Aksjonærregisteroppgaven | Klar | Kontroller og send den i Roret |
| 31. mai 2027 | Skattemeldingen | Påbegynt | Avslutningsbilaget mangler |
| 30. juni 2027 | Ordinær generalforsamling | Ikke startet | Bruk `styremote` |
| 31. juli 2027 | Årsregnskapet | Ikke startet | Sendes innen en måned etter generalforsamlingen |
```

- `i_roret` er menyen brukeren åpner.
- `frist_passert` betyr at fristen er ute. Si det først. Kommer årsregnskapet
  for sent, løper det gebyr fra `forsinkelsesgebyr_fra`.
- «Sendt» er ikke ferdig. Status «ferdig» betyr at svaret er kommet.
- «ikke_sjekket» betyr at Roret ikke kan se det. Spør brukeren.

Aksjonærregisteroppgaven bygger på aksjeeierboka. Kontroller den med
`hent_aksjonaerer(as_of_date="<siste dag i året>", company_id=<id>)`. Er det
solgt aksjer, betalt utbytte eller endret kapital i året, må det stå der.

## Steg 5: Etterpå

- **SAF-T** til revisoren, Skatteetaten eller et nytt system:
  `lag_saft_fil(year=<år>, company_id=<id>)`. Gi brukeren lenken, og si fra når
  `ikke_bokfort` er over null. Fila sendes ikke til noen.
- **Lås året** når alt er bokført og kontrollert:
  `laas_periode(regnskap_til="<siste dag i året>", company_id=<id>)`. Brukeren
  godkjenner, og bare Roret kan åpne en låst periode.

## Viktig

- Kontrollene er en hjelp. En revisor eller regnskapsfører kan kreve mer.
- Regler om fradrag, avskrivning og frister slås opp med `lov_oppslag`, og for
  et tidligere år med `lov_gjaldt`.
- Skal en avskrivning rettes, er det anlegget som rettes, i Roret. Den kan ikke
  angres fra Assistent.
