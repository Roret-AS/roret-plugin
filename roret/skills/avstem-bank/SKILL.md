---
name: avstem-bank
description: Guidet bankavstemming i Roret — viser hvor langt hver bankkonto er kommet og om kontoutskrifter mangler, foreslår treff for mange banklinjer om gangen mot bestemte fakturaer, betalinger eller hovedbokslinjer, fører gebyrer og renter, avstemmer etter bekreftelse, også Stripe-utbetalinger med gebyr, og opphever en feil avstemming. Bruk denne når brukeren vil avstemme bank, spør om banken er ajour, hvorfor banksaldoen ikke stemmer, hvor en betaling ble av eller hvem som avstemte den, vil matche innbetalinger eller utbetalinger mot fakturaer, føre bankgebyrer, rydde i uavstemte banktransaksjoner, eller nevner bankavstemming eller reconciliation.
---

# Avstem bank

Følg `roret-prinsipper` §3 strengt: avstem mot bestemte fakturaer, aldri
bare mot kundens konto. Over- og underbetaling avgjøres av brukeren på web.
Bruk `firmaprofil` for selskapet.

## Steg 1: Se hvor langt banken er kommet

Ga brukeren en bestemt banklinje, gå rett til steg 3.

```
bankstatus(company_id=<id>)
```

Vis hver bankkonto kort: «Driftskonto: november er ferdig. Desember har 14
linjer igjen, de eldste fra 2. desember.» Si også fra om det som gjør at en
måned ikke blir ferdig selv om alle linjene avstemmes:

- **`brudd`:** en utskrift åpner på en annen saldo enn den forrige sluttet på.
  Da mangler det bevegelser, eller utskriftene overlapper. Si datoene og
  beløpet. Henter Roret utskriftene (`henting.aktiv`), er det support@roret.no
  som kan hente dem på nytt. Ellers laster brukeren opp utskriften som mangler,
  med «Importer kontoutskrift» under Økonomi → Bank.
- **`uten_utskrift`:** utskriftene går bare til `dekket_til`. Linjene etter den
  dagen mangler. De hentes på samme måte.
- **`mulige_dubletter`:** like linjer samme dag. Det kan være to ekte
  betalinger, så spør.
- **`utenom_banken`:** bilag ført på bankkontoen uten en banklinje. Ofte er det
  en betaling ført for hånd, som skulle vært avstemt mot banklinja. Finn dem med
  `sok_posteringer(kontoer=["<bankkontoen>"], date_from=…, date_to=…)`.

## Steg 2: Ta mange linjer om gangen

```
foresla_treff_for_banklinjer(company_id=<id>, limit=20)
```

Har selskapet flere bankkontoer, kan du avgrense med `journal_id`. Vis
`linjer` kort, med hva hver linje passer til og hvorfor:

```
1. 19.05.2026  +8 623,65 kr  «Faktura 1042»      → INV/1042 · Brødrene Hansen AS (nummeret står på linja)
2. 12.05.2026  +10 836,00 kr «Brødrene Hansen»   → INV/1038 · Brødrene Hansen AS (samme beløp)
3. 10.05.2026  −45,00 kr     «Gebyr nettbank»    → 7770 Bankgebyr (ført der 5 av 5 ganger)
4. 08.05.2026  −1 249,00 kr  «Varekjøp»          → ingen treff
```

Ta dem i denne rekkefølgen, og spør for hver gruppe:

1. **`eksakte`:** samme beløp, og KID eller fakturanummer står på banklinja.
   Send alle i ett kall. Har kunden satt regelen til «Uten godkjenning ved
   eksakt treff», gjør Roret dem selv. Ellers er det ett kort for alle.

   ```
   avstem_flere_banklinjer(treff=<eksakte>, company_id=<id>)
   ```

2. **`andre_treff`:** beløpet stemmer, men brukeren må bekrefte hver av dem.
   Send bare dem brukeren sa ja til, og for seg, så de eksakte ikke må vente på
   et klikk.
3. **`kan_fores`:** linjer med samme tekst som selskapet har ført rett på en
   konto før. Vis kontoen, og spør. Det er alltid et kort brukeren godkjenner.

   ```
   bokfor_banklinjer(linjer=[{"bank_line_id": <id>, "konto": "7770", "tekst": "Bankgebyr mai"}], company_id=<id>)
   ```

   Kontoutskriften er bankens salgsdokument for bankens egne gebyrer og renter
   (bokføringsforskriften § 8-13-2), så de trenger ikke et bilag til. Er linja
   et kjøp hos noen andre, trengs kvitteringen: bruk `bokfor-bilag`.
