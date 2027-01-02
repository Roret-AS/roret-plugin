---
name: purring
description: Oppfølging av forfalte kundefakturaer etter norsk regelverk — viser hvem som skylder hva, hvilket purretrinn hvert krav står på, forklarer gebyr, rente og forskjellen på forbruker og næringsdrivende, og hjelper brukeren å kjøre purreløpet i Roret eller sende en vennlig påminnelse etter bekreftelse. Bruk denne når brukeren vil purre, følge opp ubetalte fakturaer, sende betalingspåminnelse, inkassovarsel, «hvem skylder oss penger», eller spør om purregebyr og forsinkelsesrente.
---

# Purring

Penger inn er ofte det som betyr mest for en liten bedrift. Hjelp brukeren å
følge opp raskt, riktig og høflig. Bruk `firmaprofil` for selskap, og følg
`roret-prinsipper` for alt som sendes til kunder.

## Steg 1: Hvem skylder hva

```
hent_forfalte_fakturaer(company_id=<id>, move_type="out_invoice", limit=100)
aldersfordelte_kundefordringer(company_id=<id>, move_type="out_invoice")
```

Vis per kunde: antall fakturaer, sum, eldste forfall og dager over forfall.
Sorter med det eldste og største øverst. Gjelder det én kunde, hent bare
hennes: `hent_forfalte_fakturaer(company_id=<id>, move_type="out_invoice", partner_id=<kunde>)`. Sjekk at kravet faktisk er ubetalt,
på to måter, før du purrer:

1. Uavstemte innbetalinger som er koblet til kunden:
   `hent_uavstemte_banklinjer(company_id=<id>, partner_id=<id>)`.
2. Uavstemte innbetalinger uten kunde, der banken ikke fant avsenderen:
   `hent_uavstemte_banklinjer(company_id=<id>, only_without_partner=True)`.
   Se etter beløp, KID eller fakturanummer i teksten.

Finner du en innbetaling som kan høre til kravet, avstem først med
`avstem-bank`. Å purre en kunde som har betalt er det verste som kan skje.

Les også `oppfolging` på hver faktura. Hent en enkelt faktura på nytt med
`invoice_id` hvis listen ble avkortet. Avklar treff på fakturanummeret i
åpne kundesaker, aktiviteter og korrespondanse før du foreslår en purring.
Sendt til et aksesspunkt betyr ikke at kunden har godtatt fakturaen.
Ved avvisning, innsigelse eller mangelfull kontroll må dette avklares først.
Skill kladder og ignorerte purrelinjer fra sendte påminnelser.

## Steg 2: Hvilket trinn står kravene på

Har kunden det norske purreløpet, sier ett kall hvor hver faktura står:

```
hent_purringer(company_id=<id>)
```

- `purrelop` er trinnene: dagene, gebyret, renten, og om de sendes av seg selv.
  Er det null, har ikke selskapet satt opp purring. Hopp til steg 4.
- `fakturaer` viser siste varsel, det neste (`neste_varsel`), om det kan sendes
  nå, og hva som er i veien (`melding`). Les opp `melding` når noe er i veien.
- `uavstemte_innbetalinger` over 0 betyr at en av fakturaene kan være betalt.
  Gjør steg 1 ferdig først.
- `kunden_har_til_gode`: en innbetaling eller kreditnota som ikke er koblet til en
  faktura. Fakturaen kan være betalt, også når `kan_sendes_naa` er true. Finn den
  med `hent_apne_poster(partner_id)`, og koble den med `lukk_poster` før du purrer.
- `siste_varsel.status` «feilet»: e-posten kom ikke fram, og `feil` sier hvorfor.
  Kunden har ikke fått varselet, så samme trinn står for tur igjen. Sjekk
  e-postadressen med brukeren før du sender det på nytt. Det koster ikke et nytt
  gebyr.

Forklar på norsk hva som står for tur: påminnelse, purring med gebyr, eller
inkassovarsel. Finnes ikke verktøyet, har kunden ikke purreløpet. Hopp til
steg 4.

