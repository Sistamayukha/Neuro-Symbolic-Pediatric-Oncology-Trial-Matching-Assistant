# ProofPath TrialMatch

**Neuro-Symbolic Pediatric Oncology Trial Matching Assistant**  
CMSC 612 – Neurosymbolic Text Generation, Fall 2026 · Group 9 · Demo Track  
Mayukha Sista · Prashanth Reddy Pavudala · Sai Satwika Reddy K

## Project overview

ProofPath TrialMatch is an interactive educational screening prototype for synthetic pediatric osteosarcoma cases. A user selects a case, inspects the five highest-ranked trial records, and opens an assessment for a trial with encoded criteria. The assessment shows the overall symbolic status, criterion-level evidence, and targeted questions for unresolved criteria. The what-if editor lets users change selected facts and see how the assessment and explanation respond.

The prototype uses synthetic patient records and cached public trial data. Its screening results cover the criteria encoded for the demonstration. This project is for education and research and should not be used for medical advice, treatment selection, or enrollment decisions.

## Quick start — run the demo

The application uses the committed data and precomputed artifacts. No model training, GPU, notebook execution, or OpenAI API key is needed to launch the demo. Internet access is needed to install dependencies and to open external registry links.

### 1. Prerequisites

- Python 3.11 (recommended environment; not a tested minimum)
- Git, or a downloaded repository ZIP
- A web browser

### 2. Obtain the repository

Clone this repository using its GitHub **Code** menu, or download and extract its ZIP. Open a terminal in the directory containing `app.py` and `requirements.txt`.

### 3. Create an environment and install dependencies

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Windows (PowerShell):

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python.exe -m pip install --upgrade pip
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 4. Launch Streamlit

```bash
python -m streamlit run app.py
```

On Windows without activating the environment, use `.venv\Scripts\python.exe -m streamlit run app.py` instead.

