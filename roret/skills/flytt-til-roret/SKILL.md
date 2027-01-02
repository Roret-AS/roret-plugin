---
name: flytt-til-roret
description: Flytter regnskapet fra Tripletex, Fiken, PowerOffice Go eller Uni Micro (også DNB Regnskap, SpareBank 1 Regnskap og Eika Regnskap) til Roret på en valgt dato — fram i tid, midt i året eller bakover i tid for å rydde. Forteller hva som skal lastes ned og hvor, kontrollerer SAF-T-fila, veileder importen av bilagene fram til datoen med åpne fakturaer, avstemmer på øre, arkiverer historikken og går gjennom alt som må gjøres før det gamle systemet sies opp. Veileder også flyttingen av kunder, salg, saker og abonnementer fra HubSpot. Bruk denne når brukeren vil bytte til Roret, flytte regnskapet, importere fra et annet regnskapsprogram, har en SAF-T-fil, vil flytte fra HubSpot, eller nevner noen av disse systemene.
---

# Flytte til Roret

Brukeren velger en **byttedato**. Alt til og med dagen før importeres fra det
gamle systemet, bilag for bilag, og alt fra datoen føres i Roret. Metoden er
den samme enten datoen er fram i tid, midt i året eller har passert. Ikke be
brukeren vente til årsskiftet når det ikke er en grunn til det.

| Kommer inn i Roret | Arkiveres i Roret |
|---|---|
| Bilagene til og med dagen før byttedatoen, med MVA-koder | SAF-T-filene for alle år i oppbevaringstiden |
| Inngående balanse for det første året som importeres | Bilag med vedlegg, og EHF-filene (XML) |
| Kontoplanen, kundene og leverandørene | MVA-meldinger, årsregnskap og skattemeldinger |
| Åpne fakturaer, med fakturanummer, forfall og KID | Rapportene fra det gamle systemet |

**Slik jobber du:** ett steg om gangen. Hver ⛔ er et stopp der brukeren ser
hva som skal skje og sier ja. Følg `roret-prinsipper`. Importen gjør brukeren
selv i Roret, under **Flytt regnskapsåret**. Du forbereder valgene, leser
prøvekjøringen og kontrollerer etterpå. Trykk aldri «Importer nå» for
brukeren, heller ikke med `odoo_call_button`.

`<D>` er byttedatoen, `<D-1>` dagen før, `<C>` selskapets id og `<K>`
kjøringens id.

## Fem faste regler

1. **Eldste år først.** Inngående balanse er summen av alt før det første
   året som importeres. Avklar derfor hvor langt tilbake historikken skal med
   før den første importen.
2. **Ingen inngående balanse for hånd,** og ingen bilag i Roret datert før
   perioden i den første fila, heller ikke kontoutskrifter. Balansen for hånd
   kommer i tillegg til importens, og bilag før perioden gjør at importen ikke
   lager den.
3. **En import kan ikke angres,** og et importert bilag endres ikke av en ny
   import. Les prøvekjøringen ferdig først.
4. **Hver MVA-termin og hver a-melding-måned sendes fra ett system.**
5. **Lås perioden sist,** og bare så langt alt er ferdig: avstemmingen er
   godkjent, MVA er gjort opp og årsoppgjøret er bokført (steg 8). Bilag og
   åpne poster i en låst periode blir ikke importert.

**Bare HubSpot?** Skal brukeren flytte kundene, salget, sakene eller
abonnementene fra HubSpot, og ikke regnskapet, følg
[kilder/hubspot.md](kilder/hubspot.md) og hopp over stegene under.

## Steg 1: Rammen

1. **Selskap:** bruk `firmaprofil`. Org.nr i SAF-T-fila skal være det samme.
2. **Kildesystem:** Tripletex, Fiken, PowerOffice Go eller Uni Micro. For
   Uni Micro: hvilken variant (se [kilder/unimicro.md](kilder/unimicro.md)).
