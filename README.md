# SafeHer

**A privacy-aware serverless platform for women's safety reporting, risk mapping and legal information**

Research prototype accompanying the paper *"SafeHer: A Privacy-Aware Serverless Platform for Women's Safety Reporting, Risk Mapping and Legal Information"*, accepted at **CSCT 2026**.

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter)
![Firebase](https://img.shields.io/badge/Firebase-Firestore%20%7C%20Auth%20%7C%20Functions-FFCA28?logo=firebase)
![BigQuery ML](https://img.shields.io/badge/BigQuery%20ML-boosted%20tree-4285F4?logo=googlecloud)
![Dialogflow ES](https://img.shields.io/badge/Dialogflow-ES-FF9800?logo=dialogflow)
![Status](https://img.shields.io/badge/status-proof%20of%20concept-lightgrey)

---

## Overview

SafeHer is a proof-of-concept Flutter app on a serverless Google Cloud backend. It brings three things together in one app:

- **Incident reporting with minimal identifying data.** Reports carry no user identifier, GPS is rounded to about 111 m on the device before upload, time is cut to the hour, and every record expires automatically.
- **A district risk map for Kerala**, served from a BigQuery ML model trained on **real NCRB district-level records (2001 to 2014)**, with versioned retraining, a validation gate and rollback.
- **A legal-information chatbot** (Dialogflow ES) covering Indian women's safety law, updated to the **Bharatiya Nyaya Sanhita (BNS)** and **Bharatiya Nagarik Suraksha Sanhita (BNSS)**. When it is unsure, it refers the user to human help instead of guessing.

There is also an SOS button that dials **112** from the phone.

> **Note:** the risk map shows a **historical 2015 forecast of recorded crime**. It is a demonstration of the pipeline, not a current safety indicator.

---

## Architecture

```
                 ┌─────────────────────────── Flutter app ───────────────────────────┐
                 │  anonymous sign-in   GPS rounded to 3 dp on device   SOS dials 112 │
                 └───────┬──────────────────────┬───────────────────────┬────────────┘
                         │ reports, SOS          │ map (HTTP GET)        │ chat (callable)
                         ▼                       ▼                       ▼
           ┌──────────────────────┐   ┌─────────────────────┐   ┌──────────────────────┐
           │  Cloud Firestore     │   │ getPredictiveHeatmap│   │ detectLegalIntent    │──► Dialogflow ES
           │  create-only rules,  │   │ ML.PREDICT + 6 h    │   │ escalateLegalQuery   │   8 intents + fallback
           │  TTL expiry          │   │ cache               │   └──────────────────────┘
           └──────────┬───────────┘   └──────────┬──────────┘
                      │ on create                │
                      ▼                          ▼
           ┌──────────────────────┐   ┌──────────────────────────────────────────────┐
           │ onIncidentCreated    │──►│ BigQuery: ncrb_panel, kerala_forecast,       │
           │ onSosTriggered       │   │ versioned models, incidents_live             │
           └──────────────────────┘   └──────────────────────┬───────────────────────┘
                                                             ▲ train, evaluate, promote
                                      ┌──────────────────────┴───────────────────────┐
                                      │ scheduledRetrainRiskModel ◄── Cloud Scheduler │
                                      │ rollbackRiskModel (admin only)    (monthly)   │
                                      └──────────────────────────────────────────────┘
```

**The risk model is trained only on public NCRB records. App reports never enter the model**, because they have no verified labels and could be poisoned by fake submissions.

### Services used

| Service | Role |
| --- | --- |
| Firebase Anonymous Authentication | Lets rules require sign-in without collecting identity |
| Cloud Firestore (`asia-south1`) | Reports, SOS events, aggregates, model pointer, cache |
| Cloud Functions (2nd gen, Node 22) | Seven functions (see below) |
| Cloud Scheduler | Monthly retraining trigger |
| BigQuery + BigQuery ML | NCRB panel, boosted-tree model, predictions |
| Dialogflow ES | Legal intent detection |
| OpenStreetMap via `flutter_map` | Map tiles |

### Cloud Functions

| Function | Trigger | Purpose |
| --- | --- | --- |
| `onIncidentCreated` | Firestore create | Validates and re-rounds, truncates time to the IST hour, sets 365-day expiry, updates aggregates, copies to BigQuery |
| `onSosTriggered` | Firestore create | Sets 30-day expiry on SOS logs |
| `detectLegalIntent` | Callable | Calls Dialogflow; flags a referral if fallback or confidence < 0.5 |
| `escalateLegalQuery` | Callable | Stores unanswered questions without identity for 90 days |
| `getPredictiveHeatmap` | HTTP GET | Runs `ML.PREDICT` for Kerala districts; caches per model for 6 hours |
| `scheduledRetrainRiskModel` | Schedule (1st of month, 00:00 UTC) | Trains a dated candidate, evaluates, gates, promotes or drops |
| `rollbackRiskModel` | Callable (admin claim) | Points the app back to one of the last four model versions |

---

## Privacy design

| Measure | How it is enforced |
| --- | --- |
| Location generalised to ~111 m | Rounded to 3 decimals **on the device**; Firestore rules reject finer coordinates |
| No user identifier in reports | Rules allow only listed fields (`hasOnly`); the UID authorises the write but is never stored |
| Coarse time | Server timestamp required, then truncated to the hour (IST) by the trigger |
| Create-only access | Clients cannot read, update or delete reports, SOS logs or legal questions |
| Automatic deletion | Firestore TTL: reports 365 days, SOS 30 days, legal questions 90 days; BigQuery partitions expire after 365 days |
| No public per-cell counts | Per-cell tallies are server-only; only app-wide totals by category and hour band are public |
| No backups | Firestore backups are disabled so data does not outlive its TTL |

This is **spatial generalisation, not a formal privacy guarantee** (it is not differential privacy). Sparse areas, Firestore metadata, platform IP logs and free-text descriptions remain residual risks. The paper's threat model (Table 2) lists them in full.

---

## Risk model

- **Data:** NCRB district-wise crimes against women, 2001 to 2014 (722 districts, 35 States/UTs). Kerala police districts are merged into 14 revenue districts.
- **Features** (from the three previous years): national percentile rank, crime-category shares, change in rank, and whether the district was in the top 20% last year.
- **Label:** HIGH if the district is in India's top 20% of recorded crimes against women **in the target year**. This is an observed outcome, never computed from the features.
- **Split:** train on target years 2004 to 2011 (5,196 rows), test on 2012 to 2014 (1,942 rows, 20.1% HIGH).
- **Model:** BigQuery ML `boosted_tree_classifier` (max depth 4).

### Results (held-out years 2012 to 2014)

| Model | Precision | Recall | ROC-AUC [95% CI] | PR-AUC |
| --- | --- | --- | --- | --- |
| Persistence (HIGH last year) | 0.862 | 0.864 | 0.915 [0.898, 0.932] | 0.772 |
| Rank by last year's count | 0.866 | 0.864 | 0.983 [0.978, 0.988] | 0.944 |
| Logistic regression | 0.861 | 0.859 | 0.984 [0.979, 0.988] | 0.947 |
| Decision tree | 0.861 | 0.859 | 0.971 [0.959, 0.981] | 0.903 |
| Random forest | 0.869 | 0.867 | 0.982 [0.976, 0.987] | 0.942 |
| Boosted tree (scikit-learn) | 0.848 | 0.846 | 0.978 [0.972, 0.984] | 0.901 |
| **BQML boosted tree (deployed)** | **0.875** | **0.844** | **0.982** | – |
| BQML logistic regression | 0.862 | 0.864 | 0.982 | – |

**Simple baselines match the deployed model.** Ranking districts by last year's count performs as well as every learned model, and the confidence intervals overlap. The contribution is the gated pipeline and an honest evaluation, not a better predictor.

Robustness: rolling-origin ROC-AUC 0.974 to 0.992 (2008 to 2014), about 0.98 with whole states held out, and the same conclusion with top-10% and top-30% labels.

### Street-level check (Los Angeles)

No public Indian dataset has incident location and time, so the same question was tested offline on LAPD open data (2020 to 2023, 118,555 incidents with female victims, ~1 km cells × 6-hour bands). Flagging the top 5% of cells catches about 30% of next month's incidents (PAI ≈ 5.9), and a simple 12-month count matches the learned models.

### Gated retraining

A candidate is promoted only if:

- ROC-AUC drops by at most **0.01** and HIGH-class recall by at most **0.02** versus the current model, and
- it clears an absolute floor of **ROC-AUC ≥ 0.97** and **recall ≥ 0.80**.

Promotion updates a single pointer document (`model_metrics/current`); rollback changes the same field. The gate was tested with two normal candidates (promoted) and two deliberately weakened ones (rejected). Run history is in `scripts/model_history.csv`.

Because NCRB data is fixed, a normal run reproduces the model. The monthly job is the route by which a new NCRB release would safely enter production.

---

## Legal-information chatbot

Eight intents on seven topics, with answers written from the statute text and checked against [India Code](https://www.indiacode.nic.in/):

| Intent | Law cited |
| --- | --- |
| `fir.filing` | BNSS ss. 173, 175; *Lalita Kumari v. Govt. of UP* (2014) |
| `domestic.violence.rights` | Protection of Women from Domestic Violence Act, 2005 |
| `restraining.order` | DV Act, 2005: protection orders |
| `stalking.harassment` | BNS s. 78 (formerly IPC s. 354D) |
| `online.abuse` | IT Act, 2000, ss. 66E, 67, 67A |
| `workplace.harassment` | POSH Act, 2013 |
| `pocso.act` | POCSO Act, 2012 |
| `legal.helplines` | 112, 181, 1098, 1930, NCW, iCall |

If the fallback intent matches or confidence is below **0.5**, the bot does not answer. It refers the user to the District Legal Services Authority (free legal aid), Women Helpline 181, emergency 112 and iCall. **No person is notified about a referral.**

On a 106-query development set (20 out of scope), intent accuracy improved from 0.642 to 0.877 (macro-F1 0.892). These figures are optimistic, because the agent and threshold were tuned on this set, and they measure intent detection, not legal correctness.

> The chatbot gives general information, not legal advice. Its answers have not yet been reviewed by a legal professional.

---

## Repository structure

```
SafeHer/
├── app/                     Flutter app (report, heatmap, chatbot, analytics, SOS screens)
│   └── lib/
│       ├── constants.dart   categories, map endpoint, roundCoord()
│       ├── services/        Firestore and Dialogflow (callable) services
│       └── screens/
├── functions/               Cloud Functions (Node 22)
│   ├── index.js             the seven functions, gate, evaluation
│   ├── lib/helpers.js       rounding, IST time helpers, India bounds
│   └── test/                unit tests
├── firestore.rules          security rules
├── rules-test/              emulator tests for the rules
├── ml/
│   ├── real/
│   │   ├── prepare_ncrb.py  NCRB panel, baselines, bootstrap CIs, Kerala forecast
│   │   ├── prepare_la.py    LAPD panel, baselines, hit rate and PAI
│   │   ├── sql/             BigQuery ML training, evaluation, prediction SQL
│   │   └── out/             committed results and BigQuery exports
│   └── synthetic_legacy/    earlier synthetic-data pipeline (kept for traceability only)
├── scripts/                 latency test, chatbot evaluation, figure scripts, admin setup
├── paper_figures/           figures and tables used in the paper
├── evidence/                deployment evidence (TTL policies, test logs, function list)
├── dialogflow/              Dialogflow agent notes
├── DEPLOY.md                step-by-step deployment checklist
└── firebase.json
```

---

## Getting started

### Prerequisites

- Flutter SDK (Dart ≥ 3.2)
- Node.js 22 and the Firebase CLI
- Python 3 with `scikit-learn`, `pandas`, `numpy`, `tabulate`, `matplotlib`
- A Google Cloud project with Firestore, BigQuery, Cloud Functions, Cloud Scheduler and Dialogflow enabled
- Java (for the Firestore emulator used by the rule tests)

### 1. Reproduce the ML experiments

Download `Crimes_against_women.csv` from the Kaggle mirror of the [NCRB data](https://www.kaggle.com/datasets/greeshmagirish/crime-against-women-20012014-india), then:

```bash
pip install scikit-learn pandas numpy tabulate matplotlib
python3 ml/real/prepare_ncrb.py data/Crimes_against_women.csv 
python3 ml/real/prepare_ncrb.py data/Crimes_against_women.csv --top-share=0.1
python3 ml/real/prepare_ncrb.py data/Crimes_against_women.csv --top-share=0.3
```

Load `ml/real/out/ncrb_panel.csv` and `kerala_forecast.csv` into BigQuery and run `ml/real/sql/ncrb_bqml.sql` for the BigQuery ML rows. See `ml/README.md` for the LAPD experiment.

Rebuild the figures from committed outputs:

```bash
python3 scripts/make_figures.py
python3 scripts/make_backend_figures.py
```

### 2. Run the tests

```bash
cd functions && npm install && npm test
cd ../rules-test && npm install && npm test
```

### 3. Deploy the backend

Follow **`DEPLOY.md`** step by step. In short:

```bash
firebase use <your-project-id>
firebase deploy --only firestore:rules
firebase deploy --only functions
```

Then enable the Firestore TTL policies on `expireAt`, import the Dialogflow agent, grant the functions' service account the Dialogflow API Client role, turn off Dialogflow interaction logging, and set an admin claim with `scripts/set_admin.js` for rollback.

### 4. Run the app

```bash
cd app
flutter pub get
flutterfire configure
flutter run
```

Update the map endpoint in `app/lib/constants.dart` to your deployed `getPredictiveHeatmap` URL.

---

## Evaluation scripts

| Script | What it measures |
| --- | --- |
| `scripts/latency_test.js` | Map endpoint latency at 1, 10, 50 and 100 concurrent clients |
| `scripts/chatbot_eval.js` | Per-intent F1, accuracy, macro-F1 and referral threshold trade-off |
| `scripts/export_model_history.js` | Exports retraining and rollback history |

Latency (1,600 requests, 0 errors): median 841 to 1,280 ms, p99 under 3.9 s. A single uncached `ML.PREDICT` request took 2,628 ms. A workload of 1,000 reports, 10,000 map views and 2,000 chats a month fits free tiers apart from about USD 4 for Dialogflow ES.

---

## Limitations

- NCRB figures describe **recorded** crime, which depends on reporting and population. A high-burden district is not necessarily more dangerous, and labelling districts as high risk may stigmatise them.
- Model scores are uncalibrated and cluster near 0 and 1. The app shows them as model scores, not probabilities of harm.
- District-level data ends in 2014.
- Location rounding does not give a formal privacy guarantee, especially in sparsely populated areas.
- The chatbot is English only, has been evaluated on a development set only, and has not had legal expert review.
- There has been no user study.
- The app does not protect a user whose phone is controlled by an abuser.

## Future work

Kerala field study, expert legal review, and geo-indistinguishability for locations.

---

## Authors

Judith Ann Benny, Shravya K Suresh, Srimithula, Megha Prasanth, Divya Udayan J
Department of Computer Science and Engineering, Amrita School of Computing, Amrita Vishwa Vidyapeetham, Amritapuri, India

## Disclaimer

SafeHer is a research prototype. It is not an emergency service and does not provide legal advice. In an emergency, call **112**. For free legal aid, contact your District Legal Services Authority or the Women Helpline **181**.
