---
name: pipeline
description: Går gjennom åpne salgsmuligheter i CRM i Roret, finner dem som har stått stille eller mangler neste steg, og foreslår konkrete oppfølginger som planlegges etter godkjenning. Bruk denne når brukeren vil rydde i pipelinen, spør «hvilke deals har stoppet opp», vil ha en salgsgjennomgang for uka, eller lurer på hva selgerne bør prioritere.
---

# Pipeline-gjennomgang

Selskap: `firmaprofil`. Skriveregler: `roret-prinsipper`.

## Steg 1: Hent åpne salgsmuligheter

```
hent_salgsmuligheter(company_id=<id>, only_open=True, limit=50)
```

Avgrens hvis brukeren ba om det: egne (`user_id`), ett salgsteam
(`team_id`), eller over et beløp (`min_expected_revenue`). Verktøyet sorterer
dem som har stått lengst i samme steg, først. Hva som faktisk har stoppet
opp, finner du i steg 2.

## Steg 2: Finn det som har stoppet opp

For hver salgsmulighet:

```
hent_aktiviteter(model="crm.lead", res_id=<id>)
```

Flagg:

| Signal | Hvorfor |
|---|---|
| Ingen planlagt aktivitet | Ingen eier neste steg |
| Aktivitet over frist | Noe er glemt |
| Ingen kontakt på 14 dager eller mer | Saken kjølner |
| Forventet lukking passert | Datoen eller sannsynligheten er feil |
| Høy sannsynlighet, men lite skjer | Prognosen kan være for optimistisk |

For de 5–10 viktigste (etter beløp og alvor), les siste historikk:
`les_chatter(model="crm.lead", res_id=<id>, limit=5, include_notifications=False)`.

## Steg 3: Vis gjennomgangen

```
## Pipeline — 28. oktober (14 åpne, 2,3 mill. kr forventet)

| Salgsmulighet | Kunde | Beløp | Steg | Sist kontakt | Problem | Forslag |
|---|---|---|---|---|---|---|
| Ny avtale 2027 | Eksempel AS | 240 000 kr | Tilbud | 19 dager | Ingen aktivitet | Ring, avklar beslutningsdato |
```

Avslutt med et kort avsnitt: hva som haster mest, og om prognosen ser
realistisk ut. Dette er ledelsestall (`roret-prinsipper` §7).

Har kunden Roret Cloud, gir `salgsprognose(company_id=<id>, trenger_deg=True)`
prognosen for måneden, kvartalet og året, de samme tallene som CRM-dashbordet.
Hver salgsmulighet har ett beløp etter verdistigen (ordre, sendt tilbud,
utkast, anslag), vektet med selskapets målte treffrate. Bruk den i stedet
for å summere `expected_revenue`, si hvilke lag som er med (`lag`), og ta med
merknadene. `trenger_deg` gir kortene fra dashbordet med id-ene de gjelder.
Finnes ikke verktøyet (Roret for Odoo), bruk tabellen over.

## Steg 4: Gjør forslagene om til handling

Spør hvilke forslag som skal gjennomføres. For hvert ja:

- Ny aktivitet: `hent_aktivitetstyper()`, så
  `planlegg_aktivitet(model="crm.lead", res_id=<id>, activity_type_id=..., summary=..., date_deadline=..., user_id=<selger>)`.
- Justere salgsmuligheten:
  `oppdater_salgsmulighet(lead_id=<id>, probability=..., expected_closing=..., stage_id=...)`.
- Fylle kundens egne felt (for eksempel ICP eller MEDDIC), som står i
  `egne_felt` fra `hent_salgsmuligheter`:
  `oppdater_egne_felt(model="crm.lead", res_id=<id>, verdier={"<felt eller visningsnavn>": ...})`.
  Valgene står i `egne_felt` og i `hent_egne_felt()`.
- Parkere en salgsmulighet som er kvalifisert, men der kunden ikke er klar
  før en senere dato (Roret Cloud): stadiet blir stående, den er ute av
  pipelinen og prognosen, og eieren får en aktivitet på datoen:
  `oppdater_salgsmulighet(lead_id=<id>, parkert_til="YYYY-MM-DD", parkert_aarsak="...")`.
  `hent_salgsmuligheter` skjuler de parkerte som pipelinen; `parkert="bare"`
  viser dem, og `ta_tilbake=True` henter en tilbake før datoen.
- Grundigere oppfølging av én sak: bruk `folg-opp`.

Endre aldri sannsynlighet, beløp eller steg uten at brukeren har sagt ja til
akkurat den endringen.