3. **Byttedato.** Spør når brukeren vil starte, og finn løpet:

   | Løp | Byttedatoen | Slik går det |
   |---|---|---|
   | **Fram i tid** (vanligst) | En dato som ikke er kommet, helst den første i en måned | Sett opp Roret nå, prøvekjør tidlig, importer lukkede måneder underveis og resten etter datoen |
   | **Nyttår** | 1. januar | Roret brukes fra 1. januar. Hele året før importeres når desember er ferdig ført i det gamle systemet |
   | **Bakover, for å rydde** | Dagen etter den siste måneden som er ført i det gamle systemet | Det som er bokført, importeres som det er, også med feil. Måneder som ikke er ført, føres rett i Roret, og feilene rettes der (steg 9) |

   Årsskifte og ny MVA-termin gir minst å holde styr på, men er ikke et krav.
   Er datoen midt i en måned, må SAF-T-fila slutte `<D-1>`. Ellers kan bare
   siste dag i en måned velges.
4. **Hvor langt tilbake.** Året byttet skjer i, tas med fra 1. januar, så
   årsoppgjøret kan gjøres fra Roret. Vil brukeren ha tidligere år også, må
   de importeres først. År som ikke importeres, arkiveres (steg 10).
5. **MVA.** Finn den siste terminen som er levert, eller skal leveres, fra det
   gamle systemet:
   - **Byttet er ved starten av en termin:** terminen før leveres fra det
     gamle systemet, eller fra Roret hvis den ikke er levert ennå. Bestem
     hvilket før importen.
   - **Byttet er midt i en termin:** hele terminen sendes fra Roret. Den får
     bilagene før byttet fra importen og resten fra Roret. Den skal ikke
     leveres eller gjøres opp i det gamle systemet.

   Valget kan ikke endres av brukeren etter importen, og terminene som er
   valgt som levert, kan ikke sendes fra Roret.
6. **Lønn** kan byttes ved et annet månedsskifte enn regnskapet. Roret kan
   ikke ta inn hittil-i-år-tall for lønn fra brukeren, så årsskifte er
   enklest. Skal lønn byttes midt i året, følg «Lønn» i
   [metode.md](metode.md). Arbeidsforholds-ID-ene må videreføres likt.
7. **Årsoppgjøret for året før** gjøres ferdig der det er begynt. Kunden må
   beholde tilgangen til det gamle systemet til årsregnskap og skattemelding
   er levert.
8. **Hvem gjør hva.** Regnskapsføreren, eller den som har rollen Regnskap,
   importerer og godkjenner avstemmingen. Anbefal at regnskapsføreren er med
   første gang.

**Bare åpningsbalansen?** Avsluttes hele året i det gamle systemet og kunden
ikke vil ha bilagene i Roret, eller kan ikke SAF-T-fila importeres, kan bare
åpningsbalansen og de åpne fakturaene føres. Det er mer håndarbeid. Gjør steg
2 og 3 her, og følg så [metode.md](metode.md). Bruk aldri begge veiene i
samme selskap: da blir alt ført to ganger.

⛔ Oppsummer rammen og få ja: selskap, kilde, byttedato, første år som
importeres, siste MVA-termin fra det gamle systemet og den første fra Roret,
og med lønn: den siste lønnen der og den første i Roret.

## Steg 2: Last ned fra det gamle systemet

Les kildeveiledningen og gå gjennom eksportpakken med brukeren:
[Tripletex](kilder/tripletex.md) · [Fiken](kilder/fiken.md) ·
[PowerOffice Go](kilder/poweroffice.md) · [Uni Micro](kilder/unimicro.md).
Menystiene er hentet fra leverandørenes hjelpesider og kan ha endret seg.
Spør hva brukeren ser hvis et punkt ikke finnes.

**Nå, til prøvekjøringen:**

- **SAF-T** fra 1. januar og så langt året er ført, og én fil for hvert
  tidligere år som skal importeres.
- **Saldobalansen** per den datoen SAF-T-fila slutter.

**Når regnskapet er ferdig ført til og med `<D-1>`,** til den siste importen:

- **En ny SAF-T-fil** fra 1. januar til og med `<D-1>`, og saldobalansen per
  samme dato.
