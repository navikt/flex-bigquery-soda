# flex-bigquery-soda

Bygger på [nada-soda](https://github.com/navikt/nada-soda) og er tungt inspirert av, og har stålet mye fra, [helse-styringsinfo-kvalitetssjekk](https://github.com/navikt/helse-styringsinfo-kvalitetssjekk).

[Naisjob](https://doc.nais.io/naisjob/) for periodisk kjøring av [Soda](https://www.soda.io/)-sjekker på BigQuery-tabeller. Varsler på Slack ved avvik.

## Utvikling

Prosjektet bruker Soda V4 Data Contracts, med én YAML-fil per BigQuery-tabell.
Produksjon kjører med `nada-soda-contracts`-imaget i [nais/naisjob.yaml](nais/naisjob.yaml).
Kontraktene ligger som separate filer i ConfigMap-en [nais/soda-checks-prod.yaml](nais/soda-checks-prod.yaml).
ConfigMap-en heter `soda-checks-v4`, slik at jobben ikke gjenbruker en gammel
`soda-checks`-mount med Soda v3-filer ved deploy. En feil om manglende `dataset`
i for eksempel `arkivering_oppgave_datastream.yaml` betyr at runneren leser en
gammel v3-fil; v4-kontrakten heter `public_oppgavestyring.yaml`.

I mappen [local/](local/) ligger en egen Python-runner og kontrakter for lokal kjøring mot samme BigQuery-prosjekt.
Kontraktene i [local/soda-checks/](local/soda-checks/) skal speile produksjonskontraktene, inkludert terskler og navn.
Ved endringer må begge oppdateres. Datasource-navnet er `flex`, og hver kontrakt angir
`dataset: flex/<gcp-project-id>/<bq-dataset>/<table>`.
Lokal kjøring bruker Application Default Credentials og publiserer ikke resultater eller Slack-varsler.
Den lokale Soda-versjonen er låst til samme versjon som produksjonsimaget; oppdater begge sammen.

Før første gang testene kjøres lokalt må poetry konfigureres:

```sh
cd local/
poetry env use 3.15
poetry install
```

Testene kan deretter kjøres med:

```sh
make run-soda-checks
```

## Datastream staleness

BigQuery-tabellene som Datastream oppretter har `max_staleness` på 6 timer. En sjekk mot en streamet tabell, eller mot et view som leser fra en, kan se data som er opptil 6 timer gamle. Det begrenser terskler og tidsvinduer:

- En freshness-terskel må ta høyde for 6 timer staleness.
- Et tidsvindu i et view i `soda_dataset` ser bare endringer frem til for 6 timer siden. Vinduene settes i [flex-bigquery-terraform](https://github.com/navikt/flex-bigquery-terraform).
- Ved endring av en terskel eller et vindu må sjekken fortsatt oppdage feilen uten å gi falske alarmer.

Freshness-sjekkene på de streamede tabellene har en terskel på 24 timer. På grunn av staleness må det være opprettet data i kildedatabasen mellom 24 og 6 timer før sjekken kjører. Hvis en tabell ikke får nye data i dette vinduet, gir sjekken en falsk alarm. Det kan for eksempel skje i helgen, når noen tabeller får lite data. Hvis en sjekk feiler i helgen uten at Datastream har feil, øk terskelen for den tabellen.

## Aksjoner

Hvis noen av sjekkene som verifiser at det er streamet data til BigQuery feiler kan status på Datastreams sjekkes med:

```cmd
# Sett flex-prod som prosjekt:
gcloud config set project flex-prod-af40

# List datastreams:
gcloud datastream streams list --location=europe-north1 | tr -s ' ' | cut -d ' '  -f1,2
```
Datastreams skal ha status `RUNNING`.


Restart Cloud SQL Proxy hvis noen av datastreamene har status `FAILED`:
```cmd
gcloud compute instances reset flex-datastream-cloud-sql-proxy-vm --zone=europe-north1-a
```

## Avhengigheter

- [Homebrew](https://brew.sh/)

## Ressurser

- [NADA: Kvalitetssikre data med Soda](https://docs.knada.io/dataprodukter/kvalitetssikring/)
- [Soda Data Contract Language](https://docs.soda.io/reference/contract-language-reference)
