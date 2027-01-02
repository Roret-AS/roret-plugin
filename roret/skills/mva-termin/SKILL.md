---
name: mva-termin
description: Går gjennom MVA-terminen før fristen — det som ikke er bokført eller avstemt, saldoen på MVA-kontoene, MVA-koder som skiller seg ut, kjøp fra utlandet, fradrag som ikke er lov, og terminen mot de forrige — retter det brukeren vil ha rettet, henter tallene til MVA-meldingen, og sier hva brukeren selv må gjøre for å sende den. Sender aldri meldingen. Bruk denne når brukeren vil sjekke MVA før fristen, spør «er vi klare for MVA-meldingen», nevner terminoppgave, MVA-termin, mva-melding, eller vil vite hva som skal betales i MVA.
---

# MVA-termin

Målet er at grunnlaget er riktig før meldingen lages, og at brukeren vet hva
som gjenstår. **Du sender aldri MVA-meldingen.** Innsendingen er bindende og
gjøres av et menneske som logger inn med ID-porten (for eksempel BankID) i
Roret. Meldingen regnes først som levert
når tilbakemeldingen fra Skatteetaten er hentet og meldingen står som
fastsatt. «Sendt» alene er ikke ferdig.

## Steg 1: Hvilken termin

Bruk `firmaprofil`: er selskapet MVA-registrert, og har det terminer
annenhver måned eller årstermin? Alminnelige terminer:

| Termin | Måneder |
|---|---|
| 1 | januar–februar |
| 2 | mars–april |
| 3 | mai–juni |
| 4 | juli–august |
| 5 | september–oktober |
| 6 | november–desember |

Fristen for terminen gir
`frister(company_id=<id>, date_from=<terminslutt>, date_to=<terminslutt + 75 dager>)`,
med hjemmel og flytting når fristen faller på helg eller helligdag.

Byttet selskapet til Roret midt i et år, sendes terminene før byttet fra det
gamle systemet. Spør hvilken termin som er den første fra Roret hvis du er i
tvil, og se `firmaprofil` (MVA-terminen). Kontroller aldri en termin som skal
leveres fra det gamle systemet, som om den skulle leveres fra Roret.

## Steg 2: Status for meldingen i Roret

Har kunden Rorets MVA-melding, gir `mva_status` tilstand, beregnet MVA,
avvik fra kontrollene, Skatteetatens svar, betalingen og neste steg. Det
leser bare:

```
mva_status(year=<år>, period="<termin 1–6 eller aarlig>", company_id=<id>)
```

`neste_handling.beskrivelse` sier hva som gjenstår, og `neste_handling.i_roret`
hvilken knapp brukeren trykker. Står `krever_menneske`, må brukeren gjøre det
selv. Sier verktøyet at kunden ikke har MVA-meldingen i Roret, virker steg 3
likevel, og steg 4 faller bort. Pek på regnskapets egen MVA-rapport.

## Steg 3: Gå gjennom terminen

```
kontroller_mva(year=<år>, period="<termin 1–6 eller aarlig>", company_id=<id>)
```

Den leser bare, og svarer med ett punkt per kontroll. «se_paa» betyr at noen
bør se på det, ikke at det er feil. Gå gjennom punktene med brukeren:

| Kontroll | Det du gjør |
|---|---|
| `registrering` | Var selskapet ikke registrert i terminen, skal det normalt ikke leveres. Spør brukeren |
| `utkast` | Skal bilagene med i terminen, må de bokføres først: `hent_utkastfakturaer`, så `bokfor_bilag` eller `bokfor_flere_bilag`. `uten_fakturadato` er innkjøpsbilag som mangler datoen: les den på bilaget (`les_vedlegg`) |
| `bank` | Penger ut eller inn uten bilag kan være kjøp eller salg som mangler: `avstem-bank` |
| `tidligere_oppgjor` | En tidligere termin er ikke gjort opp i regnskapet. Se den med `mva_status` |
| `fort_for_haand` | Les bilagene med `hent_bilag`. Det som er ført uten kode, kommer ikke med i meldingen |
| `salg_uten_kode` | Også salg uten MVA skal ha en kode (fritatt, unntatt eller utenfor loven) |
| `salg_utenfor_meldingen` | Kunden er fakturert uten MVA for noe som står på en konto for avgiftspliktig salg. Spør hva som er solgt. Skulle det hatt MVA: krediter fakturaen og lag den på nytt, og rett koden på `produkter` |
| `kjop_med_uvanlig_kode` | Les bilaget (`les_vedlegg`). `pleier` er koden leverandøren eller kontoen ellers har |
| `kjop_fra_utlandet` | Tjenester fra utlandet skal normalt ha snudd avregning. Varer følger tolldeklarasjonen. Om `leverandorer_uten_land` vet Roret ikke om de er norske: se på bilaget, eller spør |
| `fradrag_uten_rett` | Representasjon, gaver og mat til ansatte gir normalt ikke fradrag |
| `mot_tidligere_terminer` | Finn forklaringen: en stor investering, et stort salg, eller noe som mangler |
| `leverte_terminer` | `terminer`: regnskapet er endret etter at meldingen ble sendt. Den rettes med en ny melding for samme termin. `venter_paa_svar`: sendt, men ikke levert før Skatteetaten har svart. Se den med `mva_status` |