- **Åpne poster per faktura,** én liste for kundene og én for leverandørene,
  per `<D-1>`, som CSV eller Excel (.xlsx). Den må ha kunde- eller
  leverandørnummer (eller org.nr.), fakturanummer og restbeløp, og helst
  fakturadato, forfall, valuta og KID. For poster i valuta trengs restbeløpet
  både i valuta og i kroner. Uten lista står fakturaer fra før
  perioden som én sum per kunde.
- **Betalingskøen:** de utgående betalingene som venter, med KID eller melding
  per leverandørfaktura. Leverandørens KID står ofte bare der.
- **Leverandørenes bankkontoer.** De er ikke med i importen.

**Til arkivet, før tilgangen stenges:** resten av eksportpakken i
kildeveiledningen, med bilag og vedlegg som PDF per måned og EHF-filene.

Feil i regnskapet trenger ikke rettes før byttet. Dobbeltføringer, gamle
fordringer og manglende bilag kan ryddes i Roret (steg 9). Bare det som gjør
fila ubrukelig, må rettes først (steg 3).

## Steg 3: Prøvekjør

Gjør dette tidlig, også når byttedatoen er langt fram. Da er feilene kjent i
god tid. Prøvekjøringen skriver ingenting i regnskapet.

Sjekk først at brukeren har Flytt regnskapsåret, før du sender hen til
menyen:

```
flyttestatus(company_id=<C>)
```

- **Et svar, også uten flyttinger:** menyvalget er der. Gå videre. Er noe alt
  importert, står årene i `importert`.
- **Verktøyet mangler, eller sier at det ikke er satt opp:** Flytt
  regnskapsåret er ikke installert. En ny tenant i Roret har det. En tenant fra
  før det kom i malen, får det av Roret: be brukeren skrive til
  support@roret.no, og vent med steg 3.
- **Tilgangsfeil:** brukeren mangler rollen Regnskap. I Roret gir Roret den
  (support@roret.no). I Roret for Odoo gjør administratoren det.

Er det bokført noe før perioden i den første fila, stopp og finn ut hva det
er (fast regel 2):

```
odoo_search_read("account.move", [["state", "=", "posted"], ["date", "<", "<første dag i fila>"], ["company_id", "=", <C>]], ["name", "date", "ref", "journal_id"], limit=20, company_id=<C>)
```

1. Brukeren åpner Økonomi → tannhjulet → Flytt regnskapsåret, lager en ny
   kjøring, laster opp SAF-T-fila slik det gamle systemet lagde den (XML
   eller ZIP) og trykker «Les fila». Skal flere år med, tas det eldste først.
2. Under «Valg»:
   - **«Ta med bilag til og med»:** siste dag i den siste måneden som er
     ferdig ført, og `<D-1>` i den siste importen. Aldri senere enn `<D-1>`.
   - **«MVA-meldingen er levert fra det gamle systemet til og med»:** terminen
     fra steg 1. Valget gjelder det siste året i fila, ikke året det er nå. I
     en fil for et tidligere år er det som regel «Hele det siste året i fila».
     Les teksten som kommer under feltet, for den sier hvilke terminer som
     sperres, og hvilken som sendes først fra Roret.
   - **«Lag åpne poster per faktura»:** bare i den siste importen (steg 7).
   - **«Kontoer som føres på et annet kontonummer i Roret»:** foreslår Roret
     linjer, sammenligner regnskapsføreren navnene og velger «Bruk» eller
     «Ikke bruk» på hver.
3. Brukeren trykker «Start prøvekjøringen».

Når prøvekjøringen er klar, leser du den:

```
flyttestatus(company_id=<C>, limit=100)
```

Den gjeldende har `tilstand` lik `klar`. `viktigste` er setningene som står
øverst i rapporten, og `avvik` har `feil` (blir ikke importert), `advarsel` (se
på) og `info`. Er det flere avvik enn lista viser, leser brukeren dem under
«Avvik» på kjøringen. Gå gjennom `viktigste` sammen, og be brukeren
sammenligne resultatet, balansen og saldoene for bank, kundefordringer,
leverandørgjeld og MVA i rapporten med saldobalansen fra det gamle systemet.

