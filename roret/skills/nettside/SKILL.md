---
name: nettside
description: Bygger og endrer nettsiden i Roret av faste seksjoner med kundens farger og skrift: sider, skjemaer, kalkulatorer, bilder, menyer, omdirigeringer, SEO og kode i head. Bruk når brukeren vil lage en ny side, endre tekst, legge til et skjema eller en kalkulator, eller rydde i menyen.
---

# Nettside

Alt på nettsiden kan bygges herfra: sider, deler av siden som header og footer,
kode i `<head>`, bilder, menyer og omdirigeringer. De rå verktøyene er stengt for
det, fordi en side kan kjøre kode.

Skriveregler: `roret-prinsipper`.

## Steg 1: Se hva som finnes

```
hent_nettsted()
hent_nettsted(website_id=<id>)
les_nettside(website_id=<id>, url="/")
hent_nettsideseksjoner(website_id=<id>)
```

Svaret fra `les_nettside` har `versjon`, og `spraak_ulike` sier om et annet språk
har egen tekst.

`hent_nettsideseksjoner` gir seksjonene sidene bygges av, og kundens tema:
fargene, skriften og logoen fra selskapets merkevare i Roret, med kontrasten regnet
ut. Seksjonene er `topp`, `arbeidssituasjon`, `demonstrasjon`,
`tekst_bilde`, `kort`, `priser`, `sporsmal`, `skjema` og
`referanser`. Hver har `bruk` (når den passer), `variasjon` (hva som kan gjentas
eller tas bort), `felt` (hva hver `[[plassholder]]` skal ha) og `html`.
`tema.kilde` sier for `primaer`, `sekundaer` og `skrift` om verdien kom fra
selskapet eller er `standard`. Står noen av dem på `standard`, si til brukeren
hva som mangler: det settes i dokumentoppsettet for selskapet, og gjelder da også
fakturaene og tilbudene.

## Steg 2: Endre

**Små endringer på en side som finnes:** bruk `endringer`. De er eksakte
tekstbytter, og alle må treffe, ellers skjer ingenting. Tom `ny` fjerner teksten.

```
lagre_nettside(website_id=<id>, url="/", versjon=<versjon>, endringer=[
    {"gammel": "<h1>Gammel tittel</h1>", "ny": "<h1>Ny tittel</h1>"},
])
```

**Temaet først:** legg `tema_kode` i `<head>` før den første siden med seksjoner.
Les koden som står der, og legg temaet til med en endring. Står det en
`<style id="roret-tema">` der fra før, bytt hele den med den nye.

```
les_nettside(website_id=<id>, felt="head")
lagre_nettstedkode(website_id=<id>, felt="head", innhold=<det som sto der + tema_kode>,
                   versjon=<versjon>)
```

**Ny side:** sett den sammen av seksjonene, i den rekkefølgen leseren trenger dem:
`topp` eller `arbeidssituasjon` først (sidens eneste `<h1>`), og et `skjema` eller en tydelig knapp
til slutt. Bytt hver `[[plassholder]]` med tekst, og skriv `&amp;` for `&`. Ingen
`[[ ]]` skal stå igjen. Hvert bilde har alt-tekst som sier hva det viser. Ikke
legg farger, skrifter eller `style` i seksjonene: fargene kommer fra temaet.
Priser hentes fra Roret, aldri fra hukommelsen.

Bruk `arbeidssituasjon` med en knapp til `#demonstrasjon` når du viser en
oppgave. Bruk `demonstrasjon` én gang med tre skjermbilder. Merk eksempeldata
og KI-illustrasjoner tydelig. Les `kvalitetsfunn` fra en prøvekjøring med
hele innholdet. Kontroller også lenkemål, kontrast og tastatur i utkastet.

Fri HTML bare når ingen seksjon passer. Bruk da `<section class="rt">` med
`container`, `row` og `col-12 col-lg-*`, og klassene `rt-knapp`, `rt-ingress` og
`rt-flate`, så den får temaet og virker på mobil.

`innhold` er det som skal stå i siden. Verktøyet pakker det inn i nettstedets
layout. En ny side er upublisert til du sier noe annet, så vis den til brukeren
før du publiserer.

