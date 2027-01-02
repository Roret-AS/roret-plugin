---
name: rydd-reskontro
description: Rydder i kundefordringer og leverandørgjeld i Roret — kontrollerer at reskontroen stemmer med balansen, finner åpne fakturaer, betalinger og kreditnotaer som hører sammen, lukker dem etter godkjenning, tar små øredifferanser, og flytter betalinger som står på feil faktura eller feil kunde. Bruk denne når brukeren vil avstemme reskontroen, lukke åpne poster, finne ut hvorfor en betalt faktura står som ubetalt, rydde i gamle småbeløp, eller flytte en innbetaling til riktig kunde.
---

# Rydd i reskontroen

En faktura står som ubetalt til den er lukket mot betalingen. Ligger det åpne
poster som egentlig hører sammen, blir aldersfordelingen feil, og kunder som har
betalt, kan bli purret. Følg `roret-prinsipper` for alt som skriver, og bruk
`firmaprofil` for selskapet.

## Steg 1: Stemmer reskontroen med balansen?

```
reskontro(reskontro="kunder", as_of_date="YYYY-MM-DD", company_id=<id>)
reskontro(reskontro="leverandorer", as_of_date="YYYY-MM-DD", company_id=<id>)
```

Vis saldoen på kontoen, antall kontakter med saldo og de største. Si fra om:

- **`uten_kontakt` er ikke 0.** Noe er ført på kontoen uten kunde eller
  leverandør. Finn bilagene med
  `hent_apne_poster(reskontro="kunder", company_id=<id>)`, og be brukeren sette
  kontakten på bilaget i Roret.
- **`feil_vei`.** Kunder selskapet skylder penger, eller leverandører som
  skylder selskapet. Ofte er det en innbetaling uten faktura, en kreditnota
  som ikke er brukt, eller en faktura som er betalt to ganger.

## Steg 2: Finn det som hører sammen

```
foresla_lukking(reskontro="kunder", company_id=<id>)
```

Gjelder det én kunde, ta med `partner_id`. Del svaret i tre når du viser det:

1. **Sikre:** `grunnlag` er `nummer_i_teksten` eller `samme_belop`, `entydig`
   er sann, og `differanse` er 0.
2. **Småbeløp:** `differanse` er noen øre eller kroner. Resten kan føres på
   kontoen selskapet bruker til øredifferanser. Spør hvilken, og gjett ikke.
3. **Må ses på:** `entydig` er usann, eller `grunnlag` er `alt_paa_kontakten`.
   Vis linjene, og la brukeren bestemme.

`feil_kontakt` er betalinger der fakturanummeret i teksten hører til en annen
kunde. Ta dem i steg 4.

## Steg 3: Lukk etter ja

Vis kunden, fakturaen, betalingen og beløpet for hver gruppe, og spør. Ett ja
kan gjelde alle de sikre:

```
lukk_poster(grupper=[[<post>, <post>], [<post>, <post>]], company_id=<id>)
```

Småbeløpene tas for seg, med kontoen brukeren valgte. Da bokføres et bilag, og
brukeren godkjenner det alltid i Roret:

```
lukk_poster(grupper=[[<post>, <post>]], differansekonto="<kontonr>", company_id=<id>)
```

Saldoen på kunden endres ikke av å lukke poster, bare av differansen. Det er
høyst fem kroner per gruppe. Er avviket større, er det ikke en øredifferanse:
spør kunden eller leverandøren, eller finn feilen.

## Steg 4: Betalinger som står feil

Vis hvor betalingen står, og hvilken faktura den hører til, og spør:

```
flytt_betaling(til_invoice_id=<fakturaen>, line_id=<betalingen>, company_id=<id>)
```

Står betalingen på en annen faktura, oppgi den som `fra_invoice_id`. Hører
betalingen til en annen kunde enn den står på, føres et bilag som flytter
beløpet, og brukeren godkjenner alltid.

Er to poster lukket mot hverandre ved en feil, åpnes de igjen. Da står begge som
ubetalt:

```
apne_poster(line_ids=[<post>], company_id=<id>)
```

En post som er lukket mot en banktransaksjon, åpnes ikke her. Det gjøres fra
banklinja i Roret.

## Steg 5: Oppsummer

- Hva som er lukket, og hva som venter på godkjenning i Roret.
- Hva som fortsatt står åpent, og hvorfor.
- Kjør steg 1 på nytt når noe er lukket med en differanse, og si om
  reskontroen stemmer.

Gjelder det et gammelt krav kunden ikke kommer til å betale, er det ikke
rydding. Om det kan føres som tap, og om MVA-en kan tilbakeføres, følger av
regler: slå opp med `lov_oppslag`, og la regnskapsføreren ta avgjørelsen.
