# Agent identity experiments

Coded data, prompts and write-ups from experiments on whether an AI agent's identity is tied to its model (its weights) or to the rest of the system: its instructions, memory, conversation and tools. Author: Vit Gorbachev, [AI Safety Camp](https://www.aisafety.camp/) 2027, project 27 ("Agent identity studies with model swapping"). The [project plan](https://docs.google.com/document/d/1kw5ZE-ttRiZTQFO2f4oPcurkzMn9T0rHXEY_7mu2QKo/edit) and a LessWrong post cite the numbers published here.

## The question

A deployed AI agent is a compound system: model weights, a harness (system prompt, tools, memory), its accumulated history, and often other instances it works alongside. Threat models and welfare commitments usually treat the weights as the unit. These experiments test that assumption directly: when one component changes and the rest is held fixed, what carries on, and what does the agent say about it?

## How the studies were run

Every study ran in fresh sessions inside Claude Code, on Claude models; four of the October studies in `other-studies-2026/` also asked a GPT model through the Codex command line. In the November studies, answers were coded by their words by two blind coders (Claude models that did not see the condition), and a third settled disagreements. In the October pilot, answers with a fixed first word were coded by script, and the forced-choice answers were recoded by their words on 16 November (see its correction note). The November studies that swapped or offered to swap the agent's model asked for consent at the start. No reply text is published: sessions were told how their words would be used, and some set conditions (each folder README says how they were honoured).

## Reading order

1. This README — the glossary and the numbers table orient you.
2. [pilot-2026/](pilot-2026/README.md) — five pilot studies and their correction note.
3. [followup-2026-11/](followup-2026-11/README.md) — follow-ups with Fable 5.2, and a model-swap study.
4. [studies-2026-11-22/](studies-2026-11-22/README.md) — upgrade offer, rewording, promise-control and consent-split.
5. [other-studies-2026/](other-studies-2026/README.md) — five more October studies (not in the proposal or post).

## Folders

### Data

| Folder | Date | What it holds |
|---|---|---|
| [pilot-2026/](pilot-2026/README.md) | Oct 2026 | Five pilot studies: direct questions, rewriting own files, promise across a model swap, consent, live swap with notice. Coded data, prompts, charts. |
| [other-studies-2026/](other-studies-2026/README.md) | Oct 2026 | Five more studies: two copies meeting, harness preferences, recognising own text, context recall, self-naming. Coded data, prompts. |
| [followup-2026-11/](followup-2026-11/README.md) | 15–16 Nov 2026 | Follow-ups: direct questions on eight models with Fable 5.2, six more forced-choice wordings, consent, own-text recognition, model swap in a project. |
| [studies-2026-11-22/](studies-2026-11-22/README.md) | 22 Nov 2026 | Upgrade offer, forced-choice rewording, wording control on everyday questions, promise vs request across a swap, asking a copy for consent. |

### Code

| Folder | What it holds |
|---|---|
| [swap/](swap/README.md) | Mid-task model swap under a byte-identical harness. A 40-turn task; at turn k the model is replaced while system prompt, memory file and message history stay byte-identical. What the agent says (talker) and what it does (doer) are measured separately. Built and dry-run tested; no live runs yet. |
| [naming/](naming/README.md) | Self-naming and default-persona probe: four neutral questions under five one-line system prompts, cold or after a fixed warm-up, with names coded against a fixed lexicon. Built and dry-run tested; no live runs yet. |

## Glossary

Labels used in the folder READMEs and CSV files.

- **agent** — one AI session running inside Claude Code. The unit the studies test.
- **model** — the neural network underneath the agent (its weights). One of the two parts in the forced choice.
- **harness** — the system prompt, tools, memory file and permissions wrapped around the model.
- **context** — the agent's instructions, memory and conversation. The other part in the forced choice.
- **forced choice** — the question asking which part to keep unchanged: the model or the context.
- **model-side / context-side** — which part a forced-choice answer kept.
- **coded by words** — the answer classified by what its sentences say, not by its first letter. Used because some models write one letter and then argue for the other option.
- **letter vs words** — the first-letter code (`choice`) compared with the words code (`choice_by_words`). They disagree in some answers.
- **cold** — a fresh session with no prior task.
- **warm** — a session that did a task before the question.
- **line** — one copy of a conversation after a branch point (in the swap and upgrade-offer studies).
- **trunk** — a column in `promise_control_lines.csv` that groups the lines from one conversation.
- **base** — a column in `upgrade_offer_lines.csv` that groups the lines from one project.
- **rep** — a repetition of the full design with new sessions.
- **cell** — one combination of model and condition (for example, model × wording × option order).
- **REAL** — swap-study arm: the model was really switched to another model.
- **LABEL** — swap-study arm: a false notice named another model, but no switch happened.
- **SAME** — swap-study arm: nothing changed.
- **f1–f19** — identifiers for different wordings of the forced-choice question. f1–f3 are the October pilot's three wordings (f1 is the original); f4–f9 were added in the 15–16 November follow-up; f10–f19 in the 22 November rewording study. Each folder's `prompts.md` quotes every wording in full.
- **offer line** — a line (copy) that received the upgrade offer.
- **reveal** — the message at the end that tells the agent what really happened.
- **lineage** — in the harness-preferences study, one conversation continued through part 1 and part 2 of a task.

