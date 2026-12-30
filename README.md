# Prebuttals in Persuasion

This project explores what makes an argument persuasive, using discussions from Reddit's r/ChangeMyView, a forum where opinions that dissent from the original poster are rewarded with deltas if they succeed in swaying the original poster's view. 

In the first iteration of this project, I used matched pairs of successful and unsuccessful arguments to investigate whether particular forms of objections were associated with opinion change. In the following iteration, I narrowed the scope to examine how commenters engage with objections the original poster anticipated in their argument. 

## Research Motivation 
The project began with an attempt to classify arguments based on how commenters challenge a viewpoint; I wanted to see whether certain kinds of objections were more effective at changing someone's view. 
In classifying responses, I found that the original taxonomy distinguished between types of objections without accounting for whether those objections engaged with OP's anticipated reasons for dismissing them. 

For example, if an OP posts: 
"I support universal basic income. I know people argue that it would discourage employment, but I think most people find a sense of purpose in their work." 

Possible replies may include: 

A: "UBI may discourage people from working because they don't need to work to maintain the necessities of living." 
B: "Even if people find purpose through working, it doesn't necessitate that they would continue to work in socially necessary jobs that they regard as unpleasant." 

Both replies challenge the practical consequence of UBI; under the first taxonomy, replies A and B would be classified similarly. However, in that reply, B specifically challenges the OP's preemptive response to the objection. 

This anticipatory defense, a prebuttal, attempts to address an objection before it's raised.
Are arguments more likely to change someone's mind if they engage with the reasons a person has already given for dismissing an objection rather than just raising the objection? 


## Findings at a glance

| Stage                       | Result                                                                                                           |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Classification prototype    | A zero-shot LLM reached 53.3% accuracy while fine-tuned DistilBERT reached 26.7% and collapsed toward one label.      |
| Matched-pair pilot          | Across 100 matched argument pairs, no challenge type remained statistically significant after Holm correction.      |
| Follow-up feasibility study | Of 50 candidate posts, 43 contained explicit preemptive defenses; within which were 88 distinct preemptions. |

The pilot did not establish an association between particular types of objections and opinion change.

## Research Development
### 1. Classification prototype
I began by manually labeling 100 comments across four argument categories to see whether a model could learn to distinguish among them. Some of the distinctions I was making between arguments were not reflected in the model's predictions. A zero-shot LLM baseline reached 53.3% accuracy. A fine-tuned DistilBERT model reached 26.7% and predicted `practical_consequence` for 13 of 15 test examples. The original evaluation is documented in [the classifier results](docs/results.md). 

### 2. Matched-pair pilot

Because the classifier did not adequately discern under the given taxonomy, I decided to investigate through manual annotation. For the next iteration, I wanted to examine whether certain types of objections were more likely than others to receive deltas. Using a sample of 100 matched pairs from the Webis-CMV-20 corpus, I paired semantically similar arguments that received a delta with those that did not. I wanted to see what distinguished two otherwise similar arguments when only one had changed the OP's view. 

For each label, I calculated within-pair prevalence differences and paired bootstrap confidence intervals. I also examined discordant-pair counts and corrected matched odds ratios, using McNemar tests with Holm correction to account for multiple comparisons. None of these associations remained statistically significant. The aggregate results are in results/pilot-analysis.json. 

### 3. Prebuttals 
While annotating arguments, I became interested in the difference between raising an objection to someone's position and responding to the reasons that person had already given for dismissing an opposing view. Because under the existing taxonomy, these arguments could be labeled under the same classification, I refined the investigation to understanding the relationship between prebuttals and opinion change. Using a high-recall retrieval pipeline that found 631 submissions, the posts were further refined using deduplication, authorship, temporal, and leakage filters. 


| Screening result                   | Posts |
| ---------------------------------- | ----: |
| Eligible preemption present        |    43 |
| No explicit preemption             |     5 |
| Excluded discussion-dependent edit |     2 |

Within 43 eligible posts, there were 88 distinct preemptions. 29 posts contained more than one prebuttal. Before comparing these annotations against delta outcomes, I need to establish whether another annotator would interpret the prebuttals similarly. 

