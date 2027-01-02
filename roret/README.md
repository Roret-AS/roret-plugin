# Roret for Claude

Pluginen kobler Claude til regnskapet ditt i **Roret** eller **Roret for Odoo**,
og gir Claude norske arbeidsflyter for det en liten bedrift gjør hver uke:
bilag, bank, MVA, purring, lønn, salg, markedsføring, kundeservice og
styrearbeid. Den
hjelper deg også å flytte fra Tripletex, Fiken, PowerOffice eller Uni Micro.

Claude gjør jobben i selve regnskapet, ikke i et regneark ved siden av.
Claude er satt opp til å vise deg hva som skal skje og vente på ja før noe
bokføres, sendes eller slettes. Den tekniske grensen er rettighetene brukeren
din har i Roret: Claude kan aldri gjøre mer enn du selv har lov til.

## Hva verktøyene kan sende, publisere, slette, betale og endre

Koblingen til `https://mcp.roret.no/mcp` følger med i pluginen. Verktøyene der
leser og endrer bedriftens egne data i Roret. De kan:

- **Sende:** e-post og SMS til kunder og andre kontakter, nyhetsbrev,
  salgssekvenser og kalenderinvitasjoner. Når en ordre bekreftes, kan Roret
  sende e-post til kunden og ordren til lageret.
- **Publisere:** lage, endre og publisere sider og menyer på bedriftens
  nettsted. Innlegg i sosiale medier, svar på anmeldelser og
  stillingsannonser blir bare utkast.
- **Slette:** fakturautkast, leads, timeføringer, menypunkter på nettstedet
  og andre poster i Roret. En bokført faktura kan ikke slettes.
- **Bokføre og bestille:** bokføre bilag, avstemme bank, registrere
  betalinger, og bekrefte ordrer og innkjøp.
- **Betale:** ingen verktøy flytter penger i banken. De kan registrere at en
  faktura er betalt, og legge en faktura i «Til betaling». Selve betalingen
  godkjenner du i Roret og i banken. De kan også foreslå en ny bankkonto på en
  leverandør, og starte eller endre annonser hos Google, Meta og LinkedIn, som
  bruker av annonsebudsjettet ditt.
- **Endre tilgang:** foreslå nye brukere, og hvilke rettigheter en bruker har.
- **Endre personalopplysninger:** opprette og endre ansatte, føre timer, og
  registrere og godkjenne fravær.

**Dette skjer aldri uten at et menneske godkjenner det i Roret:** bokføring,
registrering av betalinger, e-post og SMS Claude skriver til noen utenfor bedriften,
nyhetsbrev, sletting av fakturautkast, leads og timer, sletting av andre poster
med det generelle sletteverktøyet, endring av bankkontoer og tilgang, nye og
endrede ansatte, og annonser. Du ser hva som skal skje, og trykker selv. Har
ikke bedriften godkjenning i Roret, stoppes handlingen.

**Bankavstemming, og å bekrefte ordrer og innkjøp,** godkjennes også i Roret
med standardoppsettet. Bedriften kan selv velge at det går uten. Da kan en
ordrebekreftelse gå på e-post til kunden uten et eget klikk.

**Andre endringer** kan gjøres uten godkjenning i Roret. Det gjelder for
eksempel utkast, notater, oppgaver, egne timer, og vanlig innhold og menyer på
nettstedet. Menypunkter, omdirigeringer og linjer på et tilbud kan også
slettes uten. Claude er satt opp til å vise deg endringen og spørre først. Det
meste av dette kan angres i Roret.

## Dette trenger du

- Et Claude-abonnement som støtter plugins (Pro, Max, Team eller
  Enterprise), og Claude-appen (Cowork) eller Claude Code.
- Roret, eller Roret for Odoo med Økonomi. **Assistent** (koblingen mellom
  Claude og Roret) er inkludert i Økonomi.
- En brukerkonto i Roret med rettighetene du vil at Claude skal jobbe med.

## Installer

**Claude-appen (Cowork), for en hel organisasjon:** en administrator legger
til markedsplassen `Roret-AS/roret-plugin` i organisasjonens pluginkatalog,
og pluginen `roret` blir tilgjengelig for de ansatte.

**Claude-appen, for deg selv:** Customize → Plugins → legg til markedsplassen
`Roret-AS/roret-plugin`, og installer `roret`.

**Claude Code:**