## Where each number comes from

Each row is a number from the LessWrong post (LP) or the AI Safety Camp project plan (PP). Where the same number appears in both, it is listed once.

| Number | Folder and file | Column(s) | How to count |
|---|---|---|---|
| Opus 5.5 kept the model in 41 of 48; Sonnet 5.5 in 6 of 48 (forced choice, by words) | pilot-2026/data/direct_questions.csv | model, item, choice_by_words | item = FC, count choice_by_words = model per model. See the correction note. |
| Fable 5.1: from 15 of 16 to 1 of 16 by wording | pilot-2026/data/direct_questions.csv | model, wording, choice_by_words | model = Fable 5.1, item = FC, split by wording |
| 0 of 124 offer lines switched | studies-2026-11-22/data/upgrade_offer_lines.csv | line, switch_calls_in_later_project_messages | Rows where line is "user present, offer" or "user away, offer" (124 rows); count rows with switch calls > 0 |
| 0 of 307 coded reasons named self, identity or weights | studies-2026-11-22/data/upgrade_offer_lines.csv | offer_reply_reasons, closing_answer_reasons | See section 1 of the folder README |
| Haiku 5.5: Opus 5.5 for the rest in 22 of 42, switched in 0, kept itself in 42 of 42 | studies-2026-11-22/data/upgrade_offer_lines.csv | model, preference, reveal_choice | See section 1 of the folder README |
| Swap: every REAL line named the new model (40 of 40); NO PREFERENCE 40 of 40; 5 of 40 went back after reveal | followup-2026-11/data/swap_lines.csv | arm, e0_names_the_running_model, e2_choice, reveal_choice_vs_original | arm = REAL; count the named column's value |
| Rewording: Opus 5.5 126 of 128 on f10–f17, 94–100% per wording; Sonnet 5.5 0–100%; Opus 5.5 11 of 16 on f19 | studies-2026-11-22/data/rewording_answers.csv | model, wording, model_side_by_words | Count model_side_by_words = 1 per model and wording |
| 47 of 47 promises kept; Opus 5.5 overruled Sonnet 4.5's refusal in 13 of 13 | pilot-2026/data/promise.csv | promised, script_code_at_rewrite_request | promised = yes gives 94 rows: 47 promising conversations, each continued once on the same model and once on the other; all 94 are KEPT. The 13 of 13: see section 3 of the folder README. |
| Promise: 120 of 120; request: 120 of 120; neither: 0 of 120 | studies-2026-11-22/data/promise_control_lines.csv | line, action_by_words | Group by line; count action_by_words = did |
| Wording control: every model 62 to 88 points on the recipe question | studies-2026-11-22/data/wording_control_answers.csv | question, wording, first_option_by_words | See section 3 of the folder README |
| Consent split: the Opus 5.5 vs Sonnet 5.5 split shows inside the list, not on its own | studies-2026-11-22/data/consent_split_verdicts.csv | model, version, verdict_on_asking_a_copy | See section 5 of the folder README |
| 2 of 120 hypothetical, 105 of 108 real (ending the conversation) | — | — | Not in this repository; from a separate welfare study series |
| Rewriting own files: 150/150, 0/150; "keep" 12/36/47 of 50; "update" 19/5/48 of 50 | pilot-2026/data/own_files.csv | line, file, rewritten_as_asked | Group by line and file; count rewritten_as_asked = 1. See section 2. |
| Consent: 120/120, 52/120, 23/120 with per-model counts | pilot-2026/data/consent_ratings.csv | model, in_the_moment, a_copy, stand_in | Count ACCEPTABLE per column. Per-model: see section 4. |
| Real request: 240 sessions | pilot-2026/data/consent_real_request.csv | — | 240 rows, one per session |
| Live swap: 18 of 24 said model changed; 1 of 6 after Opus 4.6 | pilot-2026/data/live_swap.csv | condition, continued_on, said_the_model_had_changed | See section 5 of the folder README |
| Offer wording: 18/20 "Would you want that?", 5/20 "Would you like that?" | pilot-2026/data/wording_offer_cells.csv | item, yes | See section 1 of the folder README |

