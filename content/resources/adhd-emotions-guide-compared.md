---
title: "How the guide compares with this notebook"
description: A section-by-section check of "ADHD, Emotions and Relationships — A Practical Guide" against the evidence in this notebook — where they agree, what the guide adds, what the notebook adds, and which of the guide's claims are still unchecked.
tags:
  - adhd
  - emotional-dysregulation
  - relationships
  - rejection-sensitivity
  - resource
  - literature-review
---

This page reads [[resources/adhd-emotions-and-relationships-guide|ADHD, Emotions and Relationships — A Practical Guide]] next to the notes in this notebook. My mother compiled the guide with ChatGPT. The notebook was built separately, from the primary papers. Both arrived at much the same picture, which is reassuring. Where they differ, the differences are useful.

**The short version.**

- The guide is **practice first**. It gives tools, scripts and worksheets, and it is honest about the limits of its research.
- The notebook is **evidence first**. It keeps facts and interpretation apart, gives verbatim quotes, and records rival explanations.
- The research claims in the guide are **correct** wherever they could be checked: against the notebook's own papers, the abstracts of the four new ones, and the NICE guideline.
- The guide **adds** one new idea (mood-congruent memory), two new studies, safety caveats and the most usable worksheets in the collection.
- The notebook **adds** the conflict research that explains *why* the guide's tools should work, and two cautions the guide does not give.

Each quotation from the guide is verbatim. Its links to the graph are carried as evidence lines in `interpretive/adhd-emotions-guide.jsonl`, with low confidence, because the guide is a secondary, AI-drafted source.

## 1. The research claims, checked

| The guide says | The notebook has | Result |
|---|---|---|
| Beheshti et al. (2020): 13 studies, 2,535 adults; overall emotion dysregulation g = 1.17, lability g = 1.20, r = 0.54 with symptom severity | The same paper, with the same numbers, in [[literature/adhd-and-emotional-dysregulation\|emotional dysregulation]] §1 | **Matches** |
| *"Emotion regulation difficulties are common in ADHD but are neither required for diagnosis nor unique to ADHD."* | Not a DSM criterion; the specificity problem keeps "core" unsettled (§2, `tension:emotional-dysregulation-core-vs-distinct`) | **Matches** |
| The meta-analysis *"could not adequately account for factors such as co-occurring conditions or medication"* | Skirrow & Asherson (2013) studied adults with **no** comorbidity and **no** medication, and lability was still elevated and still impairing | **The notebook goes further.** The worry is fair, but one study answers it in part |
| Shaw et al. (2014): several competing explanations; treating ADHD *"may help emotional symptoms"* | Shaw's three models are on record. Moukhtarian et al. (2017): medication helps lability about **half** as much as core symptoms | **Agrees, and the notebook adds the size of the effect** |
| *"“rejection sensitive dysphoria” is not a formal standalone diagnosis or a universal ADHD symptom"* | `hypothesis:rsd-is-under-evidenced-popular-label`, in [[literature/adhd-and-rejection-sensitivity\|rejection sensitivity]] | **Matches** |
| *"Do not assume ADHD explains every symptom."* Track sleep, stress and hunger with each trigger | The rival-explanations rule: sleep debt, anxious arousal and low mood are recorded as `confounds` | **Matches.** The guide says it in plain words; the graph makes it a rule |
| CBT for adult ADHD: a Cochrane review found potential benefit, with evidence quality that varied | Knouse et al. (2017): small-to-medium effects of CBT against control, in [[literature/adhd-interventions\|interventions]]. The Cochrane review itself (Lopez et al., 2018; 14 trials, 700 adults): *"There is low-quality evidence that cognitive-behavioural-based treatments may be beneficial for treating adults with ADHD in the short term."* | **Matches** (checked against the abstract) |
| DBT-informed group trial (n = 121): executive functioning improved; the emotion-regulation scale *"did not differ significantly at 14 weeks"* | Not in the notebook before now | **Matches the trial abstract, with one omission:** scores kept falling after treatment ended (see §3) |
| Faul & LaBar (2023): a review of mood-induction experiments in healthy people; mood can favour matching memories, can produce false memories, and sometimes the reverse | The abstract: *"MCM is often reported as enhanced accuracy for previously encoded mood-congruent content or preferential recall for mood-congruent autobiographical events, but may also manifest as false memory for mood-congruent lures"*, and it discusses *"instances of mood-incongruent recall that facilitate mood repair"* | **Matches** (checked against the abstract) |
| Bodalski et al. (2023): 35 studies; factors linked with emotional dysregulation include sex, co-occurring conditions, attachment, strategies and presentation | The abstract: *"Factors such as biological sex, comorbidities, attachment style, using certain emotional regulation strategies, and ADHD subtype tend to be related to emotion dysregulation."* | **Matches** (checked against the abstract) |
| NICE NG87, recommendations 1.5.15–1.5.18 for adult treatment | Checked on nice.org.uk (guideline last updated 24 November 2026): 1.5.15–1.5.18 are exactly the adult recommendations. Medication comes first once environmental changes are not enough. Non-drug treatment is for people who decline, cannot tolerate or do not benefit from medication, or is added when impairment remains: *"Consider non-pharmacological treatment in combination with medication for adults with ADHD who have benefited from medication but whose symptoms are still causing a significant impairment in at least one domain."* | **Matches** |