⛔ **Stopp, og ta ut en ny fil,** når:

- `ny_fil_anbefales` er sann. Da mangler fila kundene, leverandørene eller
  begge, eller saldoene i den stemmer ikke med bilagene. `viktigste` sier hva.
  Den som tar ut fila, må ha tilgang til kundene og leverandørene i det gamle
  systemet. Tripletex sier ikke fra når den tilgangen mangler,
- perioden er feil, eller fila slutter (`fila_slutter`) før datoen dere skal
  importere til.

Er `kan_importeres` usann, må noe **rettes i Roret før importen** (steg 4): en
arkivert konto, en konto med samme nummer som en systemkonto, eller et valg som
er endret etter prøvekjøringen. Flere bankkontoer enn bankjournaler rettes også
der.

Andre feil i regnskapet stopper ikke importen. Skriv dem på en **ryddeliste**
(hva, bilag, beløp og termin) til steg 9.

En kjøring ingen har endret på 30 dager, blir satt til «Forkastet» og
grunnlaget slettet. Da leses fila i en ny kjøring.

## Steg 4: Gjør Roret klart

Importen lager selv kontoene som mangler, kundene, leverandørene, journalen
for bilagene og det som trengs for de åpne postene. Dette må være klart før
den:

- **Kundene og leverandørene legges ikke inn på forhånd.** Importen kjenner
  igjen bedrifter på org.nr. Privatkunder og andre uten org.nr. blir
  dubletter hvis de alt er lagt inn.
- **Bankkontoene.** Har fila én bankkonto og Roret én ubrukt bankjournal,
  ordner importen koblingen. Ellers sier «Det viktigste» hva som må gjøres.
- **Valuta.** Valutaer Norges Bank noterer, slår brukeren på selv under
  Regnskap → Bokføring → Valutakurser. En bankkonto i valuta skal ha sin egen
  bankjournal i valutaen før importen.
- **Leverandørenes bankkontoer.** Kontoene er låst for Assistent. Brukeren
  legger dem inn og gir selv godkjenningen for utbetaling (M5 i
  [metode.md](metode.md)). Det kan gjøres når leverandørene er importert.

Noe krever rollen Regnskap: Administrator, som kundens administrator i Roret
ikke har. Det gjør Roret for Roret-kunder, og administratoren hos bedriften i
Roret for Odoo. Trengs det, lag én e-post med alt. Vis den, og la brukeren
sende den. Vent med importen til Roret har svart, og be så brukeren trykke
«Oppdater prøvekjøringen».

```
Til: support@roret.no
Emne: Flytting til Roret: <selskap>, org.nr. <orgnr>

Vi flytter regnskapet fra <kildesystem> til Roret, med byttedato <dato>.
Vil dere gjøre dette i regnskapet vårt før vi importerer?

1. Bankjournaler: <navn, kode, kontonummer og valuta for hver som mangler>.
2. Systemkontoer som må få et annet nummer: <kontonumrene fra avvikene>.
3. Kontoer som er arkivert og må gjenopprettes: <kontonumrene>.
4. Valutaer Norges Bank ikke noterer: <valutaene>.

Hilsen <navn>
```

Ta bare med punktene som gjelder. Er det ingen, trengs ikke e-posten.

## Steg 5: Importer det som er ferdig ført

⛔ Vis før brukeren trykker: perioden, antall bilag, det `viktigste` sier om
MVA, saldoene som er sammenlignet, og avvikene som blir med.
Si at importen ikke kan angres. Får du ja, trykker **brukeren** «Importer nå»
og leser dialogen.

- **Flere år:** importer og kontroller det eldste før neste år prøvekjøres.
- **Flere måneder i samme år:** «Importer flere måneder» på den ferdige
  kjøringen, med en ny fil fra 1. januar. Bilag som er importert, importeres
  ikke på nytt.