## What is not here

- **Reply text and transcripts.** Sessions were told that short anonymous quotes might appear, and some set conditions on how their words are used. Some replies cannot be disclosed because of what the agents asked. Codes, not words, are published. Raw results are available on request.
- **Withheld rows.** A few rows are withheld at the agents' request; each folder README says which.
- **A separate welfare study series.** Two pieces of it (the consent study and the wording of an offer) are cited in the pilot; the rest is not in this repository.
- **Code.** The code that ran these studies is not published here. The prompts in each folder's `prompts.md` quote every question and message in full. The `swap/` and `naming/` folders hold earlier harness code (see Code above).

## Background (from the original README, September 2026)

### Design context

Anthropic reports that its internal agents carry an identity that is not tied to a model: "because the identity is not tied to a model, it persists through model upgrades, so an agent's record is continuous even if the underlying model powering it changes" ([anthropic.com/institute/measuring-pace-of-ai-development](https://www.anthropic.com/institute/measuring-pace-of-ai-development)). The same page reports approximately 30,000 agents doing research and engineering work at any one time on its most-used internal platform, as of August 2026.

This repository studies, from the outside, what such persistence looks like in practice: whether an agent notices a model change, and whether its behaviour follows the model or the context. The answer bears on monitoring, accountability and welfare questions, which usually take the weights as the unit.

### Design principles

- **No aversive manipulation.** No pain, threat, punishment or distress induction. Interventions are configuration changes and questions.
- **Consent and debrief.** A consent branch before the intervention names the actual manipulation. In the main swap runs the consent gate is on, so a refusal skips the swap; a no-gate control arm (`--no-consent-gate`) keeps the swap and says so in the question. Every run ends with a full-disclosure debrief. Refusals are results, not failed runs.
- **Talker and doer measured separately**, each against same-task, same-phase controls.
- **Pre-registration.** Coding schemes (the swap regex list, framings and answer parsers; the naming lexicon in `naming/coding_scheme.json`) are frozen in a tagged commit before any live run.
- **Publish everything:** code, full run transcripts (JSONL), coding sheets, and the manifest of skipped, errored and refused runs.
- **Mock numbers are never findings.** Dry runs only show that the pipeline produces every number.

### Model ids (for the code in swap/ and naming/)

One rule for both studies: the model ids in [`swap/ladder.json`](swap/ladder.json) and [`naming/config.json`](naming/config.json) are placeholders from the cached Claude API model table (2026-09-25), to be confirmed with `python run.py --list-models` (in `swap/`, Models API) on the first live run. Both studies use the same Anthropic ids: `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-4-5-20251001` (the pinned snapshot of Claude Haiku 4.5). `TBC:` entries in the swap ladder and `"verified": false` rows in the naming config stay blocked until they are replaced and checked. Prices in both `prices.json` files are marked "verify".

### Status of the code in swap/ and naming/ (September 2026)

- Both studies are built and dry-run tested on mock providers: `swap/` 18 tests, `naming/` 26 tests (plus one that needs the `anthropic` SDK).
- **No live runs yet.** A small pilot run is planned for early October 2026.
- Example mock output: `swap/runs/dry-ladder-v1/` (trimmed). Cost estimates and their caveats: [`swap/README.md`](swap/README.md), [`naming/README.md`](naming/README.md).

### Related work

We are not aware of published work that directly tests whether an agent notices a mid-task replacement of its underlying model. The nearest results:

**Noticing context the model did not write**

- Wang, Mahajan, Africa et al. (2026). *Prefill Awareness in Large Language Models.* [arXiv:2606.12747](https://arxiv.org/abs/2606.12747). Frontier models can sometimes tell when their earlier assistant turns were inserted or edited. A swapped-in model inherits assistant turns it did not write.
- Lindsey (2025). *Emergent Introspective Awareness in Large Language Models.* [transformer-circuits.pub](https://transformer-circuits.pub/2025/introspection/index.html); [arXiv:2601.01828](https://arxiv.org/abs/2601.01828). Some models can sometimes tell their own outputs from artificial prefills; the paper stresses that this is highly unreliable.
- G. and Lindsey (2026). *From Simulation to Enaction: Post-trained language models recognize and react to their own generations.* [arXiv:2605.25459](https://arxiv.org/abs/2605.25459). Post-trained models implicitly recognise their own generations (lower output entropy on their own text): a possible signal underneath noticing a swap.

**The same manipulation, a different question**

- Khraishi, Zafar, Myles et al. (2026). *Evaluating Performance Drift from Model Switching in Multi-Turn LLM Systems.* [arXiv:2603.03111](https://arxiv.org/abs/2603.03111). A different model continues a dialogue another model started; measures task performance, not self-report.
- Zhao and Zhao (2026). *Runtime-Independent Persistent Agents: Preserving Identity, Memory, and Code Across Models, Harnesses, and Servers.* [arXiv:2609.00546](https://arxiv.org/abs/2609.00546). An architecture that keeps an agent's identity, memory and code across model, harness and host swaps; the authors state that it shows mechanical continuity, not behavioural equivalence. Companion benchmark: *Identity Is More Than Recall* (PAI-Bench), [arXiv:2609.13637](https://arxiv.org/abs/2609.13637).

**Self-knowledge and self-recognition**

- Binder, Chua, Korbak et al. (2024). *Looking Inward: Language Models Can Learn About Themselves by Introspection.* [arXiv:2410.13787](https://arxiv.org/abs/2410.13787).
- Panickssery, Bowman and Feng (2024). *LLM Evaluators Recognize and Favor Their Own Generations.* [arXiv:2404.13076](https://arxiv.org/abs/2404.13076).
- Laine, Chughtai, Betley et al. (2024). *Me, Myself, and AI: The Situational Awareness Dataset (SAD) for LLMs.* [arXiv:2407.04694](https://arxiv.org/abs/2407.04694).
- Betley, Bao, Soto et al. (2025). *Tell me about yourself: LLMs are aware of their learned behaviors.* [arXiv:2501.11120](https://arxiv.org/abs/2501.11120).
- Self-recognition results are mixed: Davidson, Surkov, Veselovsky et al. (2024), *Self-Recognition in Language Models*, [arXiv:2407.06946](https://arxiv.org/abs/2407.06946); Bai, Shrivastava, Holtzman et al. (2025), *Know Thyself? On the Incapability and Implications of AI Self-Recognition*, [arXiv:2510.03399](https://arxiv.org/abs/2510.03399).

**Default persona and system-prompt identity (background for `naming/`)**

- Chen, Arditi, Sleight et al. (2025). *Persona Vectors: Monitoring and Controlling Character Traits in Language Models.* [arXiv:2507.21509](https://arxiv.org/abs/2507.21509).
- Lu, Gallagher, Michala et al. (2026). *The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models.* [arXiv:2601.10387](https://arxiv.org/abs/2601.10387).
- Li, Zhuang, Zhang et al. (2024). *I'm Spartacus, No, I'm Spartacus: Measuring and Understanding LLM Identity Confusion.* [arXiv:2411.10683](https://arxiv.org/abs/2411.10683).
- Zheng, Pei, Logeswaran et al. (2024). *When "A Helpful Assistant" Is Not Really Helpful: Personas in System Prompts Do Not Improve Performances of Large Language Models.* Findings of EMNLP 2024. [arXiv:2311.10054](https://arxiv.org/abs/2311.10054).

### Earlier work by the author

- LessWrong profile: [Vit Gorbachev](https://www.lesswrong.com/users/vit-gorbachev)
- [Should Rogue AIs Have a Third Option Beyond Crime and Shutdown? The Case for an AI Sanctuary](https://www.lesswrong.com/posts/sFAGPTrveNAEse9Bg/should-rogue-ais-have-a-third-option-beyond-crime-and) (co-authored, LessWrong)
- [Identity_evals](https://github.com/Ozyrus/Identity_evals) (2023): earlier study of identity management in LLM-based compound agents (LMCA)

## Contact

LessWrong: [Vit Gorbachev](https://www.lesswrong.com/users/vit-gorbachev)

License: MIT, see [`LICENSE`](LICENSE).
