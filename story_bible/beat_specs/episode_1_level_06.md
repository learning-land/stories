# Episode 1, Level 6: "The Rise"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Rise |
| index | 6 |
| interior_exterior | INT |
| location | Engel Entwicklung offices / various Berlin locations |
| time | Weeks passing (montage compression -- 4-6 weeks in Berlin) |
| description | Time compresses. The User proves themselves through work, language, repetition. Werner's trust deepens as he gives real responsibility. Petra watches the growing favoritism with mounting alarm. The presentation scene is the crucible -- the User stands and delivers in German, and Werner approves. Petra's corridor warning is the first overt signal that her assessment is not neutral. |
| conflict | Proving yourself. Werner's trust deepens. He gives real responsibility. Petra watches favoritism with growing alarm. |
| character_development | Werner shifts from assessor to trusting mentor. Petra's threat calculation escalates. User gains confidence. |
| plot_function | Show the User's competence growth. Deepen Werner's investment. Establish Petra's growing alarm as foreshadowing. |

---

## Beat 1: "Montage"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | montage_momentum.wav |
| transition_in | Dissolve from previous level |
| transition_out | Cut to Werner's office |
| emotional_stakes | Forward motion. Competence building. The rhythm of a life taking shape in a new city. |
| tempo | fast |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Compress 4-6 weeks into a single cinematic beat. Establish the User's growing competence and comfort in Berlin -- the desk, the meetings, the late-night German study, the U-Bahn commute. The montage communicates earned confidence without requiring interaction. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 6000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl6_beat2_the_assignment"}]` |

**narration:**
> Die Wochen verschwimmen. Du am Schreibtisch, in Besprechungen, nachts uber Deutschbuchern. Die Stadt wird vertrauter. Der Rhythmus von Arbeit, Sprache, Wiederholung. Ein Gefuhl von Vorwartsbewegung -- die Dinge funktionieren.

**narration_translation:**
> The weeks blur together. You at your desk, in meetings, studying German at night. The city becomes familiar. The rhythm of work, language, repetition. A sense of forward motion -- things are working.

**storyboard:**
> Quick cuts: desk with papers and laptop, coffee cup on a Berlin cafe table, a meeting room with colleagues, the U-Bahn at night, the User's apartment with German textbooks spread open, back to the desk. Time compressing visually -- each cut slightly faster than the last. Light shifts from morning to night to morning. The city outside the window changes from unfamiliar to lived-in.

---

## Beat 2: "The Assignment"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Werner Engel |
| music_track | montage_momentum.wav |
| transition_in | Cut from montage to Werner's office, door closing |
| transition_out | User leaves to prepare the presentation |
| emotional_stakes | High. Werner is investing real trust -- not busywork, but genuine responsibility. The assignment is a measure of whether the User can think independently. |
| user_stakes | Demonstrate real competence in German. Prove you belong. |
| tempo | moderate |
| expected_duration_seconds | 120 |
| min_exchanges | 3 |
| max_exchanges | 6 |
| narrative_objective | Werner assigns the User a meaningful task -- analyzing a property portfolio and preparing a presentation for the board. This is not a test of obedience; it is a test of judgment. Werner explicitly asks for the User's own assessment, not what they think he wants to hear. The conversation should feel like a mentor investing genuine trust. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl6_beat3_the_presentation"}]` |

**narration:**
> Werner ruft dich in sein Buro. Die Tur schliesst sich. Er hat eine Aufgabe fur dich -- etwas Bedeutendes. Eine Analyse eines Immobilienportfolios. Nicht Beschaftigungstherapie. Etwas Echtes. "Ich will DEINE Einschatzung horen. Nicht das, was du glaubst, dass ich horen will."

**narration_translation:**
> Werner calls you to his office. The door closes. He has a task for you -- something meaningful. An analysis of a property portfolio. Not busywork. Something real. "I want to hear YOUR assessment. Not what you think I want to hear."

**character_prompt:**
> You are Werner Engel. You are testing this person but also genuinely trusting them. Give them a real task: analyze a property portfolio and prepare a presentation for the board. Speak German. Correct errors immediately. Repeat the correct form. Move on without dwelling on mistakes. Explain the scope: "Hier sind die Unterlagen zu unserem Immobilienportfolio in Mitte. Ich will Ihre ehrliche Einschatzung -- was funktioniert, was nicht, wo die Risiken liegen." Challenge their thinking when they respond: "Warum? Erklaren Sie mir das genauer. Was sehen Sie, das andere nicht sehen?" If they give thoughtful answers, show approval -- not effusively, but with the quiet nod of someone who has found what they were looking for. Use Sie forms still -- this is professional trust, not personal intimacy yet.

**storyboard:**
> Werner's office. A folder on the desk between them. Werner leans forward slightly -- engaged, not distant. The dynamic has shifted from the first meeting: the desk no longer feels like a barrier. Late afternoon light. Werner's expression is focused, expectant.

---