- **Endret i det gamle systemet etterpå:** et importert bilag endres ikke.
  Avviket sier hvilket, og rettelsen føres som et nytt bilag i Roret.
  Importer derfor bare måneder som er lukket.

**Stopper importen fordi et senere år alt er importert,** viser meldingen
bilaget med inngående balanse. Det skal reverseres nøyaktig én gang, med
datoen i meldingen, før det tidligere året prøvekjøres på nytt. Viser
meldingen reverseringer som må bort, tas de først. Brukeren, og helst
regnskapsføreren, gjør det i Roret.

**Kontroller hver import** før den neste:

```
flyttestatus(migration_id=<K>, limit=100, company_id=<C>)
```

- **`stemmer` er sann:** hver konto, hver kunde og leverandør, og MVA per termin
  er lik det gamle systemet. Si det, og når det ble kontrollert.
- **`stemmer` er usann:** vis avvikene i `kontoer`, `reskontro` og `mva`, størst
  først. En konto med `stemmer_til_slutt` var ulik bare underveis i året. Finn
  bilagene bak de andre før neste år importeres.
- **`nye_bilag_etter_kontrollen` eller `endrede_bilag_etter_kontrollen` er over
  null:** noe er ført eller endret i perioden etterpå. Brukeren trykker «Avstem
  på nytt» på kjøringen, og du leser på nytt.
- **`importert` har `hull`:** et år eller noen måneder mangler mellom årene.

Kontrollen er mot SAF-T-fila. Sammenlign også saldoene per siste importerte dag
med saldobalansen brukeren tok ut av det gamle systemet:

```
odoo_formatted_read_group("account.move.line", [["parent_state", "=", "posted"], ["date", "<=", "<siste importerte dag>"], ["company_id", "=", <C>]], groupby=["account_id"], aggregates=["balance:sum"], context={"lang": "nb_NO"}, company_id=<C>)
```

Sammenlign balansekontoene. Resultatkontoene i denne lista har med tidligere
år når flere år er importert, så dem sammenligner du med
`["date", ">=", "<1. januar>"]` i tillegg.

## Steg 6: Jobb i Roret fra byttedatoen

Fra `<D>` føres alt nytt i Roret, også om den siste importen ikke er gjort.
Det gamle systemet brukes bare til å føre ferdig det som gjelder før datoen.
Gå gjennom dette med brukeren:

- **Fakturaer** med dato fra `<D>` lages i Roret, i Rorets nummerserie. Stopp
  faste fakturaer i det gamle systemet.
- **Leverandørfakturaer** føres der bilagsdatoen hører hjemme, bare ett sted.
- **Ingen bilag i Roret datert før `<D>`** før den siste importen er
  kontrollert.
- **Innbetalinger på gamle fakturaer** blir stående uavstemt i banken til de
  åpne fakturaene er importert. Ikke før dem mot en annen konto imens.
- **Betalinger** til leverandører for gamle fakturaer går fra ett system. Avtal
  hvilket, så ingenting betales to ganger.
- **Inngående balanse mangler, eller er foreløpig,** til importen er ferdig.
  Bank, kundefordringer og gjeld viser derfor ikke riktig saldo ennå.
- **Ikke lås perioden** før `<D>` ennå.

## Steg 7: Den siste importen, med åpne fakturaer

Når det gamle systemet er ferdig ført til og med `<D-1>`:

1. Hent den nye SAF-T-fila, saldobalansen og de to listene over åpne poster,
   alle per `<D-1>` (steg 2).
2. «Importer flere måneder», eller en ny kjøring hvis dette er den første.
   Sett datoen til `<D-1>`, kontroller MVA-valget, kryss av «Lag åpne poster
   per faktura» og last opp begge listene.
3. Prøvekjør. Kontroller antall og sum av de åpne postene for kundene og for
   leverandørene mot listene, og at summen stemmer med reskontroen. Avvik av
   typen `aapne` sier hvilken kunde eller leverandør det gjelder.
4. ⛔ Samme godkjenning som i steg 5. Brukeren trykker «Importer nå».

