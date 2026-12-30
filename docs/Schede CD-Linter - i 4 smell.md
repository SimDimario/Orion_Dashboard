# Schede CD-Linter – i 4 smell

29 dic 2026

Le schede dei 4 smell di configurazione di CD-Linter (Vassallo et al., FSE 2020), da presentare nella review dello Sprint 0 e da usare come specifica per le regole dello Sprint 1.

## L’articolo in breve

CD-Linter è un linter “semantico”: non cerca errori di sintassi nei file della pipeline, ma configurazioni che funzionano e tuttavia violano un principio della Continuous Delivery. Gli autori lo hanno usato su GitLab CI (`.gitlab-ci.yml`) e hanno aperto issue vere nei progetti trovati.

| Dato | Valore |
| --- | --- |
| Articolo | Vassallo, Proksch, Jancso, Gall, Di Penta – *Configuration Smells in Continuous Delivery Pipelines: A Linter and a Six-Month Study on GitLab*, ESEC/FSE 2020 |
| Progetti GitLab analizzati | 5.312 |
| Issue aperte nei progetti | 145, seguite per 6 mesi |
| Risposte degli sviluppatori | 74% delle issue; 53% reazioni positive (9% accettate, 44% corrette) |
| Precisione / recall di CD-Linter | 87% / 94% |
| Progetti con configurazioni lunghe colpiti da almeno uno smell | 31% |

I 4 smell sono definiti nelle sezioni 3.2 e 3.4 (Fuzzy Version anche nella Tabella 1). Ogni scheda qui sotto segue lo stesso schema: principio violato, come lo riconosce l’articolo su GitLab, come lo riconosce Orion su GitHub Actions, un esempio e le eccezioni.

## Scheda 1 – Fake Success

**Principio violato:** un difetto deve far fallire la build. Se un job fallisce ma la pipeline resta verde, il problema passa inosservato.

**Cos’è:** un job configurato in modo che il suo fallimento non faccia fallire la build.

**Come lo riconosce l’articolo (GitLab):** ogni job con `allow_failure: true`. Sono esclusi gli stage `sast` e `dast`, perché i template di GitLab mettono quel flag di default.

**Come lo riconosce Orion (GitHub Actions):**

- `continue-on-error: true` su un job (severità alta) o su uno step (severità media);
- comandi che finiscono con `|| true`, che nascondono l’errore del comando.

**Esempio sbagliato e corretto**

```yaml
# Sbagliato: i test possono fallire e la build resta verde
- name: Test
  run: pytest || true

# Corretto: se un test fallisce, la build diventa rossa
- name: Test
  run: pytest
```

**Perché alcuni sviluppatori non lo correggono:** il job avvisato non è essenziale o non è ancora completo, oppure lo smell sta in un template condiviso.

**Regola Orion:** `CD-FAKE-SUCCESS`, file `cicd_hub/config_smells.py` (Sprint 1, Chiara).

## Scheda 2 – Retry Failure

**Principio violato:** la build deve essere deterministica. Se un job viene ripetuto finché non passa, un test instabile (flaky) o un difetto vero viene nascosto.

**Cos’è:** un job o un comando che, quando fallisce, viene rieseguito in automatico.

**Come lo riconosce l’articolo (GitLab):** ogni job con `retry` impostato a un valore positivo. L’articolo segnala tutti i casi, perché pochi progetti limitano i retry ai soli errori dell’infrastruttura con la condizione `when`.

**Come lo riconosce Orion (GitHub Actions):** GitHub Actions non ha una chiave `retry`, quindi Orion cerca:

- action di retry, per esempio `nick-fields/retry`;
- opzioni dei tool di test, come `--reruns` di pytest o `rerunFailingTestsCount` di Maven;
- cicli di retry scritti in shell (`for i in 1 2 3`, `until ...; do`).

**Esempio sbagliato e corretto**

```yaml
# Sbagliato: un test che fallisce viene ripetuto fino a 3 volte
- run: pytest --reruns 3

# Corretto: il test gira una volta; se è instabile, si corregge il test
- run: pytest
```

**Perché alcuni sviluppatori non lo correggono:** i job girano su macchine che non controllano, dove gli errori di rete o di infrastruttura sono frequenti.

**Regola Orion:** `CD-RETRY-FAILURE`, severità media, file `cicd_hub/config_smells.py` (Sprint 1, Chiara).

## Scheda 3 – Manual Execution

**Principio violato:** la pipeline deve essere completamente automatica. Tutto quello che viene prima del deploy deve partire da solo; un passaggio a mano rallenta il rilascio e si può dimenticare.

