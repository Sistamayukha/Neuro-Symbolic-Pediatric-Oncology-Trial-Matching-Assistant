**Neuro-Symbolic Pediatric Oncology Trial Matching Assistant**  
CMSC 621 · Group 9 · Demo Track  
Mayukha Sista · Prashanth Reddy Pavudala · Sai Satwika Reddy K

## Project overview

ProofPath TrialMatch is an interactive educational screening prototype for synthetic pediatric osteosarcoma cases. A user selects a case, inspects the five highest-ranked trial records, and opens an assessment for a trial with encoded criteria. The assessment shows the overall symbolic status, criterion-level evidence, and targeted questions for unresolved criteria. The what-if editor lets users change selected facts and see how the assessment and explanation respond.

The prototype uses synthetic patient records and cached public trial data. Its screening results cover the criteria encoded for the demonstration. This project is for education and research and should not be used for medical advice, treatment selection, or enrollment decisions.

## Run the app

From the repository root:

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the local address printed by Streamlit. The app uses the artifacts committed to the repository and requires no OpenAI API key at runtime.

Run the automated tests from the repository root:

```bash
python -m unittest discover -s tests -v
```

## Front end and interaction

The Streamlit app has three main areas:

- **Patient profile** shows structured facts for the selected synthetic case and provides access to the full synthetic record.
- **Retrieved trials** shows cached top-five candidates, their ranks and scores, and baseline screening badges or a retrieval-only label.
- **Assessment and proof** shows the selected encoded trial's current status, criterion counts, proof table, explanation, missing-information questions, and trial details. A retrieval-only trial instead displays registry metadata and cached protocol text.

The sidebar edits supported facts on a copy of the saved profile. For a selected trial with encoded rules, each edit reruns the symbolic assessment and updates the proof, questions, and explanation. The candidate order and badges remain tied to the cached baseline. Use **Reset edited facts** to return to the saved profile.

## Data and system architecture

### Data preparation

The project started with approximately 144 ClinicalTrials.gov records, narrowed them to a 30-trial osteosarcoma retrieval corpus, reviewed a 10-trial shortlist, and selected five trials for symbolic encoding. The trial corpus contains registry identifiers, titles, recruitment status, condition and intervention information, age ranges, and eligibility text.

Eight synthetic cases represent clear matches, mismatches, missing-information cases, and mixed cases. The structured fields cover diagnosis and disease status, prior therapy and treatment timing, lab results, cardiac and pulmonary measurements, and imaging and surgery information. Missing facts are represented explicitly. The cases were designed with LLM assistance, and the team manually encoded selected criteria using the registry records. The project used no real patient records or protected health information.

### Offline retrieval and explanation preparation

TF-IDF V2 builds queries from structured cases, including clinical and treatment context. It uses unigram and bigram features and cosine similarity to score the 30 cached trial records and save the top five per patient. Notebook 04 combines those results with saved symbolic assessments and builds structured explanation plans.

Notebook 05 uses those plans to prompt a pretrained OpenAI model without fine-tuning. A heuristic verifier checks the declared status, disclaimer, and selected evidence or missing-information mentions. The notebook includes deterministic fallback for failed generation or rejected output. Three saved showcase explanations passed the project verifier.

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

For offline reproduction, open the notebooks from `notebooks/` in numbered order: 01 creates the synthetic cases, 02 encodes and evaluates rules, 03 compares retrieval methods, 04 integrates retrieval and reasoning, and 05 generates and checks explanations. Use the committed artifacts to run the demo without regenerating them. Regenerating explanations in Notebook 05 requires an OpenAI API credential and access to the configured model.

## Related work

- TrialGPT motivates candidate retrieval and criterion-level matching. This project makes the symbolic decisions and their supporting proof records directly inspectable. [Jin et al.](https://arxiv.org/abs/2307.15051)
- Criteria2SQL motivates representing eligibility criteria as executable logic. This project manually encodes a selected subset as rules over structured case facts. [Yu et al.](https://aclanthology.org/2020.lrec-1.714/)
- AutoTrial studies language generation for designing eligibility criteria. Here, the language model verbalizes an existing assessment and its supplied evidence. [Wang et al.](https://arxiv.org/abs/2305.11366)
- NLI4PR motivates reasoning over patient information and trial criteria. The proof table and what-if editor expose the effect of individual structured facts. [Aguiar et al.](https://aclanthology.org/2025.cl4health-1.21/)

## Project status, contributions, and limitations

The project includes the trial corpus, synthetic case set, retrieval benchmarks, integrated rankings, symbolic assessments, proof-guided explanation planning, saved verifier-checked text, deterministic fallback, and the interactive Streamlit demonstration.

- **Mayukha Sista** prepared the trial and synthetic case data, evaluated retrieval methods, and supported integration and local UI testing. Next work includes clean-environment reproducibility and expanding retrieval evaluation.
- **Prashanth Reddy Pavudala** developed the symbolic rule representation and three-valued evaluation and produced criterion-level proof records. Next work includes checking encoded criteria against source text and expanding edge-case coverage.
- **Sai Satwika Reddy K** developed the initial explanation planner, grouped evidence by status, and added missing-information questions. Her Milestone 3 responsibility covers explanation generation, verification, and interface integration. Next work includes stronger evidence checks and additional fallback tests.

The app consumes structured synthetic facts. Free-text patient fact extraction, strict recruitment/age/disease prefilters, and claim-by-claim verification are outside the implemented demo. Five trials have rule coverage, and even those rule sets cover selected criteria. The five-case retrieval benchmark and rule-derived reference statuses are development checks. Broader evaluation, clinician review, and a controlled comparison with a retrieval-plus-LLM baseline remain future work.