Etterpå kobles innbetalingene som har ventet, mot fakturaene (`avstem-bank`).
De åpne fakturaene er alt sendt fra det gamle systemet, så de skal ikke sendes
til kunden på nytt. Purrehistorikken er ikke med: purringen i Roret begynner
på første trinn.

Dukker det opp et bilag for tiden før `<D>` etter den siste importen, føres det
rett i Roret, ikke i det gamle systemet. Gjelder det en termin som er levert
derfra, se steg 9.

⛔ **Ingen åpen leverandørfaktura betales fra Roret** før KID-en er
kontrollert mot betalingskøen i det gamle systemet, og leverandørens bankkonto
er godkjent. Følg «KID på åpne leverandørfakturaer» i
[metode.md](metode.md). Et fakturanummer er aldri en KID, selv når
kontrollsifferet stemmer.

## Steg 8: Avstem, godkjenn og lås

Rapporten på kjøringen sammenligner hver konto per måned, hver kunde og
leverandør, og MVA per termin med det gamle systemet. Les den for alle årene med
`flyttestatus(company_id=<C>, limit=100)`, og gå gjennom:

| # | Kontroll | Slik |
|---|---|---|
| 1 | Ingen bilag ble stoppet | `avvik.feil` er 0 for hvert år, og `importert` har ingen hull |
| 2 | Saldoene per `<D-1>` er lik saldobalansen fra det gamle systemet | Kallet i steg 5, og rapporten |
| 3 | Åpne poster per kunde og leverandør er lik listene | `aapne_poster` og `reskontro`. Stikkprøv de største, og alle over ett år |
| 4 | Banksaldoen er lik kontoutskriften, i kontoens valuta | `likvidbeholdning(company_id=<C>, as_of_date="<D-1>")` |
| 5 | MVA per termin er lik det gamle systemet | `mva`. Er terminen delt ved byttet, sammenlignes den til og med `<D-1>` |
| 6 | De leverte terminene er registrert | `registrert_som_levert` i `mva`. Er den usann, fører brukeren beløpet fra kvitteringen |

Betalingene i historikken er koblet mot de eldste postene først, ikke slik det
gamle systemet hadde dem. Lista over åpne fakturaer er derfor fasiten for hva
som er betalt.

⛔ Alle avvik er rettet eller forklart. Brukeren, og helst regnskapsføreren,
godkjenner avstemmingen **før** ryddingen begynner. En rettelse i Roret i den
importerte perioden vises etterpå som et avvik mot det gamle systemet, og det
er riktig at den gjør det.

**Lås bare så langt alt er ferdig,** ikke automatisk til `<D-1>`. En
Roret-kunde kan ikke flytte datoen tilbake selv. Finn datoen for hver lås:

- **MVA:** siste dag i den siste terminen som er levert og gjort opp. Sendes
  terminen før byttet fra Roret, låses den først når meldingen er godkjent og
  oppgjøret er bokført. Oppgjøret dateres i terminen.
- **Regnskapet:** ikke lenger enn MVA-låsen. Gjøres årsoppgjøret fra Roret,
  ikke lås 31. desember det året før det er bokført. Avskrivninger og
  avslutningsbilaget dateres da.
- **Rettelser:** en periode som skal rettes i steg 9, låses etterpå.

⛔ Vis de to datoene og hva som gjenstår før resten kan låses. Etter ja lager du
forslaget, og brukeren godkjenner det i Roret:

```
laas_periode(regnskap_til="<dato>", mva_til="<dato>", company_id=<C>)
```

Brukeren kan også låse selv under Økonomi → Bokføring → Lås periode. I Roret for
Odoo finnes ikke verktøyet. Der låser brukeren under Regnskap → Konfigurasjon →
Innstillinger, Låsedatoer. Les datoene tilbake:

```
odoo_search_read("res.company", [["id", "=", <C>]], ["fiscalyear_lock_date", "tax_lock_date"])
```

## Steg 9: Rydd i Roret

Gå gjennom ryddelista fra steg 3 og 8. Endre aldri et importert bilag. En feil
rettes ved at hele bilaget reverseres og føres riktig på nytt, med
dokumentasjon (bokføringsloven § 9, bekreft med `lov_oppslag`). Foreslå én
rettelse om gangen, og la brukeren godkjenne.