## Steg 3: Regler, satser og forbruker mot næringsdrivende

Forsinkelsesrenten endres hvert halvår, purregebyret når inkassosatsen
endres, og alt kan endres ved lovendringer. **Skriv aldri et beløp eller
en prosent uten å ha slått det opp.** Har kunden purreløpet, står satsene som
gjelder i dag, i `satser` i svaret fra `hent_purringer`. Er `satser_utdatert`
ikke tom, er satsene for halvåret ikke lagt inn. Da regnes renten bare fram til
halvårsskiftet, og krav med standardkompensasjon venter. Si det, og la brukeren
legge dem inn før noe sendes.

Ellers: `lov_oppslag("purregebyr og inkassovarsel, maksimalt gebyr og frister")`
og `lov_oppslag("forsinkelsesrente sats")`. Oppgi lov og paragraf.

Det modulen passer på, og som du skal forklare når brukeren spør:

- **Forbruker eller næringsdrivende.** Borettslag, sameier og foreninger
  regnes som forbrukere, når organisasjonsformen fra Enhetsregisteret står
  på kunden (`roret_organisasjonsform`: BRL, ESEK, SAM eller FLI). Ellers er
  et selskap næringsdrivende og en person forbruker. `l10n_no_debtor_class`
  på kunden overstyrer, og `l10n_no_debtor_class_effective` («Regnes som» på
  kundekortet) viser hva purringen bruker. Forbrukere kan få purregebyr, men
  aldri standardkompensasjon. Næringsdrivende kan få standardkompensasjon,
  men ikke både den og purregebyr for samme krav.
- **Gebyr** krever et varsel sendt tidligst 14 dager etter forfall, med ny
  frist. Antall gebyrbelagte varsler per krav er begrenset.
- **Forsinkelsesrente** løper fra forfall, og faktureres som en egen nota
  (utenfor MVA).
- **Inkasso:** det siste varselet før et krav sendes til inkasso har krav til
  innhold og frist. Vil brukeren sende til inkasso, anbefal et inkassobyrå.

## Før første kjøring: borettslag, sameier og foreninger

Har selskapet ingen purrekjøringer ennå, gjør dette før du anbefaler å
kjøre purreløpet:

```
odoo_call_read("credit.control.run", "search_count", args=[[]], company_id=<id>)
```

1. Spør: «Har dere borettslag, sameier eller foreninger blant kundene?»
2. Si hvordan Roret regner dem nå. Borettslag, sameier og foreninger er
   forbrukere i purringen: de kan få purregebyr, men aldri
   standardkompensasjon. Det gjelder bare når organisasjonsformen fra
   Enhetsregisteret står på kunden: BRL (borettslag), ESEK
   (eierseksjonssameie), SAM (tingsrettslig sameie) og FLI (forening, lag
   eller innretning). En kunde uten organisasjonsform regnes etter
   Selskap/Person, så et borettslag lagt inn for hånd eller fra en import er
   næringsdrivende til formen er hentet. Boligbyggelag (BBL) og
   samvirkeforetak (SA) er næringsdrivende. Med standardoppsettet får alle
   kunder purregebyr. Skillet betyr noe når et trinn er satt til
   «Automatisk» eller standardkompensasjon. Regelen er Rorets beslutning.
   Forsinkelsesrenteloven finnes ikke i `lov_oppslag` ennå, så si at
   § 3a ikke er kontrollert der, hvis brukeren spør om loven.
3. Svarer brukeren ja, finn kundene som mangler formen:

   ```
   odoo_search_read("res.partner", [["is_company","=",True],["parent_id","=",False],["customer_rank",">",0],["roret_organisasjonsform","=",False]], ["name","company_registry","l10n_no_debtor_class","l10n_no_debtor_class_effective"], limit=200, company_id=<id>)
   ```

   Foreslå dem som ser ut som borettslag, sameier eller foreninger, og la
   brukeren rette lista. Slå opp hver av dem på org.nr. med
   `sok_i_enhetsregisteret(query="<org.nr.>", company_id=<id>)`. Formen står i
   `verdier.roret_organisasjonsform`. Vis navn, org.nr. og form, vent på ja,
   og skriv formen på kunden:

   ```
   odoo_write("res.partner", [<kunde>], {"roret_organisasjonsform": "<kode>"}, company_id=<id>)
   ```

   Har kunden ikke org.nr., eller ikke Rorets oppslag i Enhetsregisteret,
   sett skyldnertypen i stedet, etter ja: `{"l10n_no_debtor_class": "consumer"}`.
