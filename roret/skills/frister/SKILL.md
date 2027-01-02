---
name: frister
description: Lager selskapets fristkalender ut fra firmaprofilen i Roret — MVA-melding, a-melding, arbeidsgiveravgift, forskuddstrekk, forskuddsskatt, SkatteFUNN (signering av timelister og rapporter til Forskningsrådet), aksjonærregisteroppgave, skattemelding, generalforsamling og årsregnskap — og viser bare fristene som gjelder selskapet. Bruk denne når brukeren spør «hvilke frister har vi», «når er neste MVA-frist», «hva må gjøres før nyttår», vil ha en årskalender, eller når mandagsbrief eller månedsavslutning trenger kommende frister.
---

# Frister

## Steg 1: De løpende fristene

Roret regner dem ut fra loven og selskapets profil:

```
frister(company_id=<id>, date_from="YYYY-MM-DD", date_to="YYYY-MM-DD")
```

Standard er de neste 60 dagene, og tidsrommet kan være høyst to år. Svaret
har dato, frist, periode og hjemmel for MVA-melding og betaling, a-melding,
arbeidsgiveravgift, forskuddstrekk og forskuddsskatt. Har selskapet et
prosjekt i SkatteFUNN, er også signeringen av timelister hvert kvartal,
status- og sluttrapporten til Forskningsrådet og skattemeldingen med revisors
bekreftelse med. En frist som faller på helg eller helligdag, er flyttet til
neste virkedag (`flyttet_fra` er datoen i loven), men ikke signeringen og
rapportene. MVA-fristene begynner ved terminen selskapet ble registrert i
Merverdiavgiftsregisteret (`mva.registrert_fra` i `firmaprofil`), og slutter
før slettingen.

Les `antakelser` og si dem til brukeren: for eksempel at terminlengden ikke
er kjent og er regnet som annenhver måned. Vet brukeren bedre, kall igjen
med `mva_termin="aarlig"` (eller `"annenhver_maaned"`, `"ingen"`), eller med
`include_payroll=True` når selskapet betaler lønn som ikke kjøres i Roret.

To regler som ofte er feil i gamle oversikter:

- **Forskuddstrekket** forfaller første virkedag etter hver lønnsutbetaling
  (fra 2026). Det betales ikke lenger annenhver måned sammen med
  arbeidsgiveravgiften. Er lønnsdagen ikke satt i Roret, står det i
  `antakelser`, og du må spørre.
- **Arbeidsgiveravgiften** betales fortsatt annenhver måned, den 15. i
  måneden etter terminen.

## Steg 2: Årsoppgjøret

```
arsoppgjor_status(year=<året regnskapsåret slutter i>, company_id=<id>)
```

`innsendinger` har frist, hjemmel og status for aksjonærregisteroppgaven,
skattemeldingen, den ordinære generalforsamlingen og årsregnskapet. Den tar
høyde for organisasjonsformen og for avvikende regnskapsår. Om våren er det
fjoråret som gjelder. Ta bare med fristene her. Skal dere gå gjennom
årsoppgjøret, bruk `arsoppgjor`.

Har selskapet Styring, gir `styrets_oversikt(company_id=<id>)` også
innkallingene til styremøter og generalforsamling.

Har selskapet et prosjekt i SkatteFUNN, står rapportene og skattemeldingen også
i `frister`. Vis hver frist én gang.

## Steg 3: Vis fristene

Vis bare det som gjelder selskapet, kommende frister først:

```
## Frister for Eksempel AS — neste 60 dager
| Dato | Frist | Status |
|---|---|---|
| 5. november | A-melding for oktober | Lønn for oktober er kjørt |
| 16. november | Arbeidsgiveravgift september–oktober (15. er en søndag) | |
| 23. november | Forskuddstrekk fra lønnen 20. november | |
| 10. desember | MVA-melding og betaling, termin 5 | Ikke laget ennå |
```

Legg på status der du kan hente den raskt:
- A-melding: `lonnskjoring_status(period_month="YYYY-MM", company_id=<id>)`.
- MVA-melding: `mva_status(year=<år>, period="<termin>", company_id=<id>)`.
  Selve kontrollen av grunnlaget gjøres i `mva-termin`.

Ber brukeren om hele året, kall `frister` fra i dag til 31. desember, eller
til 31. desember neste år når brukeren mener det kommende året, og vis en
årskalender per måned.

## Påminnelser

Tilby å legge fristene som aktiviteter i Roret for den ansvarlige, etter ja:
`hent_aktivitetstyper()` og så
`planlegg_aktivitet(model="res.partner", res_id=<selskapets partner>, activity_type_id=<gjøremål>, summary=<frist>, date_deadline=<dato>, user_id=<ansvarlig>)`.
Gjør det for én frist om gangen, eller for en liste brukeren har godkjent.
Fristene for SkatteFUNN minner Roret om selv når Styring er installert: fire
uker før rapportene og skattemeldingen, og én uke før kvartalet er slutt.
Påminnelsen går til den som står i «Varsle om frister» på prosjektet, eller til
alle som fører regnskapet når feltet er tomt. Lag ikke en til. Bare
prosjektleder, prosjektadministrator og organisasjonsrepresentant kan sende
rapporten til Forskningsrådet.

## Ansvar

Kalenderen er en hjelp, ikke en garanti. Endringer i regelverket og
individuelle avtaler med Skatteetaten (for eksempel utsatt frist via
regnskapsfører) går foran. Si det kort når du viser fristene første gang.