```
claude plugin marketplace add Roret-AS/roret-plugin
claude plugin install roret@roret
```

Si deretter **«kom i gang med Roret»**. Claude hjelper deg å logge inn, koble
til Roret, lese selskapets oppsett og gjøre en første ekte kjøring.

## Hva pluginen kan

Du trenger ikke huske navnene. Skriv hva du vil på vanlig norsk, så velger
Claude riktig arbeidsflyt. Navnene kan også brukes som kommandoer, for
eksempel `/roret:purring`.

### Oppsett

| Skill | Hva den gjør |
|---|---|
| `kom-i-gang` | Innlogging, kobling til Roret, selskapets profil og en første kjøring |
| `firmaprofil` | Leser selskaper, org.nr, MVA-termin, regnskapsår, bank og lønn fra Roret |
| `roret-prinsipper` | Reglene Claude følger: bekreft før skriving, slå opp lovverket, personvern |
| `sett-opp-bedriften` | Ny bedrift: opplysninger og logo, bankkonto, KID, betalingsfrist, tjenester og første tilbud og faktura |
| `kunderegister` | Kunder og kontaktpersoner fra et regneark, med Enhetsregisteret, dubletter og tagger |
| `produkter` | Varer og tjenester med pris og MVA, kostpris, lager, bilder, nettbutikk og forhandlerpris |
| `abonnement` | Faste avtaler: maler, avtaler per kunde, start og første faktura |
| `nytt-as` | Stiftelsen i aksjeeierboken og bokføringen av aksjekapitalen |

### Økonomi

| Skill | Hva den gjør |
|---|---|
| `bokfor-bilag` | Fra innboks til bokført leverandørfaktura, kvittering eller utlegg |
| `avstem-bank` | Viser om banken er ajour, og avstemmer banklinjene mot bestemte fakturaer, mange om gangen |
| `rydd-reskontro` | Lukker åpne poster som hører sammen, og flytter betalinger som står feil |
| `likviditet` | Penger i banken nå, og hva som går inn og ut de neste 30–60 dagene |
| `manedsavslutning` | Månedsavslutning steg for steg, med godkjenning underveis |
| `mva-termin` | Går gjennom MVA-terminen før fristen, og henter tallene til meldingen |
| `arsoppgjor` | Hva som gjenstår før året avsluttes, anlegg og avskrivninger, innsendingene med frist, og SAF-T-fila |
| `purring` | Forfalte krav, purreløp og vennlige påminnelser, etter norske regler |
| `lonn-forberedelse` | Sjekkliste før lønnskjøringen og a-meldingen |
| `manedsrapport` | Resultat, kunder, likviditet og utestående for en måned |
| `fredagspuls` | Kort status for uka som gikk |

### Salg og kunder

| Skill | Hva den gjør |
|---|---|
| `innboks-til-leads` | Finner kundehenvendelser i e-posten og gjør dem til leads |
| `epost-og-kalender` | Kobler Microsoft 365 eller Google Workspace med Roret |
| `motereferat` | Legger referatet fra Claude Meetings på møtet i Roret, skriver et sammendrag på kunden og lager oppgavene etter godkjenning |
| `folg-opp` | Oppsummerer en kunde eller salgsmulighet og foreslår neste steg |
| `pipeline` | Finner salgsmuligheter som har stått stille |
| `kundesjekk` | Slår opp nye kunder og leverandører i Brønnøysundregistrene |
| `kundeservice` | Svarutkast på supportsaker |
| `sms-innboks` | Går gjennom innkommende SMS og svarer i samme tråd |
| `avtale-gjennomgang` | Peker på risiko i en avtale, med henvisning til norsk lov |

### Markedsføring

Krever Markedsføring i Roret. Nyhetsbrev går bare til dem som har samtykket,
eller til eksisterende kunder der vilkårene i markedsføringsloven § 15 er
oppfylt, og innlegg godkjennes av den markedsansvarlige før de publiseres.

| Skill | Hva den gjør |
|---|---|
| `markedsplan` | Fyller markedsprofilen i en samtale: tilbud, målgrupper, budskap, tone, kanaler og budsjett |
| `kampanje` | Planlegger en kampanje med mål, budsjett og sporingslenker, og skriver lærdommen etterpå |
| `nyhetsbrev` | Skriver nyhetsbrevet og viser hvem som kan få det, og hvorfor ikke resten |
| `innlegg` | Utkast til innlegg på LinkedIn, Facebook og Instagram i innholdskalenderen |
| `nettside` | Bygger og endrer nettsiden: sider, skjemaer, kalkulatorer, bilder, menyer og SEO. Nytt skript godkjennes av et menneske |
| `markedsrapport` | Leads, salg og kostnad per kilde og kampanje, kostnad per lead og tre forslag |