```
lagre_nettside(website_id=<id>, url="/borettslag/brann", navn="Brann",
               innhold="<section class=\"rt rt-topp …\">…</section>…",
               seo_tittel="…", seo_beskrivelse="…")
lagre_nettside(website_id=<id>, url="/borettslag/brann", publisert=True)
```

**En side som fantes før seksjonene:** endre den med `endringer` slik den er bygget.
Bygg den om med seksjonene bare når brukeren ber om det.

**Bilder:** last opp først, og bruk adressen du får tilbake. Ligger bildet på
nett, gi `url`: Roret henter det selv, så fila går ikke gjennom samtalen.
`innhold_base64` er for små filer som ikoner, høyst 3 MB. En SVG skriver du rett i
siden. Bruk bare bilder kunden har rett til å bruke.

```
last_opp_nettsidebilde(website_id=<id>, navn="<filnavnet>", url="<adressen til bildet>")
last_opp_nettsidebilde(website_id=<id>, navn="<filnavnet>", innhold_base64=<base64>)
```

Når Markedsbilder er installert, kan du velge en godkjent fil og bruke
webkopien i et privat utkast. Angi bare én adresse i hvert `srcset`.

```
hent_markedsbilder(kanal="nett")
last_opp_nettsidebilde(website_id=<id>, navn="<filnavnet>", bibliotek_id=<id>)
```

**Skjemaer:** bruk seksjonen `skjema`. Den sender til CRM med det innebygde skjemaet og
har CSRF-tokenet. Feltnavnene er feltene i `crm.lead` og må ikke døpes om. Lag
takkesiden den sender til (`skjema_takk`) før skjemaet publiseres. Avkrysning for
samtykke til markedsføring kan ikke lages her, fordi den er Rorets samtykkeboks.

**Header, footer og annet på alle sidene:** `lagre_nettsidedel`, med `arver_fra`
og `<xpath>`. `position="before"` og `"after"` på en enkel XPath (`//main`,
`//div[@id='x']`) går rett gjennom med vanlig innhold, og alt annet blir et forslag. **CSS, meta-tagger og JSON-LD for hele nettstedet:**
`lagre_nettstedkode`. Andre elementer der blir et forslag. **Meny og gamle adresser:** `lagre_nettsidemeny` og
`lagre_omdirigering`. Flytter du en side, lag en 301 fra den gamle adressen.

## Skript og kalkulatorer

Nytt JavaScript blir et forslag: `status` er `venter_paa_godkjenning`, og et
menneske ser koden og godkjenner den i Roret. Si det til brukeren,
og ikke prøv å komme rundt det. Svarer verktøyet at Roret ikke kan lage et forslag
ennå, må brukeren gjøre det på web eller slå på verktøyet for basen.

Prøv med `dry_run=True` først. Da ser du hva kontrollen finner, uten at noe
skrives. Det som står på siden fra før, teller ikke, så en tekstendring på en side
med skript går rett gjennom.

Skriv JavaScript som XML: `&lt;` og `&gt;` for `<` og `>`, eller bruk `!=`. Rør
aldri en `<script>` uten at brukeren ba om det.

## Det som ikke går

QWeb-uttrykk som kaller noe (`request.env…`, `.sudo()`, `search()`), `t-raw`,
ukjente direktiver, to attributter med samme navn og elementer inne i `<script>`
eller `<style>` nektes, og godkjenning hjelper ikke. Trengs data fra Roret på en
side, er et lesende uttrykk som `t-out="product.name"` mulig som forslag. Trengs
mer, må det bli en modul.

Stier Roret selv bruker (`/web`, `/my`, `/odoo` …) kan ikke brukes. Maler fra
Enterprise-moduler leses og arves ikke.

## Steg 3: Sjekk

Åpne siden anonymt, på mobil og på PC, og se at den ser riktig ut før du sier at
den er ferdig: at toppen og knappene har kundens farger, at kortene stables på
mobil, og at skjemaet sendes. Si hva du endret, og lenk til siden.