**Cos’è:** un job che non è di deploy ma va avviato a mano.

**Come lo riconosce l’articolo (GitLab):** ogni job con `when: manual`, con tre eccezioni:

- job o stage il cui nome fa pensare a un deploy (“deploy”, “release”, “publish”);
- job negli stage `triage` e `review`;
- job il cui `environment` ha `action: stop`.

**Come lo riconosce Orion (GitHub Actions):** un workflow con il solo trigger manuale `workflow_dispatch`, senza `push` o `pull_request`, che contiene job il cui nome o ambiente non ha parole di deploy.

**Esempio sbagliato e corretto**

```yaml
# Sbagliato: i test partono solo se qualcuno preme il pulsante
on:
  workflow_dispatch:
jobs:
  test:
    runs-on: ubuntu-latest

# Corretto: i test partono a ogni push e PR (il pulsante può restare)
on:
  push:
  pull_request:
  workflow_dispatch:
```

**Perché alcuni sviluppatori non lo correggono:** non si fidano di una issue aperta da uno strumento automatico, oppure il job non è ancora integrato del tutto nella pipeline.

**Regola Orion:** `CD-MANUAL-EXECUTION`, severità media, file `cicd_hub/config_smells.py` (Sprint 1, Chiara).

## Scheda 4 – Fuzzy Version

**Principio violato:** la build deve essere riproducibile. Se una dipendenza non ha una versione esatta, la stessa build fatta oggi e fra un mese può installare versioni diverse e comportarsi in modo diverso.

**Cos’è:** una dipendenza dichiarata senza una versione esatta.

**Come lo riconosce l’articolo:** nei file `requirements.txt`, nei comandi `pip install` scritti nella pipeline e nei `pom.xml` di Maven. I quattro sottotipi (Tabella 1):

| Sottotipo | Esempio | Cosa vuol dire |
| --- | --- | --- |
| Missing Version | `pandas` | nessuna versione |
| Only Major Version | `pandas==1` | solo il numero principale |
| Any Minor Version | `scipy==1.*` | qualsiasi versione minore |
| Any Upper Version | `requests>=2.20` | solo un limite inferiore |

Sono esclusi i tool della pipeline (pytest, pylint, JUnit…) e alcune librerie gestite da altri, come le dipendenze di Spring Boot.

**Come lo riconosce Orion:** gli stessi sottotipi in `requirements.txt`, `package.json` (per esempio `^1.2.3`) e `pom.xml`. In più, come suggerisce la sezione 7 dell’articolo per le “altre entità con versione”:

- action referenziate con un branch (`@main`, `@master`) invece di un tag o di uno SHA;
- immagini Docker con tag `latest` o senza tag (regola `CD-FLOATING-IMAGE`).

**Esempio sbagliato e corretto**

```text
# Sbagliato (requirements.txt)
pandas
scipy==1.*

# Corretto
pandas==2.2.3
scipy==1.14.1
```

**Perché alcuni sviluppatori non lo correggono:** vogliono che i tool si aggiornino da soli all’ultima versione.

**Regola Orion:** `CD-FUZZY-VERSION`, severità secondo il sottotipo, file `cicd_hub/dependency_smells.py` (Sprint 1, Bruna).

## Da GitLab a GitHub Actions

L’articolo lavora su GitLab CI, Orion su GitHub Actions: le idee restano le stesse, cambiano le parole chiave da cercare.

| Smell | Principio CD violato | GitLab CI (articolo) | GitHub Actions (Orion) |
| --- | --- | --- | --- |
| Fake Success | un difetto fa fallire la build | `allow_failure: true` | `continue-on-error: true`, `\|\| true` |
| Retry Failure | build deterministica | `retry: N` | action di retry, `--reruns`, cicli in shell |
| Manual Execution | pipeline automatica | `when: manual` (non di deploy) | solo `workflow_dispatch` (non di deploy) |
| Fuzzy Version | build riproducibile | versioni non esatte in `requirements.txt`, `pip install`, `pom.xml` | stesse regole, più `package.json`, action `@main` e immagini `latest` |

Le regole dello Sprint 1 vanno provate sul repository d’esempio `tests/fixtures/repo`, che contiene un caso di ogni smell.

## Fonti

- [Vassallo et al., ESEC/FSE 2020 – testo dell’articolo](https://moodle.polymtl.ca/mod/resource/view.php?id=479469) (DOI [10.1145/3368089.3409709](https://doi.org/10.1145/3368089.3409709))
- [Slide di Carmine Vassallo su CD-Linter](https://www.devopsinstitute.com/wp-content/uploads/2020/12/Carmine-PPt-pdf.pdf)