See the [study design](docs/study-design.md), [preemption annotation guide](docs/preemption-annotation-guide.md), and [feasibility report](docs/feasibility.md).

## Argument taxonomy

| Label                         | Question being challenged                                                    |
| ----------------------------- | ---------------------------------------------------------------------------- |
| `definition_challenge`        | Has a term, category, or distinction been defined incorrectly?               |
| `evidence_scope_challenge`    | Is the evidence inaccurate, unrepresentative, or overgeneralized?            |
| `causal_reframe`              | Is there a different explanation for the observed outcome?                   |
| `practical_consequence`       | Would the proposal create feasibility problems, incentives, or side effects? |
| `normative_premise_challenge` | Is the underlying moral judgment or priority mistaken?                       |
| `inference_challenge`         | Does the conclusion fail to follow from the premises?                        |
| `other_challenge`             | Is another substantive mechanism present?                                    |
| `no_substantive_challenge`    | Does the reply fail to challenge the stated view?                            |

The complete definitions and boundary cases are documented in the [pilot annotation guide](docs/annotation-guide.md).

## Reliability and data-quality controls

A post edited in response to an earlier comment could be mistaken for an instance in which the OP has anticipated an objection. 
The checks to counter this possibility included: 
- restricting the sample to one matched pair per submission
- reading through the comments to account for chronology of edits
- excluding deleted text and edits from discussions
- separation between annotations and outcomes
- including automated tests across Python 3.11 and 3.14

## Run Project
### Requirements

* Python 3.11 or later
* Git

```bash
git clone https://github.com/aayushalayla/prebuttals.git
cd prebuttals

python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements-dev.txt
```

Run the quality checks:

```bash
ruff check .
ruff format --check .
python3 -m unittest discover -s tests -v
```

Regenerate the public pilot figure:

```bash
python3 scripts/plot_pilot_results.py
```

## Research Corpus 

 Download the `pairs.jsonl.bz2` file from the [Webis ChangeMyView Corpus 2020](https://doi.org/10.5281/zenodo.3778298):

```bash
mkdir -p data/raw

curl -L \
  "https://zenodo.org/records/3778298/files/pairs.jsonl.bz2?download=1" \
  -o data/raw/webis-cmv-20-pairs.jsonl.bz2
```

Build the blinded pilot or Study Two candidate files:

```bash
python3 scripts/build_annotation_sample.py
python3 scripts/build_preemption_candidates.py
```

Run the annotation interfaces from the repository root:

```bash
python3 scripts/annotate.py
python3 scripts/annotate_preemptions.py --limit 50
```


## Repository structure

```text
.
├── .github/workflows/ci.yml
├── assets/
│   └── pilot-primary-effects.svg
├── docs/
│   ├── annotation-guide.md
│   ├── data-quality.md
│   ├── feasibility.md
│   ├── pilot.md
│   ├── preemption-annotation-guide.md
│   ├── results.md
│   └── study-design.md
├── results/
│   └── pilot-analysis.json
├── scripts/
│   ├── analyze_outcomes.py
│   ├── annotate.py
│   ├── annotate_preemptions.py
│   ├── build_annotation_sample.py
│   ├── build_preemption_candidates.py
│   └── plot_pilot_results.py
├── tests/
├── validate_annotations.py
├── requirements-dev.txt
└── README.md
```

## Limitations

* I used deltas as an indicator for persuasion, though this does not always establish what argumentative feature changed someone's mind. 
* The pilot contains 100 matched pairs. 
* I conducted the annotations myself, and additional annotations would 
* The pilot taxonomy and analysis were not preregistered, so its results are exploratory.
* The Webis-CMV-20 corpus contains discussions posted through September 2017 and may not represent current platform behavior.
* The follow-up study completed feasibility screening but not reply annotation or outcome analysis.

## Data source and attribution

Prebuttals uses the `pairs.jsonl.bz2` subset of the Webis ChangeMyView Corpus 2020 (Webis-CMV-20), created by Nikolay Kolyada, Khalid Al-Khatib, Michael Völske, Shahbaz Syed, and Benno Stein.
The original dataset is available at [DOI 10.5281/zenodo.3778298](https://doi.org/10.5281/zenodo.3778298)