4. **Resten** tar dere én og én, med steg 3.

Er `flere_uavstemte` over null, venter det flere. Hent de neste når disse er
tatt.

## Steg 3: Finn treff for én linje

Er teksten på banklinja en Stripe-utbetaling, gå til Stripe-flyten under.
Netto utbetaling matcher aldri én faktura. Teksten kan være «Stripe» eller
navnet på banken Stripe utbetaler gjennom (for eksempel «Banking Circle»),
men flere betalingsformidlere bruker samme bank. Bruker selskapet ikke Stripe,
eller er du i tvil, spør.

Ellers:

```
foresla_treff_for_banklinje(bank_line_id=<id>, company_id=<id>)
```

Følg `best_strategy`:

**`single_invoice`:** vis fakturaen og spør.
«Banklinja matcher faktura 2026/0153 på 8 623,65 kr, forfall 16.04.2026.
Skal jeg avstemme?» Ved ja:

```
avstem_banklinje_mot_faktura(bank_line_id=<id>, invoice_id=<id>, company_id=<id>)
```

**`invoice_combination`:** vis fakturaene og summen, og spør. Ved ja:

```
avstem_banklinje_mot_fakturaer(bank_line_id=<id>, invoice_ids=[<id>, <id>], company_id=<id>)
```

**`existing_payment`:** det finnes allerede en registrert betaling som venter
på banklinja si. Er den et utkast, må den bekreftes på web først. Ellers: finn
linja der den venter, vis betalingen, og avstem etter ja:

```
odoo_search_read("account.payment", [["id","=",<id>]], ["name","amount","partner_id","outstanding_account_id"])
odoo_search_read("account.move.line", [["payment_id","=",<id>],["account_id","=",<outstanding_account_id>],["reconciled","=",False]], ["id","name","amount_residual"])
avstem_banklinje_mot_hovedbokslinje(bank_line_id=<id>, counterpart_line_id=<linja>, company_id=<id>)
```

Peker banklinja på betalingen (samme beløp, og partneren eller referansen står
på banklinja), er det et eksakt treff, og med kundens regel «Uten godkjenning
ved eksakt treff» gjør Roret det selv.

**`needs_review`:** ingen sikker match. Vis `recommendation`, delvise treff
og partnerkandidater, og la brukeren velge:
(a) avstemme på web med delbetaling, (b) hoppe over linja, eller
(c) se mer sammenheng (chatter på kunden, andre åpne fakturaer).

**Ikke en faktura** (lønn, skattetrekk, MVA-oppgjør, lån, overføring mellom
egne kontoer): finn den åpne hovedbokslinja på riktig konto,
vis den, og avstem etter ja (`counterpart_line_id` er `id` på posten):

```
hent_apne_poster(kontoer=["<kontonr>"], company_id=<id>)
```

```
avstem_banklinje_mot_hovedbokslinje(bank_line_id=<id>, counterpart_line_id=<id>, company_id=<id>)
avstem_banklinje_mot_hovedbokslinjer(bank_line_id=<id>, counterpart_line_ids=[<id>, <id>], company_id=<id>)
```

**Overføring mellom egne kontoer** (også veksling mellom kronekontoen og en
valutakonto): banklinja får ofte selskapet selv som partner, og
bankavstemmingen på web foreslår da kundefordringer eller leverandørgjeld
som motkonto. Det er feil. Brukeren avstemmer begge sidene på web med
knappen «Interne overføringer». Er de to sidene i hver sin valuta, står
kursforskjellen igjen på overføringskontoen og føres som agio eller disagio.

**For lite betalt i valuta** (utenlandske banker trekker ofte gebyr av
beløpet): avstem banklinja mot fakturaen på web. Resten står åpen på
fakturaen til brukeren har ført gebyret. Avskrivning i valuta kan du ikke
foreslå.

## Stripe-flyten

Stripe slår sammen mange betalinger i én netto utbetaling og trekker gebyret
først. Banklinja viser netto. De åpne kvitteringslinjene på
kvitteringskontoen summerer til brutto. Differansen er gebyret.