4. Vil brukeren regne en forening som driver næring som næringsdrivende,
   sett `l10n_no_debtor_class` til `business` på den, etter ja.

## Steg 4: Velg handling

Spør brukeren hva de vil:

**(a) Send varselet i purreløpet** (anbefalt når kunden har det). Første gang:
gå gjennom «Før første kjøring» over. Ta bare med fakturaer der
`kan_sendes_naa` er true, og vis kundene, fakturaene og trinnet først:

```
send_purring(invoice_ids=[<faktura>, ...], company_id=<id>)
```

Det blir et kort brukeren godkjenner i Roret, med mottakerne, gebyret og
renten. Ingenting sendes før det er godkjent. Gebyr og rente lages av Roret, og
vaktene over gjelder. Varsler som går med brev eller telefon, gjør brukeren
selv på web under **Purring**.

**Skal en faktura vente** (avtalt utsettelse, klage, tvist):
`utsett_purring(invoice_id=<faktura>, til_dato="<ÅÅÅÅ-MM-DD>", grunn="<kort>")`.
Den daglige kjøringen hopper over den til datoen.

**Skal purringen gå av seg selv**, eller med andre dager, gebyr eller
minstebeløp: `oppdater_purreoppsett`. Også det er et kort, og det viser hva den
daglige kjøringen purrer neste gang. Nye trinn og tekster lages på web.

**(b) Vennlig påminnelse fra deg**, for et krav som ikke har nådd første
purretrinn, eller når kunden ikke har purreløpet. Den har ikke gebyr.

1. Les siste kontakt: `les_chatter(model="account.move", res_id=<faktura>, limit=5)`.
   Er det en tvist eller en avtale om betalingsutsettelse, stopp og si fra.
2. Skriv et kort utkast: fakturanummer, beløp, opprinnelig forfall,
   kontonummer og KID, og en høflig beskjed om å se bort fra påminnelsen hvis
   betalingen er på vei.
3. Hent hvem som følger fakturaen, fordi e-posten går til dem også:
   `odoo_search_read("mail.followers", [["res_model", "=", "account.move"], ["res_id", "=", <faktura>]], ["partner_id"])`.
   Vis alle mottakerne og teksten, og vent på ja.
4. Send på fakturaen så det logges der, og kontroller `notified_partner_ids`
   i svaret mot lista:

```
skriv_i_chatter(model="account.move", res_id=<faktura>, body="<tekst>", as_email=True, partner_ids=[<mottaker>], company_id=<id>)
```

**(c) Ring eller send SMS.** For store beløp eller viktige kunder er en
samtale ofte bedre. Foreslå `planlegg_aktivitet` på kunden, eller SMS med
`send_sms(..., dry_run=True)` først.

## Steg 5: Oppsummer

List hva som ble sendt eller planlagt, og hva som venter: krav som får
purring med gebyr neste gang purreløpet kjøres, og krav som nærmer seg
inkasso.

## Viktig

- Ett krav per kunde av gangen ved påminnelser fra deg. Ikke masseutsendelse.
- Aldri purr et krav uten å ha sjekket bank først (steg 1).
- Legg aldri gebyr på en påminnelse du sender selv, og lag aldri en gebyr-
  eller rentenota med `opprett_faktura`. Gebyr og rente går gjennom
  purreløpet, der vaktene gjelder. Har ikke kunden purreløpet: Roret-kunder
  kan be Roret slå det på. I Roret for Odoo er purreløpet ikke med ennå.