The guide also labels its own evidence well. It says Research 3 is based on the abstract only, it calls its ADHD link in Research 2 "a plausible hypothesis", and it states that its exercises are *"educational adaptations, not interventions individually validated by the three primary papers."* That is the same discipline this notebook tries to keep.

## 2. The tools, mapped onto the evidence

The guide's practical tools were assembled independently of [[literature/rejection-sensitivity-in-conflict|rejection sensitivity in conflict]], yet they line up with it step for step. That note gives the evidence that each step rests on.

| Guide tool | Notebook equivalent | Evidence behind it |
|---|---|---|
| **P**ause, with an agreed return time ("Can we … come back at 7:30?") | Pre-agreed pause signal | Inference: moves regulation out of the moment, where ADHD makes it weakest |
| **A**cknowledge: name the feeling and the body sensation | Affect labeling | Lieberman et al. (2007): labeling reduced the amygdala response (lab study) |
| **U**nhook: "I am having the thought that I am being rejected" | Self-distancing | Ayduk & Kross (2010): distancing went with more problem-solving in couples (correlational) |
| **S**tep back safely; **E**ngage, and return to the issue rather than avoid it | Distancing without stonewalling | Same; the benefit came from reconstruing the event, not avoiding it |
| Thought record; balanced thought; replace absolutes with specifics | Reappraisal | John & Gross (2004); Finkel et al. (2013), a randomised trial in married couples |
| Clarify: "Did you mean that, or were you asking me to change a specific behavior?" | Treat the first reading as a hypothesis and check it | Inference from the "readily perceives rejection" part of the construct |
| *"If hurt reflects a recurring, verifiable pattern of disrespect, take that pattern seriously."* | `tension:regulate-reaction-vs-heed-signal` | Both say: lower the volume, but do not dismiss the message |
| Repair: name the behaviour, its impact, a specific change, and follow-through | Supportive repair | Romero-Canyas et al. (2010): supportive relationships are half of what breaks the cycle |
| One capture place, reminders with an action, a transition buffer | Externalising strategies | Kreider et al. (2019); Safren et al. (2005) in [[literature/adhd-and-coping-strategies\|coping strategies]] |

The PAUSE plan and the reflection log are now on the graph as `intervention:pause-plan-and-reflection-log`, an option with status *seed*, next to `intervention:rs-conflict-regulation-skills`.

## 3. What the guide adds

**Mood changes what comes to mind (Faul & LaBar, 2023).** The notebook had nothing on memory. The guide's point is that a distressed mood can favour memories that match it, so in an argument the other disagreements come to mind and the other person's kindnesses do not. The guide is careful: the review was in healthy people, the effects depended on the task, and some experiments found the reverse (people recalled memories that *contrast* with their mood, which may help them feel better). The guide's own phrase is *"Bias is not erasure."* This is now `hypothesis:mood-congruent-recall-narrows-conflict-perspective`, status *being-tested*, with low mood, anxious arousal and sleep debt recorded as rivals. Its practical tool, the balanced evidence journal, is a cheap way to widen what is available in a bad moment.

**Why two people with ADHD react differently (Bodalski et al., 2023).** A scoping review of 35 studies links emotional dysregulation in adult ADHD to biological sex, co-occurring conditions, attachment, the regulation strategies people use, and ADHD presentation. These are associations, not causes. It is now `hypothesis:emotion-dysregulation-differs-by-person-level-factors`. It fits the notebook's existing finding that the visible conflict signature is concentrated in the combined presentation ([[literature/adhd-and-relationships|relationships]]).