1. **Finn kontoene, aldri hardkod id-er.** Spør brukeren hvilken konto
   Stripe-kvitteringene står på hvis du ikke ser det, og slå opp:
   `odoo_search_read("account.account", [["code","=like","1923%"]], ["id","code","name"])`
   (eksempel). Gebyrkontoen er vanligvis 7770 Bank- og kortgebyrer:
   `odoo_search_read("account.account", [["code","=like","7770%"]], ["id","code","name"])`.
2. **Hent kvitteringslinjene** på kvitteringskontoen:
   `odoo_search_read("account.move.line", [["account_id","=",<konto>],["reconciled","=",False],["parent_state","=","posted"]], ["id","name","date","balance","amount_residual"])`.
3. **Finn delmengden** som gir netto. Har brukeren Stripe-connectoren i
   Claude, hent betalingene med gebyr (netto per betaling) i perioden før
   utbetalingen, og match netto mot banklinja. Uten connector: velg linjene
   der dato passer og brutto minus netto blir et rimelig gebyr (vanligvis
   noen prosent). Gir mer enn én kombinasjon samme sum, eller ingen, stopp
   og la brukeren velge.
4. **Vis splitten og spør.** «Stripe-utbetaling 1 889,51 kr = 2 betalinger
   brutto 1 953,00 kr minus gebyr 63,49 kr til 7770. Skal jeg avstemme og
   bokføre gebyret?»
5. Ved ja:

```
avstem_stripe_utbetaling(bank_line_id=<id>, receipt_line_ids=[<id>, <id>], fee_account_id=<7770-id>, company_id=<id>, payout_ref="<po_... hvis kjent>")
```

Verktøyet avviser urimelige gebyrer. Da er utvalget feil. Ikke tving det.
Gebyr for selve betalingsformidlingen er normalt unntatt fra MVA som
finansiell tjeneste. Andre tjenester fra Stripe (for eksempel abonnement på
verktøy) kan gi snudd avregning fordi de kjøpes fra utlandet. Slå opp med
`lov_oppslag`, og spør regnskapsføreren hvis brukeren er i tvil.

## Betalingen er avstemt, men står feil

- **På feil faktura eller feil kunde:** flytt den. Banklinja står som den er.
  Er det to kunder, føres et bilag mellom dem, og det er alltid et kort
  brukeren godkjenner.

  ```
  flytt_betaling(til_invoice_id=<riktig faktura>, fra_invoice_id=<feil faktura>, company_id=<id>)
  ```

  Står betalingen på en kunde uten å være koblet til en faktura, bruk
  `line_id` (fra `hent_apne_poster`) i stedet for `fra_invoice_id`.
- **Banklinja er avstemt mot feil ting,** for eksempel ført på feil konto eller
  lukket mot en annen leverandørs faktura: finn den, se hva den er avstemt mot
  og hvem som gjorde det, og opphev avstemmingen. Det er alltid et kort brukeren
  godkjenner, og kan ikke angres. Fakturaene blir åpne igjen, og linja må
  avstemmes på nytt, så si hva den skal avstemmes mot i stedet.

  ```
  hent_avstemte_banklinjer(company_id=<id>, tekst="<ord i teksten>", date_from="<dato>")
  opphev_bankavstemming(bank_line_ids=[<id>], grunn="<hva som er feil>", company_id=<id>)
  ```

- **Betalinger og kreditnotaer som står åpne hos samme kunde:** da er
  reskontroen ikke ryddet. Følg `rydd-reskontro`.

## Steg 4: Etter avstemming

Si hva svaret ble: avstemt, gjort av Roret selv (eksakt treff), eller et
forslag som venter på godkjenning i Roret. Spør så om dere tar de neste. Etter
tre kall som avstemmer: oppsummer det som er gjort før dere går videre
(`roret-prinsipper` §2).

Er ingen linjer igjen, hent `bankstatus` på nytt. Måneden skal stå som
`ferdig`: da er hovedboka lik bankens saldo, og utskriftene dekker måneden. Står
den som `avvik`, er noe ført på bankkontoen utenom banklinjene, eller en utskrift
mangler. Står den som `uten_utskrift`, er ikke resten av måneden hentet fra
banken.

## Viktig

- Avstem aldri uten bekreftelse.
- Legg aldri restbeløp på en partnerkonto med `odoo_create` eller `odoo_write`.
- Valutaforskjell eller låst journal: pek på bankavstemmingen på web.
