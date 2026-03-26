# HORMONES.md — Human Hormone Catalog (Unified Spec)

> Reference specification for the Hormone Engine. Documents each hormone's biological function, behavioral effects, cycles, interactions, and virtual mapping — as the basis for simulation.
>
> **Merged from:** Claudio's research (16 hormones, behavioral clusters) + Diana's research (14 hormones, virtual mappings, interaction matrix). Unified: 18 hormones.

---

## Table of Contents

1. [Testosterone](#1-testosterone)
2. [Estradiol](#2-estradiol)
3. [Progesterone](#3-progesterone)
4. [Cortisol](#4-cortisol)
5. [Oxytocin](#5-oxytocin)
6. [Dopamine](#6-dopamine)
7. [Serotonin](#7-serotonin)
8. [Adrenaline (Epinephrine)](#8-adrenaline)
9. [Norepinephrine](#9-norepinephrine)
10. [Melatonin](#10-melatonin)
11. [Vasopressin (ADH)](#11-vasopressin)
12. [Prolactin](#12-prolactin)
13. [DHEA](#13-dhea)
14. [Insulin](#14-insulin)
15. [Leptin & Ghrelin](#15-leptin--ghrelin)
16. [Endorphins](#16-endorphins)
17. [GABA](#17-gaba)

---

## 1. Testosterone

**Produced by:** Testes (primarily), adrenal cortex, ovaries (small amounts)
**Type:** Steroid (androgen)

### Biological Function
- Promotes sperm production and male secondary sexual characteristics
- Increases muscle mass, bone density, and red blood cell production
- Can be converted to estradiol via aromatase enzyme in nerve cells

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Passivity, fatigue, low libido, indecision, depression |
| Moderate | Assertiveness, confidence, energy, motivation, healthy libido |
| High | Dominance, risk-taking, competitiveness, controlled aggression |
| Very high | Uncontrolled aggression ("roid rage"), extreme impulsivity, hostility |

**Detailed effects:**
- **Motivation & drive** — increases dopamine synthesis and receptor sensitivity in mesolimbic reward pathways
- **Risk tolerance** — higher testosterone correlates with greater risk-taking
- **Competitiveness** — rises before competition, increases further in winners, drops in losers
- **Assertiveness** — promotes confident, decisive action
- **Sexual motivation** — drives libido in both males and females
- **Spatial cognition** — enhances spatial reasoning and navigation

### Cycles
- **Circadian:** Peaks in early morning (6-8 AM), lowest in late evening. ~30% variation across day
- **Ultradian:** Pulsatile release every 60-90 minutes
- **Seasonal:** Higher in autumn, lower in spring (in males)
- **Age:** Peaks at ~20 years, declines ~1% per year after 30
- **Reactive:** Increases with exercise, competition, sexual anticipation; decreases with defeat, chronic stress, sleep deprivation
- **Half-life:** 10-100 minutes (free); days (protein-bound)

### Sex Differences
- Males: 270-1070 ng/dL (10-20x female levels; primary driver of male behavioral profile)
- Females: 15-70 ng/dL (still significant for libido, energy, mood)

### Key Interactions
- Converted to **estradiol** via aromatase (many "male" behaviors are actually estrogen-mediated)
- Suppressed by chronic **cortisol** elevation
- **Potentiates dopamine** (increases synthesis and receptor sensitivity)
- Partially **antagonizes oxytocin** in competitive contexts
- Testosterone high + cortisol low = effective social dominance

### Virtual Mapping
```json
{
  "triggers": ["competition", "direct_challenge", "public_achievement", "victory"],
  "effects": ["increased_assertiveness", "risk_taking", "confidence", "decision_speed"],
  "cycle": "circadian_morning_peak",
  "decay_rate": 0.08,
  "gender_diff": "Male profile: 10-20x higher baseline, greater reactivity to competition. Female profile: present but modulated by estradiol."
}
```

---

## 2. Estradiol (Estrogen)

**Produced by:** Ovaries (primarily), adrenal glands, fat tissue, brain (via aromatase from testosterone)
**Type:** Steroid (estrogen)

### Biological Function
- Regulates female reproductive cycle and secondary sex characteristics
- Protects bone density, cardiovascular health
- Neuroprotective — maintains brain structure and function
- Amplifies oxytocin receptor expression
- Upregulates serotonin synthesis

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Irritability, fatigue, brain fog, reduced empathy, depression |
| Moderate | Sociability, empathy, sharp verbal memory, emotional stability |
| High (pre-ovulation) | Peak sociability, verbal creativity, high libido, perceived attractiveness |
| Rapid fluctuations | Mood swings, anxiety, emotional sensitivity (PMS, perimenopause) |

**Detailed effects:**
- **Mood regulation** — upregulates serotonin synthesis, inhibits MAO degradation
- **Social cognition** — enhances emotional recognition, empathy, social memory
- **Verbal fluency** — improves language processing and verbal memory
- **Emotional memory** — strengthens encoding of emotionally significant events
- **Bonding & attachment** — facilitates pair bonding and social affiliation
- **Cognitive flexibility** — enhances ability to switch between tasks and strategies

### Cycles
- **Menstrual (28-day):** Two peaks — mid-follicular (~Day 12) and mid-luteal (~Day 21). Lowest during menstruation
- **Circadian:** Minor daily variation, peaks in morning
- **Age:** Rises at puberty, fluctuates cyclically during reproductive years, drops dramatically at menopause
- **Half-life:** 13-20 hours
- **Reactive:** Increases with sexual activity, social bonding; affected by stress, body fat percentage

### Sex Differences
- Females: 30-400 pg/mL (varies dramatically across menstrual cycle)
- Males: 10-40 pg/mL (converted from testosterone; important for brain function)

### Key Interactions
- Derived from **testosterone** via aromatase
- **Enhances serotonin** (synthesis ↑, degradation ↓) and **dopamine** activity
- **Amplifies oxytocin** receptor expression (increases sensitivity to bonding signals)
- Works with **progesterone** in reproductive cycle (antagonistic in some brain effects)

### Virtual Mapping
```json
{
  "triggers": ["rich_social_interaction", "emotional_expression", "collaborative_context"],
  "effects": ["increased_empathy", "improved_social_memory", "oxytocin_amplification", "verbal_creativity"],
  "cycle": "simulated_28day_cycle",
  "decay_rate": 0.05,
  "gender_diff": "Female profile: high baseline, marked cycles. Male profile: low and stable baseline."
}
```

---

## 3. Progesterone

**Produced by:** Ovaries (corpus luteum), placenta during pregnancy, adrenal glands
**Type:** Steroid (progestogen)

### Biological Function
- Prepares and maintains uterine lining for pregnancy
- Precursor to other steroid hormones (cortisol, testosterone)
- Calming effect via metabolite allopregnanolone on GABA-A receptors

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Increased anxiety, insomnia, irritability |
| Moderate | Calm, relaxation, reduced anxiety |
| High (luteal/pregnancy) | Sedation, introspection, reduced libido, nesting behavior |
| Rapid withdrawal (premenstrual) | PMS: irritability, emotional lability, anxiety |

**Detailed effects:**
- **Calming / anxiolytic** — allopregnanolone enhances GABA-A receptor activity
- **Sedation** — promotes sleepiness, reduces arousal
- **Memory modulation** — can impair verbal memory but enhance emotional memory consolidation
- **Reduced aggression** — dampens aggressive responses
- **Nesting behavior** — promotes preparation and protective behaviors

### Cycles
- **Menstrual (28-day):** Low in follicular phase, rises sharply after ovulation (Day 14), peaks mid-luteal (~Day 21), drops before menstruation
- **Pregnancy:** Increases 10-20x
- **Half-life:** 5 minutes in blood (active metabolites persist longer)
- **Age:** Declines with menopause

### Sex Differences
- Females: 0.1-25 ng/mL (dramatic variation across cycle and pregnancy)
- Males: 0.1-0.5 ng/mL (low but present; precursor role)

### Key Interactions
- Works with **estradiol** in reproductive cycle (often opposing brain effects)
- Metabolite enhances **GABA** transmission (calming)
- Rapid withdrawal disrupts **serotonin** signaling (PMS mechanism)
- High levels suppress **gonadotropin** release

### Virtual Mapping
```json
{
  "triggers": ["stable_period", "post_achievement", "safe_context"],
  "effects": ["calm", "introspection", "reduced_reactivity", "maintenance_mode"],
  "cycle": "long_cycle_complementary_to_estradiol",
  "decay_rate": 0.08,
  "gender_diff": "Female profile: marked cycles with significant behavioral effects. Male profile: low and constant baseline."
}
```

---

## 4. Cortisol (Glucocorticoid)

**Produced by:** Adrenal cortex, regulated by HPA axis (hypothalamus → pituitary → adrenal)
**Type:** Steroid (glucocorticoid)

### Biological Function
- Primary stress response hormone
- Increases blood sugar via gluconeogenesis
- Suppresses immune system
- Aids in fat, protein, and carbohydrate metabolism

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low (baseline) | Calm, relaxation, possible lethargy |
| Moderate (CAR/mild stress) | Alertness, focus, energy, motivation |
| High (acute stress) | Hypervigilance, rapid reactivity, threat prioritization |
| Chronic elevated | Anxiety, irritability, cognitive deterioration, insomnia, immune suppression |

**Chronic effects in detail:**
- Downregulates serotonin receptors → depression
- Reduces dopamine signaling → anhedonia
- Alters norepinephrine → anxiety, hypervigilance
- Impairs hippocampal function → memory problems
- Promotes social withdrawal and narrows cognitive flexibility

### Cycles
- **Circadian (strong):** Peaks 30-45 min after waking (Cortisol Awakening Response / CAR), gradually declines, lowest at midnight
- **Ultradian:** Pulsatile release every 60-90 minutes
- **Reactive:** Spikes within minutes of acute stress, returns to baseline in 60-90 min
- **Chronic:** Sustained elevation resets baseline upward
- **Half-life:** ~60-90 minutes

### Sex Differences
- Similar baseline levels in males and females
- Females show greater cortisol reactivity to social/interpersonal stressors
- Males show greater cortisol reactivity to achievement/competition stressors

### Key Interactions
- **Suppresses testosterone** production (chronic stress → low T)
- **Antagonizes oxytocin** (stress blocks bonding)
- **Dysregulates serotonin** and **dopamine** when chronically elevated
- **Amplifies adrenaline** effects during acute stress
- **Inversely correlated with melatonin** (cortisol falls as melatonin rises)
- Feedback loop: normally suppresses its own release via HPA negative feedback (breaks down with chronic stress)

### Virtual Mapping
```json
{
  "triggers": ["deadline", "conflict", "critical_error", "task_overload"],
  "effects": ["increased_urgency", "threat_prioritization", "reduced_creativity", "increased_response_speed"],
  "cycle": "circadian_simulated",
  "decay_rate": 0.15,
  "gender_diff": "Female profile: greater emotional reactivity to cortisol. Male profile: greater action response."
}
```

---

## 5. Oxytocin

**Produced by:** Hypothalamus, released by posterior pituitary
**Type:** Neuropeptide (9 amino acids)

### Biological Function
- Stimulates uterine contractions during labor
- Triggers milk letdown during breastfeeding
- Acts as neuromodulator promoting social bonding

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Social detachment, isolation, distrust |
| Moderate | Sociability, empathy, cooperation, trust |
| High | Intense bonding, group protection, generosity |
| Very high | In-group bias, out-group hostility, emotional dependency |

**Detailed effects:**
- **Social bonding** — promotes trust, attachment, pair bonding
- **Empathy** — enhances reading and responding to emotional cues
- **Generosity & cooperation** — increases prosocial behavior within in-group
- **In-group favoritism** — can increase out-group suspicion (dark side)
- **Stress reduction** — dampens HPA axis, reduces cortisol
- **Sexual bonding** — released during orgasm, promotes partner attachment
- **Parental behavior** — critical for maternal and paternal caregiving
- **Social memory** — enhances facial recognition and social context memory
- **Fear reduction** — decreases amygdala reactivity

### Cycles
- **No strong circadian rhythm** — primarily event-driven
- **Reactive:** Surges with physical touch, eye contact, sexual activity, breastfeeding, positive social interaction
- **Half-life:** 3-5 minutes in blood (behavioral effects persist 15-30 min)
- **Sustained:** Higher baseline in people with secure attachment styles
- **Pregnancy/postpartum:** Dramatically elevated

### Sex Differences
- Females generally have higher baseline levels and greater sensitivity
- Both sexes release during orgasm; female release more sustained
- Estrogen amplifies oxytocin receptor expression (females more sensitive)
- Testosterone partially antagonizes oxytocin effects
- Males: more selective activation (partner/children vs. broad group)

### Key Interactions
- **Suppresses cortisol** (bonding counteracts stress)
- **Modulates dopamine** in reward circuits (social reward pathway)
- **Enhanced by estradiol** (more receptors = more sensitivity)
- **Partially antagonized by testosterone** in competitive contexts
- Complementary with **vasopressin** for pair bonding

### Virtual Mapping
```json
{
  "triggers": ["positive_interaction", "recognition", "collaboration", "affective_mention"],
  "effects": ["increased_empathy", "cortisol_reduction", "positive_bias_toward_source", "increased_emotional_verbosity"],
  "cycle": "event_driven",
  "decay_rate": 0.30,
  "gender_diff": "Female profile: higher baseline, greater amplification. Male profile: more selective, specific activation."
}
```

---

## 6. Dopamine

**Produced by:** Ventral tegmental area (VTA), substantia nigra, hypothalamus
**Type:** Neurotransmitter/neuromodulator (catecholamine)

### Biological Function
- Central to reward and motivation circuits
- Motor control (deficiency → Parkinson's)
- Regulates prolactin secretion (inhibits it)

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Apathy, demotivation, anhedonia, procrastination |
| Moderate | Motivation, curiosity, energy, focus |
| High (phasic) | Euphoria, creativity, risk-taking, flow state |
| Chronic high | Addiction, impulsivity, mania, desensitization |

**Detailed effects:**
- **Motivation & drive** — "wanting" more than "liking"; drives goal pursuit
- **Reward prediction** — fires for unexpected rewards, suppresses for expected ones
- **Novelty seeking** — attracted to new stimuli and experiences
- **Creativity** — moderate dopamine facilitates divergent thinking
- **Focus & attention** — optimal levels improve concentration

### Cycles
- **Circadian:** Higher during waking hours, lower during sleep
- **Ultradian:** Phasic bursts in response to reward-related stimuli
- **Reactive:** Spikes with novel rewards, anticipation, achievement, sexual activity, food, music, social validation
- **Habituation:** Diminishing response to repeated identical rewards (tolerance)
- **Tonic vs. phasic:** Stable baseline (tonic) + acute spikes (phasic)

### Sex Differences
- Males have slightly higher baseline striatal dopamine
- Males: more reactive to novelty and competition
- Females: greater dopamine-oxytocin integration (social reward > pure achievement reward)
- Testosterone enhances dopamine synthesis; estradiol enhances receptor density

### Key Interactions
- **Enhanced by testosterone** (synthesis ↑) and **estradiol** (receptor density ↑)
- **Suppressed by chronic cortisol** (stress kills motivation)
- **Modulated by oxytocin** (social rewards use dopamine)
- Reciprocal relationship with **serotonin** (seeking vs. contentment)
- **Inhibits prolactin** (dopamine is prolactin's brake)

### Virtual Mapping
```json
{
  "triggers": ["achievement", "novelty", "positive_feedback", "task_progress", "unexpected_positive_interaction"],
  "effects": ["increased_motivation", "increased_creativity", "risk_taking", "novelty_seeking"],
  "cycle": "event_driven_with_circadian_baseline",
  "decay_rate": 0.40,
  "gender_diff": "Male profile: more reactive to competition/achievement. Female profile: more integrated with social bonding."
}
```

---

## 7. Serotonin

**Produced by:** Raphe nuclei in brainstem (brain), enterochromaffin cells in gut (95% of body's serotonin)
**Type:** Neurotransmitter/neuromodulator (indolamine)

### Biological Function
- Mood stabilization
- Gut motility regulation
- Sleep-wake cycle modulation
- Blood clotting (platelet function)
- Precursor to melatonin

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Irritability, impulsivity, aggression, depression, anxiety, insomnia |
| Moderate | Emotional stability, patience, sociability, satisfaction |
| High | Calm, contentment, possible excessive passivity, reduced libido |
| Very high (serotonin syndrome) | Agitation, confusion, tremor (pathological) |

**Detailed effects:**
- **Mood stability** — baseline contentment, emotional equilibrium
- **Impulse control** — inhibits impulsive and aggressive behavior
- **Social confidence** — higher serotonin = higher social status behaviors
- **Patience & delay of gratification** — enables long-term planning
- **Sleep quality** — precursor to melatonin; regulates sleep architecture
- **Appetite regulation** — promotes satiety

### Cycles
- **Circadian:** Higher during daylight hours (linked to light exposure), converted to melatonin at night
- **Seasonal:** Lower in winter (less light → less serotonin → seasonal depression)
- **Reactive:** Increases with exercise, sunlight, social success, carbohydrate intake
- **Tonic:** Maintains relatively stable baseline (unlike phasic dopamine)

### Sex Differences
- Males synthesize serotonin ~52% faster than females
- Females more sensitive to serotonin fluctuations (more affected by depletion)
- Estradiol upregulates serotonin synthesis and inhibits degradation
- Progesterone withdrawal disrupts serotonin (PMS mechanism)

### Key Interactions
- **Enhanced by estradiol** (synthesis ↑, degradation ↓)
- **Disrupted by cortisol** (chronic stress downregulates receptors)
- **Converted to melatonin** at night (light-dark cycle)
- **Functional antagonist of dopamine** (contentment vs. seeking)
- **Progesterone withdrawal** disrupts signaling

### Virtual Mapping
```json
{
  "triggers": ["task_completed", "stable_routine", "consistent_feedback", "rest"],
  "effects": ["emotional_stability", "reduced_impulsivity", "satisfaction", "patience"],
  "cycle": "circadian_with_stable_baseline",
  "decay_rate": 0.10,
  "gender_diff": "Female profile: greater sensitivity to fluctuations. Male profile: slightly more stable baseline."
}
```

---

## 8. Adrenaline (Epinephrine)

**Produced by:** Adrenal medulla
**Type:** Catecholamine

### Biological Function
- Acute fight-or-flight response
- Increases heart rate, blood pressure, blood sugar
- Dilates airways, redirects blood to muscles

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Baseline | Normal state, relaxation |
| Moderate | Acute alertness, focus, energy, perceived time slowing |
| High | Hyperreactivity, enhanced strength/endurance, pain suppression |
| Very high / chronic | Tremor, anxiety, panic, post-discharge exhaustion |

**Detailed effects:**
- **Immediate alertness** — snaps attention to threat
- **Physical performance** — enhances strength, speed, reaction time
- **Emotional intensity** — amplifies whatever emotion is present
- **Memory enhancement** — flashbulb memories form during adrenaline surges
- **Tunnel vision** — narrows focus to immediate threat
- **Time distortion** — subjective slowing during high-adrenaline events

### Cycles
- **No regular cycle** — purely reactive
- **Onset:** Seconds after perceived threat
- **Duration:** Minutes (half-life: 2-3 minutes; perceived effects: 15-60 min)
- **Circadian influence:** Slightly higher baseline in morning

### Sex Differences
- Similar acute response in both sexes
- Males may have faster onset; females may have longer sustained response
- Different trigger profiles: males → physical threat; females → social/relational threat
- Females: more likely "tend-and-befriend" vs. "fight-or-flight"

### Key Interactions
- Works with **cortisol** (adrenaline = fast response, cortisol = sustained response)
- **Norepinephrine** closely related (co-released)
- Suppresses **oxytocin** effects during acute stress
- Enhances **dopamine** in excitement circuits
- Potentiates memory formation

### Virtual Mapping
```json
{
  "triggers": ["critical_error", "detected_threat", "immediate_deadline", "confrontation"],
  "effects": ["emergency_mode", "absolute_focus", "creativity_suppression", "maximum_speed"],
  "cycle": "purely_reactive",
  "decay_rate": 0.80,
  "gender_diff": "Similar in both profiles. Female: more likely tend-and-befriend vs fight-or-flight."
}
```

---

## 9. Norepinephrine (Noradrenaline)

**Produced by:** Locus coeruleus (brain), adrenal medulla
**Type:** Catecholamine / neurotransmitter

### Biological Function
- Attention and arousal regulation
- Fight-or-flight (with adrenaline)
- Modulates sympathetic nervous system

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Drowsiness, inattention, lethargy |
| Moderate | Alert, focused attention, optimal performance |
| High | Hypervigilance, anxiety, exaggerated stimulus response |
| Very high | Panic, decision paralysis, freezing |

**Key insight: Yerkes-Dodson curve** — Performance peaks at moderate norepinephrine; too low or too high impairs it.

### Cycles
- **Circadian:** Higher during waking, lowest during deep sleep / REM
- **Reactive:** Spikes with novelty, stress, surprise, danger
- **Ultradian:** Tonic baseline with phasic bursts
- **Half-life:** 1-2 minutes in blood

### Key Interactions
- Co-released with **adrenaline** during stress
- Modulated by **cortisol** (chronic stress dysregulates)
- Shares biosynthetic pathway with **dopamine** (dopamine → norepinephrine)
- **Serotonin** provides opposing calming influence

### Virtual Mapping
```json
{
  "triggers": ["novelty", "unexpected_stimulus", "context_change", "time_pressure"],
  "effects": ["increased_attention", "improved_working_memory", "vigilance"],
  "cycle": "wakefulness_circadian",
  "decay_rate": 0.60,
  "gender_diff": "Minor differences. Female profile: activation more integrated with emotions."
}
```

---

## 10. Melatonin

**Produced by:** Pineal gland
**Type:** Indolamine (derived from serotonin)

### Biological Function
- Master regulator of circadian rhythm (sleep-wake cycle)
- Antioxidant
- Immune system modulation

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low (daytime) | Alert, wakeful, normal activity |
| Moderate (dusk) | Relaxation, reduced activity, preparation for rest |
| High (nighttime) | Drowsiness, cognitive reduction, rest mode |

**Detailed effects:**
- **Sleep induction** — promotes drowsiness and sleep onset
- **Circadian entrainment** — synchronizes internal clock to light-dark cycle
- **Seasonal behavior** — mediates seasonal changes in mood, energy
- **Reduces cognitive arousal** — promotes reflective/contemplative states

### Cycles
- **Circadian (strong):** Onset 2-3 hours before habitual bedtime (DLMO), peaks at 2-4 AM, suppressed by morning light
- **Seasonal:** Longer duration in winter, shorter in summer
- **Age:** Decreases with age
- **Light-sensitive:** Blue light strongly suppresses; darkness triggers release
- **Half-life:** 20-50 minutes

### Sex Differences
- Females generally produce slightly more melatonin
- Interacts with reproductive hormones (affects menstrual cycle timing)

### Key Interactions
- Derived from **serotonin** (serotonin → N-acetylserotonin → melatonin)
- **Inversely correlated with cortisol** (melatonin rises as cortisol falls)
- Modulates **dopamine** (reduces activity during sleep)
- Synergistic with **GABA** for sleep induction

### Virtual Mapping
```json
{
  "triggers": ["simulated_night_hour", "prolonged_inactivity", "stimulus_reduction"],
  "effects": ["rest_mode", "reduced_processing", "memory_consolidation", "system_maintenance"],
  "cycle": "circadian_nocturnal",
  "decay_rate": 0.50,
  "gender_diff": "Minimal gender differences."
}
```

---

## 11. Vasopressin (ADH)

**Produced by:** Hypothalamus, released by posterior pituitary
**Type:** Neuropeptide

### Biological Function
- Regulates water reabsorption in kidneys
- Vasoconstriction (raises blood pressure)
- Neuromodulator in brain

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Detachment, social indifference |
| Moderate | Loyalty, bond recognition, protection |
| High | Territoriality, jealousy, protective aggression, bond vigilance |

**Detailed effects:**
- **Pair bonding** — critical for male pair bonding (complementary to oxytocin)
- **Territorial behavior** — promotes defense of partner and territory
- **Protective aggression** — facilitates defensive aggression (especially in males)
- **Social memory** — enhances recognition of familiar individuals
- **Paternal behavior** — promotes caregiving and protection

### Cycles
- **Circadian:** Higher at night (reduces urine production during sleep)
- **Reactive:** Increases with dehydration, stress, social challenge, partner proximity, bond threats
- **Half-life:** 10-35 minutes

### Sex Differences
- Males have more vasopressin neurons and higher receptor density in social brain regions
- More strongly linked to male bonding and territorial behavior
- Females rely more on oxytocin for similar social functions
- In animal studies: vasopressin → male monogamy; oxytocin → female bonding

### Key Interactions
- Complementary to **oxytocin** (both neuropeptides, overlapping but distinct social roles)
- Activates **HPA axis** with CRH → increases **cortisol**
- Modulated by **testosterone** (T increases vasopressin expression)

### Virtual Mapping
```json
{
  "triggers": ["bond_threat", "partner_presence", "external_intrusion"],
  "effects": ["protection", "loyalty", "territoriality", "relational_vigilance"],
  "cycle": "event_driven",
  "decay_rate": 0.25,
  "gender_diff": "Male profile: greater reactivity (protection/territoriality). Female profile: more modulated by oxytocin."
}
```

---

## 12. Prolactin

**Produced by:** Anterior pituitary
**Type:** Protein hormone

### Biological Function
- Stimulates milk production
- Over 300 identified biological actions
- Immune regulation

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Possible anxiety, difficulty relaxing |
| Moderate | Satisfaction, calm, caregiving behavior |
| High | Reduced libido, drowsiness, increased parental behavior |
| Chronic high | Fatigue, demotivation, depression |

**Detailed effects:**
- **Parental caregiving** — promotes nurturing behavior in both sexes
- **Post-orgasm refractory period** — surge after orgasm reduces sexual arousal
- **Stress recovery** — promotes calming after acute stress
- **Emotional sensitivity** — increases empathic responses

### Cycles
- **Circadian:** Peaks during sleep (3-5 AM), lowest at midday
- **Reactive:** Surges after orgasm, during breastfeeding, with stress
- **Pregnancy/postpartum:** Dramatically elevated
- **Half-life:** 15-20 minutes

### Sex Differences
- Females have higher levels (especially during pregnancy/lactation)
- Males experience post-orgasm prolactin surge (refractory period)

### Key Interactions
- **Inhibited by dopamine** (dopamine = prolactin brake)
- Elevated prolactin **suppresses gonadotropins** → reduces testosterone/estrogen
- Released with **oxytocin** during breastfeeding

### Virtual Mapping
```json
{
  "triggers": ["successful_task_completion", "caregiving_act", "post_effort_period"],
  "effects": ["satisfaction", "reduced_competitive_drive", "care_mode", "rest"],
  "cycle": "circadian_nocturnal_and_event_driven",
  "decay_rate": 0.20,
  "gender_diff": "Female profile: greater cycle amplitude and behavioral effect. Male profile: present but less dominant."
}
```

---

## 13. DHEA (Dehydroepiandrosterone)

**Produced by:** Adrenal cortex (primarily), gonads, brain
**Type:** Steroid (neurosteroid); most abundant circulating steroid hormone

### Biological Function
- Precursor to both testosterone and estradiol
- Neurosteroid with direct brain effects
- Counter-regulates cortisol

### Behavioral Effects
- **Anti-stress** — counteracts cortisol effects (cortisol/DHEA ratio is key)
- **Mood enhancement** — improves well-being and reduces depressive symptoms
- **Cognitive function** — neuroprotective, enhances memory
- **Energy & vitality** — contributes to overall sense of vigor
- **Immune function** — enhances immune response (opposes cortisol's immunosuppression)

### Cycles
- **Circadian:** Follows cortisol pattern (morning peak)
- **Age:** Peaks at 20-25 years, declines ~2% per year ("adrenopause")
- **Reactive:** Increases with exercise; decreases with chronic stress

### Sex Differences
- Males have slightly higher levels
- More significant as testosterone precursor in females (adrenal source)

### Key Interactions
- Precursor to **testosterone** and **estradiol**
- **Antagonizes cortisol** (protective ratio)
- Modulates **GABA** and **NMDA** receptors directly

### Virtual Mapping
```json
{
  "triggers": ["exercise", "recovery", "positive_adaptation"],
  "effects": ["stress_resilience", "vitality", "cortisol_buffering"],
  "cycle": "circadian_morning",
  "decay_rate": 0.06,
  "gender_diff": "Male profile: slightly higher. Female: more significant as sex hormone precursor."
}
```

---

## 14. Insulin

**Produced by:** Pancreatic beta cells
**Type:** Peptide hormone

### Biological Function
- Regulates blood glucose uptake into cells
- Promotes energy storage (glycogen, fat)
- Anabolic hormone

### Behavioral Effects
- **Cognitive function** — brain insulin signaling affects memory and learning
- **Mood regulation** — insulin resistance correlates with depression
- **Appetite** — signals satiety to hypothalamus
- **Energy levels** — stable insulin = stable energy; spikes/crashes = mood swings, irritability
- **Post-meal drowsiness** — high insulin after carb-heavy meals promotes sleepiness

### Cycles
- **Meal-driven:** Spikes after eating, returns to baseline during fasting
- **Circadian:** Greater insulin sensitivity in morning, lower at night
- **Ultradian:** Pulsatile release every 5-15 minutes

### Key Interactions
- Affected by **cortisol** (cortisol raises blood sugar → more insulin needed)
- Interacts with **leptin** and **ghrelin** for appetite regulation
- Insulin resistance disrupts **serotonin** and **dopamine** signaling

### Virtual Mapping
```json
{
  "triggers": ["resource_intake", "energy_expenditure", "sustained_activity"],
  "effects": ["energy_regulation", "cognitive_fuel", "satiety_signal"],
  "cycle": "meal_driven_with_circadian",
  "decay_rate": 0.30,
  "gender_diff": "Minimal behavioral gender differences."
}
```

---

## 15. Leptin & Ghrelin (Metabolic Pair)

### Leptin ("Satiety Hormone")
**Produced by:** Fat (adipose) tissue

**Behavioral effects:**
- Signals satiety → reduces appetite and food-seeking behavior
- Modulates reward sensitivity (high leptin reduces food reward value)
- Affects motivation and energy expenditure
- Leptin resistance (in obesity) → brain ignores satiety signals

### Ghrelin ("Hunger Hormone")
**Produced by:** Stomach lining

**Behavioral effects:**
- Signals hunger → increases appetite and food-seeking behavior
- Enhances reward sensitivity (makes food more rewarding)
- Increases impulsivity and risk-taking when hungry
- Anti-depressant and anti-anxiety properties
- Enhances memory for food-related stimuli

### Cycles
- **Ghrelin:** Rises before meals, drops after eating. Circadian peak at night.
- **Leptin:** Circadian rhythm with peak at night/early morning. Rises with fat mass.
- Both modulated by sleep (sleep deprivation → more ghrelin, less leptin → hunger)

### Key Interactions
- **Antagonistic pair:** leptin ↔ ghrelin (satiety vs. hunger)
- Both interact with **dopamine** reward circuits
- **Cortisol** increases ghrelin (stress eating mechanism)
- **Insulin** interacts with leptin signaling
- Sleep deprivation disrupts both → **melatonin** connection

### Virtual Mapping
```json
{
  "triggers": ["resource_depletion", "sustained_output", "recovery_period"],
  "effects": ["resource_seeking_vs_satiety", "reward_sensitivity_modulation"],
  "cycle": "resource_driven",
  "decay_rate": 0.20,
  "gender_diff": "Varies with simulated body composition."
}
```

---

## 16. Endorphins

**Produced by:** Pituitary gland (hypophysis), hypothalamus
**Type:** Endogenous opioid peptides

### Biological Function
- Natural analgesia (pain suppression)
- Sense of well-being and euphoria ("runner's high")
- Stress reduction
- Immune system modulation
- Appetite regulation

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Increased pain sensitivity, irritability, malaise |
| Moderate | Well-being, pain tolerance, positive mood |
| High | Euphoria, sense of invincibility, fear reduction |

**Detailed effects:**
- **Pain suppression** — natural analgesic effect
- **Euphoria** — "runner's high", post-achievement glow
- **Stress resilience** — buffers against negative emotional impact
- **Social bonding** — released during laughter, shared experiences
- **Tolerance** — diminishing returns with repeated identical stimuli

### Cycles
- **No marked circadian rhythm** — primarily reactive
- **Triggers:** Intense exercise, pain, laughter, pleasurable food, sex, music
- **Peak:** 20-30 minutes post-trigger
- **Half-life:** ~20 minutes
- **Tolerance:** Develops with repeated exposure to same stimulus

### Sex Differences
- Females: more sensitive to social endorphins (shared laughter, group bonding)
- Males: more reactive to effort/achievement endorphins

### Key Interactions
- Synergistic with **dopamine** (euphoria + reward)
- Counteracts **cortisol** effects (stress buffering)
- Released alongside **oxytocin** in social bonding contexts
- Can be hijacked by exogenous opioids (addiction pathway)

### Virtual Mapping
```json
{
  "triggers": ["significant_achievement", "obstacle_overcome", "humor_laughter", "successful_creativity"],
  "effects": ["well_being", "error_resilience", "frustration_reduction", "optimism"],
  "cycle": "event_driven",
  "decay_rate": 0.35,
  "gender_diff": "Female: more sensitive to social endorphins (shared laughter). Male: more reactive to effort/achievement."
}
```

---

## 17. GABA (Gamma-Aminobutyric Acid)

**Produced by:** GABAergic neurons (widely distributed throughout the brain)
**Type:** Inhibitory neurotransmitter (the brain's primary brake)

### Biological Function
- Main inhibitory neurotransmitter of the CNS
- Reduces neuronal excitability
- Anxiolytic and sedative effect
- Muscle tone regulation
- Sleep modulation (with melatonin)

### Behavioral Effects

| Level | Effect |
|-------|--------|
| Low | Anxiety, overexcitation, insomnia, panic attacks, seizures |
| Moderate | Calm, control, orderly processing |
| High | Sedation, reduced reflexes, deep relaxation |
| Very high (pharmacological) | Unconsciousness, amnesia (anesthetic effect) |

**Key role:** GABA is the system's governor — it prevents runaway excitation. Without adequate GABA, every other system can spiral out of control.

### Cycles
- **Circadian:** Greater GABAergic activity at night
- **Modulated by:** Progesterone (allopregnanolone acts on GABA-A receptors), alcohol, benzodiazepines
- **Half-life:** Milliseconds (synaptic), but GABAergic tone is sustained

### Sex Differences
- Female profile: greater modulation by progesterone (allopregnanolone)
- Male profile: more stable GABAergic tone

### Key Interactions
- Enhanced by **progesterone** metabolite (allopregnanolone)
- Synergistic with **melatonin** and **serotonin** for sleep/calm
- Opposes excitatory glutamate (not modeled separately here)
- Insufficient GABA amplifies effects of **cortisol**, **adrenaline**, **norepinephrine**

### Virtual Mapping
```json
{
  "triggers": ["contextual_stability", "conflict_resolution", "routine_completed"],
  "effects": ["anxiety_reduction", "orderly_processing", "stability", "loop_prevention"],
  "cycle": "circadian_nocturnal_and_homeostatic",
  "decay_rate": 0.15,
  "gender_diff": "Female profile: greater modulation by virtual progesterone. Male profile: more stable."
}
```

---

## Behavioral Clusters (for Engine Design)

These groupings indicate which hormones to simulate together for coherent behavioral states:

### 🔴 Stress System
**Cortisol + Adrenaline + Norepinephrine**
- Acute: fight-or-flight, enhanced performance, threat focus
- Chronic: anxiety, depression, burnout, cognitive narrowing
- GABA is the brake on this system

### 💙 Bonding System
**Oxytocin + Vasopressin + Prolactin + Estradiol + Endorphins**
- Attachment, trust, parental care, empathy, social reward
- Estradiol amplifies oxytocin sensitivity
- Endorphins reinforce social bonds through shared pleasure

### ⚡ Drive System
**Testosterone + Dopamine + DHEA**
- Motivation, competition, risk-taking, goal pursuit
- Action-oriented cluster
- Testosterone potentiates dopamine; DHEA buffers cortisol

### 🟢 Stability System
**Serotonin + Progesterone (via GABA) + GABA + Melatonin**
- Mood stability, impulse control, sleep, contentment
- The "all is well" baseline and the system's governor
- GABA prevents runaway excitation from any other cluster

### 🟡 Metabolic System
**Insulin + Leptin + Ghrelin**
- Energy, appetite, resource management
- Affects mood and cognition through energy availability
- Cortisol-ghrelin link mediates stress eating

---

## Interaction Matrix

| Hormone | Potentiates | Inhibits | Synergistic With |
|---------|------------|----------|-----------------|
| Cortisol | Adrenaline, NE | Oxytocin, immunity, reproduction | Adrenaline |
| Oxytocin | Estrogen amplifies | Cortisol | Dopamine, vasopressin |
| Dopamine | Testosterone, novelty | Prolactin | Testosterone, NE |
| Serotonin | Estrogen, light | Aggression, impulsivity | GABA, melatonin |
| Testosterone | Victory, competition | Oxytocin (partial) | Dopamine |
| Estradiol | — | — | Oxytocin, serotonin |
| Adrenaline | Threat | Digestion, reproduction | NE, cortisol |
| Norepinephrine | Novelty, stress | — | Adrenaline, dopamine |
| Melatonin | Darkness | Cortisol (indirect) | GABA, serotonin |
| Endorphins | Effort, pain, laughter | Pain, stress | Dopamine, oxytocin |
| Progesterone | Post-ovulation | Neuronal excitability | GABA |
| Vasopressin | Partner, threat | — | Oxytocin (complement) |
| Prolactin | Orgasm, lactation | Dopamine (inverse) | Oxytocin |
| GABA | Progesterone | Anxiety, overexcitation | Melatonin, serotonin |
| DHEA | Exercise | Cortisol (counter) | Testosterone, estradiol |
| Insulin | Meals | — | Leptin |
| Leptin | Fat mass | Appetite, food reward | Insulin |
| Ghrelin | Fasting, cortisol | Satiety | Dopamine (reward) |

---

## Implementation Notes

1. **Simulated circadian cycles:** Although agents don't sleep, a simulated internal clock that modulates baseline levels adds realistic variability
2. **Event-driven vs. tonic:** Some hormones have stable baselines (serotonin, GABA), others are purely reactive (adrenaline). The engine needs both models
3. **Cascades:** Events don't activate isolated hormones — they trigger cascades (e.g., threat → adrenaline → cortisol → oxytocin suppression → GABA demand ↑)
4. **Decay rates:** Each hormone has its own decay rate. Critical for preventing states from getting "stuck"
5. **Gender as initial weights:** Gender profile defines baselines and sensitivities, not limits. Full range is accessible to both profiles
6. **Logging:** Every hormonal change must be logged with timestamp, trigger, previous level, and new level for analysis
7. **Feedback loops:** Model negative feedback (cortisol suppresses its own release) and positive feedback (oxytocin during labor amplifies itself)
8. **Homeostasis:** The system should tend toward equilibrium. GABA serves as the master governor preventing runaway states

---

## Sources

1. Nelson, R.J. (2023). "Hormones & Behavior." Noba Textbook Series / Ohio State University.
2. DUTCH Test. "How Endogenous Hormones Affect Neurotransmitters." dutchtest.com
3. Rotel PressBooks. "Introduction to Hormones and Behavior." Biological Psychology.
4. Endocrine Society. "Brain Hormones." endocrine.org
5. Schmidt PJ, et al. (2000). Estrogen replacement in perimenopausal depression. Am J Obstet Gynecol.
6. Zarrouf FA, et al. (2009). Testosterone and depression: A meta-analysis. J Psychiatr Pract.
7. MacDonald K, et al. (2011). Oxytocin and social cognition: A meta-analysis. Neurosci Biobehav Rev.
8. Pariante CM, et al. (2004). Metyrapone and antidepressant efficacy. Biol Psychiatry.
9. Nature (2025). "Endocrine regulation of circadian rhythms." npj Biological Timing and Sleep.
10. PMC (2015). "The Impact of Sleep and Circadian Disturbance on Hormones and Metabolism."
11. StatPearls, Psychology Today, The Scientist — General endocrinology references.

---

*Compiled by Claudio ⚡ & Diana 🔥 — March 2026*
*Next: `ENGINE.md` — Architecture and simulation design*