- **Gjelder feilen en MVA-termin som sendes fra Roret,** er rettelsen med i
  meldingen når den er ført før meldingen sendes.
- **Gjelder feilen en termin som er levert fra det gamle systemet,** rettes
  meldingen med en endringsmelding, senest tre år etter leveringsfristen
  (skatteforvaltningsloven § 9-4, bekreft med `lov_oppslag`). **Roret kan ikke
  sende endringsmeldingen ennå.** ⛔ Stopp før du fører rettelsen, og avklar
  med regnskapsføreren hvordan den leveres utenfor Roret og hvilken dato
  rettelsen skal ha. Får rettelsen MVA-kode og en dato i en termin Roret
  sender, blir den med i den meldingen. Den må ikke meldes to ganger.
- **Før liste over rettelsene:** bilag, beløp, termin og grunn. Den forklarer
  avvikene mot det gamle systemet, og arkiveres med rapporten.

## Steg 10: Arkiver historikken

SAF-T-filene som er lest i Flytt regnskapsåret, listene over åpne poster og
rapporten ligger alt i «Regnskapshistorikk». Bilagene med vedlegg lastes opp
som PDF per måned under «Bilag og vedlegg» på kjøringen. Det kan gjøres etter
importen.

Resten lastes opp av brukeren i dokumentarkivet i nettleseren, ikke gjennom
samtalen: SAF-T for årene som ikke ble importert, hovedbok, MVA-meldinger,
årsregnskap og EHF-filene. Foreslå mappen «Regnskap og skatt / Historikk
<system> / <år>» med begrenset tilgang, fordi filene har personopplysninger.
Finn dem med `hent_dokumenter`, og legg dem riktig med `flytt_dokument`.

Oppbevaringstiden er fem år etter regnskapsårets slutt (bokføringsloven
§ 13). Paragrafen er endret fra 1. januar 2027, blant annet om oppbevaring av
elektroniske fakturaer i opprinnelig format, så ta vare på EHF-filene (XML),
ikke bare PDF-ene. Bekreft med `lov_oppslag` («oppbevaring av
regnskapsmateriale») og oppgi paragrafen.

## Steg 11: Før det gamle systemet sies opp

Gå gjennom sjekklista i kildeveiledningen punkt for punkt. Det som angår
Roret:

- **EHF:** det gamle systemet må frigi org.nr i Peppol først. Deretter
  registreres selskapet som EHF-mottaker fra Roret: Roret-kunder sier fra til
  Roret, og i Roret for Odoo gjør administratoren det. Fra 1. januar 2027 må
  bokføringspliktige sende e-faktura til andre bokføringspliktige som kan
  motta det (bekreft med `lov_oppslag`), så EHF bør være på plass fra første
  dag.
- **Bank:** Roret-kunder avtaler bankintegrasjonen med Roret. Inntil den er
  på plass, kan kontoutskrifter (camt.053) lastes ned fra nettbanken og leses
  inn i Roret.
- **KID:** banken må levere OCR-fila til Roret. De åpne fakturaene har
  beholdt sin opprinnelige KID, så innbetalinger på gamle fakturaer finner
  riktig faktura.
- **Altinn:** det gamle systemets tilgang trekkes tilbake etter siste
  innsending derfra, og Roret får sin. Er en endringsmelding fra steg 9 ikke
  levert, vent med oppsigelsen til den er avklart.

## Steg 12: Etter første termin i Roret

Sammenlign MVA-meldingen med bilagene for terminen før den sendes. Er
terminen delt ved byttet, skal den ha bilagene fra importen fram til `<D-1>`
og bilagene fra Roret etterpå. Sjekk at oppgjøret for den siste terminen fra
det gamle systemet (2740) er avstemt mot betalingen, og at ingen åpen post er
betalt to ganger. Lås så det som ble stående åpent i steg 8, når terminen er
gjort opp, og 31. desember når årsoppgjøret er bokført.