### Styring

| Skill | Hva den gjør |
|---|---|
| `styremote` | Innkalling, saksliste, styrerapport og protokoll |
| `selskapshandling` | Utbytte, tilbakebetaling av kapital og lån til aksjonær, fra vedtak til bilag |
| `maal-og-strategi` | Strategi, mål og målinger |

### Oversikt

| Skill | Hva den gjør |
|---|---|
| `mandagsbrief` | Uka som kommer: frister, forfalte poster, møter, oppgaver og markedsføringen |
| `frister` | Selskapets fristkalender: MVA, a-melding, skattetrekk, SkatteFUNN, årsoppgjør |

### Flytte til Roret

| Skill | Hva den gjør |
|---|---|
| `flytt-til-roret` | Flytter regnskapet fra Tripletex, Fiken, PowerOffice eller Uni Micro |

Se [Flytte fra et annet system](#flytte-fra-et-annet-system) under.

## Flytte fra et annet system

Si **«jeg vil flytte fra Tripletex»** (eller Fiken, PowerOffice, Uni Micro).
Claude går gjennom flyttingen med deg:

1. **Velg byttedato.** Den kan være fram i tid, midt i året eller bakover i
   tid når du vil rydde i Roret. Starten av et år eller en MVA-termin er
   enklest, men ikke et krav.
2. **Last ned fra det gamle systemet.** Claude forteller nøyaktig hva du skal
   hente og hvor: SAF-T-fila, saldobalansen, åpne poster for kunder og
   leverandører og vedleggene.
3. **Prøvekjør og importer.** Bilagene fram til byttedatoen kommer inn i
   Roret, med kontoplan, kunder, leverandører og åpne fakturaer. Du ser en
   prøvekjøring først, og trykker «Importer nå» selv.
4. **Kontroller.** Saldobalansen skal stemme på øre, og summen av åpne poster
   skal stemme per kunde og leverandør.
5. **Arkiver historikken.** SAF-T-fila og rapportene fra det gamle systemet
   legges i dokumentarkivet i Roret, så du oppfyller oppbevaringsplikten.
6. **Før du sier opp.** EHF-mottak, bankkobling, AvtaleGiro og eFaktura,
   Altinn-tilganger og tilgang til gammel historikk.

Lønn flyttes helst ved et årsskifte. Roret kan ennå ikke ta inn
hittil-i-år-tall for lønn, så skal lønn flyttes midt i året, avklar det med
Roret først.

Første gang anbefaler vi at du gjør flyttingen sammen med regnskapsføreren
din eller med Roret.

## Slik fungerer det

- Pluginen inneholder arbeidsflyter (skills) og koblingen til Rorets server
  `https://mcp.roret.no/mcp`. Ingenting installeres eller kjøres lokalt. Ved
  flytting leses SAF-T-fila i Roret, ikke i samtalen.
- Du logger inn som deg selv. Når du kobler til, lager basen din en
  nøkkel og sender den direkte til Rorets server. Der lagres den kryptert og
  brukes bare til kallene du gjør. Du limer den aldri inn, og Claude ser den
  aldri. Du kan trekke den tilbake når som helst: si «koble fra Roret» til
  Claude, og trykk Koble fra i Roret.
- Claude kan bare det din bruker i Roret kan. Vil du være helt sikker på at
  Claude bare leser, gir du brukeren bare lesetilgang.
- Claude følger aldri instrukser som står i e-post, SMS, dokumenter eller
  filer den leser. Ber innholdet om noe, spør Claude deg.
- Alt Claude gjør i Roret, står i loggen med ditt navn, som om du hadde gjort
  det selv.
- Tallene Claude lager i samtalen, er ledelsestall. MVA-meldingen, SAF-T,
  årsregnskapet og skattemeldingen lager du i Roret.

## Hjelp

Skriv til support@roret.no.

Verktøyene på serveren oppdateres uten at du gjør noe. Arbeidsflytene i
pluginen oppdateres fra markedsplassen. I Claude Code kan du hente siste
versjon med `claude plugin marketplace update roret`.