Slå opp regelen med `lov_oppslag` før du sier at en kode er feil. Om koden er
riktig, avhenger av hva som er kjøpt, og det står på bilaget.

Rett det brukeren vil ha rettet med `rett_bilag` (et bokført bilag, brukeren
godkjenner) eller `rett_posteringsbilag` (et utkast). Har kunden fått en
faktura med feil MVA, må den krediteres og sendes på nytt (`krediter_faktura`,
`kopier_faktura`).

To ting ser ikke kontrollen:

- **Bilag som ikke er kommet inn.** Se i innboksen med
  `hent_dokumenter(company_id=<id>, only_inbox=True, only_unfiled=True)`, og
  spør om det mangler noe fra faste leverandører.
- **Tallene per kode.** `mva_sammendrag(date_from="<date_from>", date_to="<date_to>", company_id=<id>)`
  viser grunnlag og MVA per kode, også salg til utlandet (kode 52), som bare
  har grunnlag.

Vis funnene som en kort liste, det viktigste først, og si hva som bør rettes
før meldingen sendes.

## Steg 4: Hent tallene

Er grunnlaget klart, og har kunden MVA-meldingen i Roret:

```
lag_mva_utkast(year=<år>, period="<termin>", company_id=<id>)
```

Den lager meldingen hvis den mangler, henter tallene og kontrollerer dem i
Roret med reglene Skatteetaten har publisert. Ingenting sendes. Vis beregnet
MVA (`fastsatt_mva`, over 0 er å betale) og avvikene. Blokkerende avvik må
rettes før innsending.

Hent tallene på nytt etter hver rettelse. Kjør `kontroller_mva` en gang til til
slutt: `meldingen` skal være «ok».

## Steg 5: Det brukeren gjør selv

Si tydelig hva som gjenstår, og hvor:

1. Åpne **Økonomi → MVA → MVA-melding** og meldingen for terminen. I
   Roret for Odoo ligger den under Regnskap → Rapportering. Alle som kan lese regnskapet, ser
   meldingen, men bare den med full regnskapstilgang kan sende den.
2. Kontroller spesifikasjonen og eventuelle merknader.
3. Trykk **Send inn** og logg inn med ID-porten (for eksempel BankID).
   Personen må ha rett til å sende MVA-melding for selskapet i Altinn.
4. Vent på svaret. Meldingen er levert når den står som **Fastsatt av
   Skatteetaten**. Står den som **Avvist**, sier meldingen hva som må rettes.
5. Bokfør oppgjøret og betal med beløp og KID fra Skatteetaten, innen
   betalingsfristen.

Kom tilbake og sjekk status med `mva_status` når brukeren har sendt. Først
når meldingen står som fastsatt, er terminen ferdig. Da kan terminen låses med
`laas_periode(mva_til="<siste dag i terminen>", company_id=<id>)`.

## Viktig

- Tallene fra `mva_sammendrag` og `kontroller_mva` er en kontroll, ikke
  meldingen (`roret-prinsipper` §7).
- Du henter tallene, men sender og betaler aldri. Det gjør brukeren i Roret.
- Er meldingen rettet for hånd, henter ikke `lag_mva_utkast` tallene på nytt.
  Skal rettelsen bort, gjør brukeren det på meldingen.
- Rettelser i en termin som er sendt, gjøres med en ny melding for samme
  termin. Gjelder det en tidligere periode, slå opp reglene med `lov_gjaldt`.