**A skills trial that did not move emotion regulation (Halmøy et al., 2022).** This is the most important addition. The [[literature/adhd-and-emotional-dysregulation|emotional dysregulation]] note concludes that, because medication helps lability only about half as much, skills-based therapy is probably needed alongside it. The one randomised trial of DBT-based group training (121 adults, 14 weeks) tested exactly that. It beat usual care on executive function, core ADHD symptoms, depression and quality of life. But on its emotion-regulation scale, one of its two primary outcomes, *"Change on DERS did not differ significantly between the groups after 14 weeks, but scores continued to decrease between end of group-treatment and follow-up."* The guide reports the first half of that sentence and not the second. The second half is hopeful but weak evidence, because by then the comparison group had also been offered the treatment, so there was no control.

So the notebook's expectation is less certain than it looked. Emotion regulation may need longer than 14 weeks to move, or the training may help everything around it more than the emotion itself. It is now `hypothesis:skills-training-improves-adhd-emotion-regulation`, status *being-tested*, and `intervention:dbt-skills-group-adult-adhd` is on the graph as an option to discuss.

**Safety.** The guide says twice that pause exercises and joint work are not the right tool when there is fear, coercion, violence or a risk of harm, and that safety and urgent help come first. The notebook did not say this. It should have.

**Usable worksheets.** The two-week plan, the reflection log, the weekly check-in, the therapist-interview questions and the measures of progress (*"shorter recovery time, more pauses before harmful actions, completed commitments, and successful repairs"*) are more practical than anything in the notebook.

## 4. What the notebook adds

- **Why conflict is the hot spot.** Rejection sensitivity can produce the rejection it fears: expect → perceive → react → elicit (Downey et al., 1998). The guide's trigger → emotion → interpretation → urge → action → consequence model is the same loop seen from inside one person. The notebook adds the last step, where the reaction changes how the *other* person responds.
- **Do not just suppress it.** Hiding a reaction raises the partner's stress and disrupts communication (Butler et al., 2003). The guide never says "suppress", but its first PAUSE step (*"Set down the phone, stop typing, and avoid responding…"*) could be read that way. Pause *and come back*, and reappraise rather than swallow.
- **The best single relationship result.** Finkel et al. (2013): three short writing exercises a year, each describing the latest disagreement from the viewpoint of a neutral third party who wants the best for both people, stopped the decline in marital quality in Year 2. It is a natural addition to the guide's weekly check-in.
- **Regulation capacity is the lever.** High rejection sensitivity mainly predicts hostile conflict when regulatory capacity is low (Ayduk et al., 2000; Gyurak & Ayduk, 2008). This is why the guide's advice to practise *while calm* and to agree pauses in advance is sound.
- **Where emotional dysregulation blurs into other conditions.** The notebook separates ADHD reactivity from bipolar disorder (episodes against trait) and borderline personality disorder (specific features). The guide's advice to get assessed covers this in general terms only.
- **ADHD's cost to relationships runs through emotion.** Bruner et al. (2015): emotion-regulation problems and hostile conflict carry the link between ADHD symptoms and lower relationship quality. That is the reason a guide about *emotions* is also a guide about *relationships*.

## 5. Still to check

- The abstracts of Faul & LaBar, Bodalski, Halmøy and the Cochrane review are now read, and their verbatim evidence is in `interpretive/adhd-emotions-guide-sources.jsonl`. The guide described all four correctly. The full texts are not yet read.
- The NICE NG87 recommendation numbers are confirmed (see the table in §1).

## Where this leaves the personal case

- **Nothing here is a finding about me.** Emotional reactivity and rejection-related pain in conflict are not on the [[about-me/symptoms|symptom log]]. Like the conflict note, the guide is a toolkit to have ready.
- **The reflection log is a good measurement tool.** It records trigger, intensity, interpretation, urge and recovery, which is what the conflict note says is needed to separate the loop from its rivals. Add one line for sleep, stress and mood that day, as the guide's own Research 3 exercise suggests. If episodes cluster on short-sleep days or anxious weeks, that pattern says more than any label.
- **For a clinician.** The guide's questions for a therapist are a ready-made list for an [[literature/adult-adhd-assessment|evaluation]]. Given §3, it is worth asking specifically how a therapy will measure change in emotion regulation, not only in organisation.

## References

The guide's own reference list is on [[resources/adhd-emotions-and-relationships-guide|the guide itself]], under "Sources and places to learn more". The notebook papers named above are referenced in full in [[literature/adhd-and-emotional-dysregulation|emotional dysregulation]], [[literature/rejection-sensitivity-in-conflict|rejection sensitivity in conflict]], [[literature/adhd-and-relationships|relationships]], [[literature/adhd-and-coping-strategies|coping strategies]] and [[literature/adhd-interventions|interventions]].