Open the local URL printed in the terminal (normally <http://localhost:8501>). The default page displays P001 and its first retrieved trial. Press Ctrl+C in the terminal to stop the server.

### 5. Run automated tests

```bash
python -m unittest discover -s tests -v
```

The suite includes three rule-engine tests (saved status reproduction, what-if changes, and missing-information questions) and a Streamlit default-page smoke test. On Windows without activation, substitute `.venv\Scripts\python.exe` for `python`.

If imports fail, install dependencies using the same Python interpreter used to launch the app. If Streamlit rejects a `width` argument, upgrade Streamlit within the supported major version (`python -m pip install --upgrade "streamlit<2"`). If port 8501 is occupied, append `--server.port 8502` to the launch command. Keep the `data/` directory and its committed files intact.

## Front end and interaction

The Streamlit app has three main areas:

- **Patient profile** shows structured facts for the selected synthetic case and provides access to the full synthetic record.
- **Retrieved trials** shows cached top-five candidates, their ranks and scores, and baseline screening badges or a retrieval-only label.
- **Assessment and proof** shows the selected encoded trial's current status, criterion counts, proof table, explanation, missing-information questions, and trial details. A retrieval-only trial instead displays registry metadata and cached protocol text.

The sidebar edits supported facts on a copy of the saved profile. For a selected trial with encoded rules, each edit reruns the symbolic assessment and updates the proof, questions, and explanation. The candidate order and badges remain tied to the cached baseline. Use **Reset edited facts** to return to the saved profile.

## Demo walkthrough

Choose a synthetic patient using the top selector, then choose a trial using **Inspect candidate**. Open the Explanation, Criterion proof, Missing information, and Trial summary tabs for encoded trials.

| Scenario | Patient | Trial | Expected baseline outcome |
|---|---|---|---|
| All encoded criteria satisfied | P001 | NCT07560826 (rank 1) | MET: 18 / 0 / 0 |
| Failed criteria | P002 | NCT07560826 (rank 1) | NOT_MET: 14 / 4 / 0 |
| Missing facts | P004 | NCT07144254 (rank 3) | UNKNOWN: 15 / 0 / 4 |
| Retrieval without rules | P001 | NCT07321912 (rank 2) | Registry details only; no eligibility claim |
| What-if reasoning | P001 | NCT07560826 | Edit ANC from 1850 to 620; NOT_MET: 17 / 1 / 0 |

Counts are in MET / NOT_MET / UNKNOWN order. The three baseline symbolic showcase pairs have stored verifier-passed LLM explanations. What-if edits use a deterministic explanation, not a new model call. Reset edits before switching to another showcase. The sidebar allows age, disease status/extent, measurable disease, ANC, platelets, hemoglobin, GFR, ALT, LVEF and QTc changes; numeric facts can also be marked unknown. Changes are not persisted to the dataset.

## Data and system architecture

### Final system diagram

```mermaid
flowchart TD
  subgraph Offline[Offline preparation and experiments]
    A[ClinicalTrials.gov export] --> B[30-trial corpus]
    B --> C[Reviewed shortlist: 10 trials]
    C --> D[Five encoded rule sets]
    E[Eight structured synthetic cases] --> F[TF-IDF V2 retrieval]
    B --> F
    E --> G[Symbolic evaluation and proof traces]
    D --> G
    F --> H[Integrated top-five candidates]
    G --> H
    H --> I[Explanation planner]
    I --> J[Constrained LLM generation]
    J --> K[Heuristic verification]
    K -->|Passed| L[Cached showcase explanations]
    K -->|Rejected| M[Deterministic fallback]
  end
  subgraph Runtime[Streamlit runtime - no API calls]
    N[Select synthetic case and edit supported facts] --> O[Select cached candidate]
    H --> O
    O --> P{Encoded rules available?}
    P -->|No| Q[Registry metadata and protocol text]
    P -->|Yes| R[Live symbolic evaluation]
    G --> R
    R --> S[Status, proof and missing questions]
    R --> T{Unchanged facts and passed cached explanation?}
    L --> T
    T -->|Yes| U[Display cached LLM explanation]
    T -->|No| V[Generate deterministic explanation]
  end
```
<img width="1197" height="852" alt="image" src="https://github.com/user-attachments/assets/f3c5de60-1d8d-4092-80e5-bdffe834a70f" />


The symbolic engine determines the assessment. The language model verbalizes supplied proof evidence rather than making an independent eligibility decision. The interactive experience exposes how changing a structured fact changes the proof and resulting explanation.

### Data preparation

The project started with 144 ClinicalTrials.gov records, narrowed them to a 30-trial osteosarcoma retrieval corpus, reviewed a 10-trial shortlist, and selected five trials for symbolic encoding. The trial corpus contains registry identifiers, titles, recruitment status, condition and intervention information, age ranges, and eligibility text.

Eight synthetic cases represent clear matches, mismatches, missing-information cases, and mixed cases. The structured fields cover diagnosis and disease status, prior therapy and treatment timing, lab results, cardiac and pulmonary measurements, and imaging and surgery information. Missing facts are represented explicitly. The cases were designed with LLM assistance, and the team manually encoded selected criteria using the registry records. The project used no real patient records or protected health information.

### Encoded trial coverage

| Trial ID | Short description | Rules |
|---|---|---:|
| NCT07560826 | CATSINDO | 18 |
| NCT07144254 | Tegavivint with gemcitabine | 19 |
| NCT05590572 | Sulfatinib | 23 |
| NCT06235125 | Intraoperative visualization with Cytalux | 14 |
| NCT02013336 | MM-398 with cyclophosphamide | 10 |
| **Total** | | **84** |

See [dataset documentation](data/trials/DATASET_README.md) and the [original cached corpus](data/trials/all_30_trials.csv). Trial metadata represents the downloaded snapshot, not a current recruitment check.

### Offline retrieval and explanation preparation

TF-IDF V2 builds queries from structured cases, including clinical and treatment context. It uses unigram and bigram features and cosine similarity to score the 30 cached trial records and save the top five per patient. Notebook 04 combines those results with saved symbolic assessments and builds structured explanation plans.

Notebook 05 uses those plans to prompt a pretrained OpenAI model without fine-tuning. A heuristic verifier checks the declared status, disclaimer, and selected evidence or missing-information mentions. The notebook includes deterministic fallback for failed generation or rejected output. Three saved showcase explanations passed the project verifier.

The prompt includes the patient/trial identifiers, symbolic conclusion, grouped MET/NOT_MET/UNKNOWN evidence, and missing-information questions. It instructs the model to preserve the status, avoid unsupported facts and independent eligibility decisions, and include a clinical-use disclaimer. Verification checks status and disclaimer, failed-rule keyword/value or threshold mentions for NOT_MET, and missing-information wording and selected aliases for UNKNOWN. These are heuristic text checks, not exhaustive factual verification. Notebook 05 specifies `gpt-6-luna` as its model argument; rerunning it requires confirming that the configured model is accessible to the API account.

### Runtime symbolic reasoning

The app reconstructs the trial rule sets from saved criterion-level records. Each rule contains an identifier, patient field or fields, operator, required value, criterion type, and description. The engine supports numeric and Boolean comparisons, membership, and a count-based condition for prior therapies.

For each applicable rule, the engine records the observed patient value and returns `MET`, `NOT_MET`, or `UNKNOWN`. The overall status follows this order:

1. `NOT_MET` if any encoded criterion fails.
2. `UNKNOWN` if no encoded criterion fails and at least one is unresolved.
3. `MET` if all evaluated encoded criteria are satisfied.

The proof table shows the rule identifier, description, observed patient value, operator, required value, and result. Unresolved criteria generate targeted questions. A trial with no encoded rules is shown as retrieval-only. For unchanged facts, the app uses a passed cached LLM explanation when available for the selected patient–trial pair. For edited facts or a missing or unpassed cache entry, it builds a deterministic explanation from the current evaluation.

## Evaluation

### Retrieval benchmark

Hit@5 is the fraction of five development cases whose designated target trial appeared in the top five. This measures retrieval performance on those cases.

| Method | Hit@5 | Targets found |
|---|---:|---:|
| Baseline TF-IDF | 0.40 | 2/5 |
| TF-IDF V2 | **0.80** | **4/5** |
| TF-IDF V3 | 0.60 | 3/5 |
| Sentence embeddings (`all-MiniLM-L6-v2`) | 0.40 | 2/5 |
| V2/V3 score fusion (70/30) | 0.60 | 3/5 |

V2 was selected for the prototype. P007's designated target, `NCT02013336`, was outside its top five. [Benchmark files](data/rag/)

### Symbolic showcase

The five rule sets contain 84 encoded rules in total. Evaluating eight cases against all five rule sets produced 40 saved patient–trial assessments.

| Synthetic case | Trial | Overall | MET | NOT_MET | UNKNOWN |
|---|---|---|---:|---:|---:|
| P001 | NCT07560826 | `MET` | 18 | 0 | 0 |
| P002 | NCT07560826 | `NOT_MET` | 14 | 4 | 0 |
| P004 | NCT07144254 | `UNKNOWN` | 15 | 0 | 4 |

P001 and P002 are different cases evaluated against the same 18-rule trial. P002 fails the encoded ANC, platelet, hemoglobin, and LVEF checks. P004 has unresolved criteria involving chemotherapy timing, GFR, ALT, and QTc. P003 is a separate case that has a saved `MET` result for `NCT07144254`. [Symbolic results](data/rules/patient_trial_evaluation_summary.csv) · [Explanation checks](data/explanations/verified_llm_explanations_summary.csv)

Across all 40 saved symbolic assessments, 6 are MET, 20 are NOT_MET and 14 are UNKNOWN. Separately, the integrated top-five retrieval output contains 40 ranked entries (8 cases × 5 candidates), of which only 8 have encoded rule sets. These two sets of 40 records are different. All three saved showcase explanations passed the heuristic verifier (3/3); this is not a general explanation-accuracy estimate.

**Try a what-if edit.** Select `P001` and open `NCT07560826`. Change ANC from `1850` to `620` in the sidebar. The selected assessment changes from `MET` to `NOT_MET`, with 17 met criteria and one failed criterion. The proof table shows the failed ANC check, and the explanation switches to the deterministic result. Reset the facts to restore the baseline case.

## Repository guide

| Path | Contents |
|---|---|
| `app.py` | Streamlit entry point and what-if controls |
| `src/rule_engine.py` | Runtime rule evaluation, deterministic explanations, and missing-information questions |
| `src/explanation_planner.py` | Structured explanation planning over saved proof records |
| `data/trials/` | Initial registry export, 30-trial corpus, reviewed shortlist, and five selected trials |
| `data/synthetic_patients/` | Eight structured cases in JSON and a CSV summary |
| `data/rules/` | Saved assessments, proof records, and missing-information questions |
| `data/rag/` | Retrieval benchmarks and rank comparisons |
| `data/integrated/` | Cached top-five rankings and integrated symbolic results |
| `data/explanations/` | Cached showcase explanations and verifier results |
| `notebooks/` | Data preparation, rule encoding, retrieval experiments, integration, and explanation generation |
| `tests/` | Automated app and rule-engine tests |
| `outputs/` | Reserved output directory |

## Reproduce the offline pipeline (optional)

The demo does **not** require these steps. To regenerate artifacts, use a separate working copy so that the submitted data is not overwritten accidentally. Install notebook dependencies in the same environment:

```bash
python -m pip install jupyter sentence-transformers openai
cd notebooks
python -m jupyter notebook
```

Run notebooks in numbered order with the notebook working directory set to `notebooks/` (the notebooks use `Path("..")` to locate the repository). Notebook 03 may download the sentence embedding model. Notebook 05 needs an `OPENAI_API_KEY` environment variable and an accessible configured model; never commit the key. The notebooks and external API have not been independently rerun for this documentation revision.

| Step | Notebook | Inputs | Outputs / functionality |
|---|---|---|---|
| 1 | [01_create_synthetic_patients.ipynb](notebooks/01_create_synthetic_patients.ipynb) | Five selected trials | Eight structured patient dictionaries; `data/synthetic_patients/` JSON and CSV |
| 2 | [02_encode_symbolic_rules.ipynb](notebooks/02_encode_symbolic_rules.ipynb) | Patients and five selected trials | Manual rule encoding; 40 assessments, eligibility matrix, proof JSON, missing questions in `data/rules/` |
| 3 | [03_build_rag_retrieval.ipynb](notebooks/03_build_rag_retrieval.ipynb) | 30-trial corpus and patients | Baseline, V2, V3, MiniLM and fusion comparisons; `data/rag/` CSVs |
| 4 | [04_integrate_neuro_symbolic_pipeline.ipynb](notebooks/04_integrate_neuro_symbolic_pipeline.ipynb) | Corpus, patients, symbolic results, explanation planner | Top-five candidates, attached proof traces and plans; `data/integrated/` JSON and CSVs |
| 5 | [05_llm_explanation_and_verification.ipynb](notebooks/05_llm_explanation_and_verification.ipynb) | Integrated results and plans | Constrained generation, verification and fallback; `data/explanations/` JSON and CSV |

The original registry acquisition and shortlisting are represented by committed CSVs; no standalone data acquisition script is included. The final Streamlit app reads these prepared artifacts and reruns the symbolic engine for the selected encoded trial.

### Required runtime artifacts

- `data/synthetic_patients/synthetic_patients.json`
- `data/integrated/integrated_patient_trial_results.json`
- `data/explanations/verified_llm_explanations.json`
- `data/trials/all_30_trials.csv`
- `data/rules/patient_trial_rule_results.json`

These files are loaded at startup. The other CSVs support evaluation and reproducibility.

## Related work

- TrialGPT motivates candidate retrieval and criterion-level matching. This project makes the symbolic decisions and their supporting proof records directly inspectable. [Jin et al.](https://arxiv.org/abs/2307.15051)
- Criteria2SQL motivates representing eligibility criteria as executable logic. This project manually encodes a selected subset as rules over structured case facts. [Yu et al.](https://aclanthology.org/2020.lrec-1.714/)
- AutoTrial studies language generation for designing eligibility criteria. Here, the language model verbalizes an existing assessment and its supplied evidence. [Wang et al.](https://arxiv.org/abs/2305.11366)
- NLI4PR motivates reasoning over patient information and trial criteria. The proof table and what-if editor expose the effect of individual structured facts. [Aguiar et al.](https://aclanthology.org/2025.cl4health-1.21/)

## Final Project Status

The project successfully implements an interactive neuro-symbolic
clinical-trial screening prototype that integrates clinical-trial
retrieval, structured synthetic patient profiles, symbolic eligibility
reasoning, criterion-level proof traces, missing-information questions,
LLM-based explanation generation, heuristic verification, and
deterministic fallback.

The Streamlit application supports interactive patient fact modification
and symbolic reevaluation, allowing users to inspect how changes in
patient information affect screening outcomes and explanations.

## Team Contributions

- **Mayukha Sista:** Contributed to clinical-trial data preparation,
  synthetic patient profile development, retrieval implementation,
  comparative retrieval evaluation, system integration, Streamlit
  interface development, and application testing.

- **Prashanth Reddy Pavudala:** Contributed to symbolic rule representation,
  eligibility criteria encoding, three-valued logical evaluation,
  and criterion-level proof trace generation.

- **Sai Satwika Reddy K:** Contributed to structured explanation planning,
  evidence organization, missing-information question generation,
  and the explanation generation and verification components.

## Limitations

- The system uses structured synthetic patient profiles rather than
  real clinical records.
- Symbolic reasoning covers selected eligibility criteria from five
  clinical trials.
- Retrieval performance was evaluated using a small five-pair
  development benchmark.
- LLM-generated explanations undergo heuristic rather than
  comprehensive claim-level verification.
- The system has not undergone independent clinical validation.

## Future Work

- Expand the clinical-trial corpus and symbolic rule coverage.
- Implement automated patient fact extraction from clinical narratives.
- Introduce recruitment status, age, and disease-based retrieval filters.
- Improve explanation verification and evidence-grounding mechanisms.
- Conduct larger-scale retrieval evaluation and clinical expert review.
- Compare the neuro-symbolic system against a RAG + LLM baseline.

## Responsible use and submission

This is an educational research prototype, not a validated clinical decision-support tool. Only synthetic patient profiles and public registry data are used. Retrieval scores represent document similarity, not clinical eligibility probabilities. The separate course LLM-use supplement documents development and README assistance; the application’s use of an LLM is described above.

## Project Documentation

The following documents describe the development of ProofPath TrialMatch
throughout the semester, from the initial proposal to the integrated
neuro-symbolic system and interactive demonstration.

| Milestone | Document | Description |
|---|---|---|
| Milestone 1 | [Project Proposal](docs/team9-proposal.pdf) | Project motivation, objectives, proposed methodology, initial system architecture, and implementation plan. |
| Milestone 2 | [Progress Report](docs/group9-milestone2.pdf) | Data preparation, synthetic patient profiles, symbolic rule encoding, retrieval experiments, preliminary evaluation, and backend architecture. |
| Milestone 3 | [System Demonstration Supplement](docs/group9-supplement%20%281%29.pdf) | Detailed system architecture, integrated neuro-symbolic pipeline, LLM explanation generation, verification, interactive interface, and project progress. |