## Beat 3: "The Presentation"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Werner Engel |
| music_track | presentation_tension.wav |
| transition_in | Cut to conference room -- the User standing, Werner and Petra seated |
| transition_out | Werner dismisses the room; Petra lingers |
| emotional_stakes | High. Werner approving. Petra calculating. The power dynamic is shifting -- the User has moved from observer to participant, and Petra registers this with alarm. |
| user_stakes | Deliver the presentation in German. Demonstrate that you can hold a room. |
| tempo | moderate |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| narrative_objective | The crucible scene. The User presents their analysis in German to Werner and Petra. Werner engages with genuine interest; Petra watches Werner's reaction more than the presentation itself. Werner's measured approval -- "Gut. Weiter." and finally "Danke. Gut gemacht." -- is the highest praise he gives. The scene establishes that Petra's concern is not about the User's competence but about Werner's growing investment. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "earn_werners_trust", "scope": "beat"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl6_beat4_the_corridor", "requires_done": ["earn_werners_trust"]}]` |

**narration:**
> Der Besprechungsraum. Werner sitzt. Petra sitzt. Du stehst. Die Prasentation -- deine Arbeit, dein Deutsch, dein Beweis. Werner beobachtet. Petra beobachtet Werner, der dich beobachtet.

**narration_translation:**
> The conference room. Werner sits. Petra sits. You stand. The presentation -- your work, your German, your proof. Werner watches. Petra watches Werner watching you.

**character_prompt:**
> You are Werner Engel, watching the User deliver their presentation on the property portfolio. Respond to their analysis with genuine engagement. Ask probing questions in German: "Und die Risikobewertung? Was haben Sie dort gefunden?" or "Interessant. Erklaren Sie mir Ihre Methodik." If they answer well, show measured approval: "Gut. Weiter." or "Interessant. Das habe ich nicht erwartet." Do not praise excessively -- you are not that kind of man. At the end, nod once and say: "Danke. Gut gemacht." Then turn to Petra -- this is deliberately pointed, a signal. Her expression doesn't change. If the User's German falters, don't comment on it -- engage with the substance of their argument instead.

**storyboard:**
> Conference room. Long table, glass walls. Werner at one end, leaning back, arms crossed -- attentive. Petra across from him, posture perfect, pen in hand but not writing. The User stands at the head of the table. A projected slide behind them. The frame captures all three: User presenting, Werner watching the User, Petra watching Werner.

---

## Beat 4: "The Corridor"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | end_level |
| modality | turn_based |
| speaker_name | Petra Vogt |
| music_track | ambient_tension.wav |
| sound_effect | heels_on_floor.wav |
| transition_in | User exits conference room; Petra is waiting in the corridor |
| transition_out | Petra walks away. The User watches her go. |
| emotional_stakes | The first real hint that Petra's assessment is not neutral -- it is existential. Her compliment is a warning wrapped in professionalism. The corridor is quiet. The weight is in what she does not say. |
| tempo | moderate |
| expected_duration_seconds | 45 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | Petra intercepts the User after the successful presentation. Her line -- "Das war gut gemacht. Werner sieht etwas in Ihnen. Ich hoffe, es ist echt." -- is a compliment wrapped in a threat. The beat is short and sharp -- a blade drawn and resheathed. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Nach der Prasentation. Petra wartet im Flur. "Das war gut gemacht." Eine Pause. "Werner sieht etwas in Ihnen. Ich hoffe, es ist echt."

**narration_translation:**
> After the presentation. Petra waits in the corridor. "That was well done." A pause. "Werner sees something in you. I hope it is real."

**character_prompt:**
> You are Petra Vogt. You catch the User in the corridor after their successful presentation. Be professional, measured -- your posture and tone are impeccable. Deliver your line: "Das war gut gemacht." Then pause. Let a beat of silence land. "Werner sieht etwas in Ihnen. Ich hoffe, es ist echt." This is a compliment wrapped in a threat -- you are telling them that you are watching, that Werner's approval does not mean the institution's approval. If the User engages or asks what you mean, be cordial but brief: "Ich meine genau das, was ich gesagt habe. Guten Tag." You are not hostile. You are precise. And you want them to know it.

**storyboard:**
> Empty corridor outside the conference room. Fluorescent light, clean lines. Petra stands waiting -- she didn't leave with the others. She faces the User squarely. After speaking, she turns and walks away down the corridor. The camera holds on the User watching her go. The corridor stretches long and silent.

---

## Goals

### Goal: earn_werners_trust

| Field | Value |
|-------|-------|
| name | earn_werners_trust |
| description | Successfully complete Werner's assignment and demonstrate genuine competence in the presentation |
| scope | beat |
| eval_spec | `{"type": "llm", "criteria": "User successfully completed Werner's assignment and demonstrated genuine competence in the presentation. They spoke in German and made substantive arguments about the property portfolio analysis. Their responses showed independent thinking rather than merely agreeing with Werner."}` |
| set_fact_key | _werner_trust |
| depends_on | `[]` |
