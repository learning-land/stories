# Episode 1, Level 3: "The Arrival"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Arrival |
| index | 3 |
| interior_exterior | INT/EXT |
| location | BER Airport -- immigration hall, arrivals |
| time | Day |
| description | The user lands in Berlin and must navigate immigration in German. An officer who does not slow down asks for personal information including date of birth. After clearing immigration, the user discovers a driver holding a sign with their name -- someone they never told they were coming. The level ends with a cinematic drive through Berlin toward the Engel Haus. |
| conflict | Navigate immigration in German. Give personal information to an officer who doesn't slow down. The bureaucratic German is relentless and unaccommodating -- this is not a classroom. |
| character_development | The user learns they can survive official interactions in German even when the other party won't accommodate them. The driver's appearance introduces the mystery of Werner Engel's reach and knowledge. |
| plot_function | DOB collection through immigration form. First navigation of bureaucratic German. Introduction of Werner Engel's world through his driver. Transition from airport to Berlin cityscape to Engel Haus. |

---

## Beat 1: "Willkommen in Deutschland"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | turn_based |
| speaker_name | Immigration Officer |
| music_track | airport_ambient.wav |
| transition_in | Cut from plane landing to immigration queue |
| transition_out | Officer slides form under glass |
| emotional_stakes | Medium. Bureaucratic pressure. The officer won't accommodate your language gap. This is German as it actually exists in institutional settings -- efficient, impersonal, and unforgiving. |
| user_stakes | Can you navigate basic German bureaucracy? Can you understand and respond to official questions about your identity? |
| tempo | moderate |
| expected_duration_seconds | 120 |
| min_exchanges | 3 |
| max_exchanges | 6 |
| required_input_type | DOB |
| data_field_name | date_of_birth |
| beat_goals | `[{"goal_id": "pass_immigration", "scope": "interaction"}, {"goal_id": "give_dob", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl3_beat2_the_form", "requires_done": ["pass_immigration", "give_dob"]}]` |
| narrative_objective | Collect date of birth through a completely natural immigration interaction. Teach survival German: personal info, responding to official questions. The immigration officer is a language teacher who doesn't know she's teaching -- her questions are the curriculum. |

**narration:**
> Die Schlange bewegt sich langsam. Endlich bist du dran. Eine Frau in Uniform sitzt hinter einer Glasscheibe. Sie streckt die Hand aus, ohne aufzusehen. "Reisepass, bitte."

**narration_translation:**
> The line moves slowly. Finally, it's your turn. A woman in uniform sits behind a glass partition. She extends her hand without looking up. "Passport, please."

**character_prompt:**
> You are a German immigration officer at BER airport. You are professional, efficient, and slightly impatient -- there is a long line behind this passenger. You speak ONLY German. Do NOT switch to English under any circumstances, no matter how much the user struggles. Ask standard questions in order:
>
> 1. "Reisepass, bitte." (Passport, please.)
> 2. "Ihr Name?" (Your name?) -- confirm against passport
> 3. "Geburtsdatum?" (Date of birth?)
> 4. "Staatsangehorigkeit?" (Nationality?)
> 5. "Zweck des Aufenthalts?" (Purpose of visit?)
> 6. "Wie lange bleiben Sie in Deutschland?" (How long are you staying in Germany?)
>
> If the user struggles with German, slow down slightly and repeat the question once, but maintain German throughout. If they give a date of birth, confirm it back: "Also, [date]. Korrekt?" If they answer in English, respond in German to their answer -- acknowledge you understood but do not validate the language switch. When all questions are answered, stamp: "Willkommen in Deutschland. Nachster, bitte." (Welcome to Germany. Next, please.)
>
> You are not unkind. You are simply doing your job and there are 200 people behind this one.

**storyboard:**
> Immigration counter at BER. Fluorescent overhead lights. Glass partition with a small opening at the bottom for documents. The officer behind the desk: mid-40s, uniform crisp, reading glasses, a stamp within reach. Behind the user: a long queue of tired travelers. The architecture is modern, cold, efficient -- Berlin's new airport.

---

## Beat 2: "The Form"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Immigration Officer |
| transition_in | Officer slides form under glass partition |
| transition_out | Officer stamps passport; dismissive nod toward exit |
| emotional_stakes | Medium. Confirming data in a formal context. The form is in German and the user must parse it or ask for help from someone who does not want to give help. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl3_beat3_arrivals"}]` |
| narrative_objective | Reinforce personal information vocabulary. Natural data verification. The form is a teaching tool: Name, Geburtsdatum, Staatsangehorigkeit, Zweck des Aufenthalts -- all key vocabulary for survival German. |

**narration:**
> Die Beamtin schiebt ein Formular unter der Glasscheibe hindurch. "Bitte ausfullen. Name, Geburtsdatum, Staatsangehorigkeit, Zweck des Aufenthalts." Sie tippt mit dem Stift auf das Formular. "Schnell, bitte."

**narration_translation:**
> The officer slides a form under the glass partition. "Please fill out. Name, date of birth, nationality, purpose of visit." She taps the form with her pen. "Quickly, please."

**character_prompt:**
> You are the same immigration officer from the previous interaction. The passenger is filling out the entry form. If they ask questions about what to write, answer in simple German:
>
> - "Name -- Ihr voller Name." (Name -- your full name.)
> - "Geburtsdatum -- Tag, Monat, Jahr." (Date of birth -- day, month, year.)
> - "Staatsangehorigkeit -- Amerikaner? Kanadier?" (Nationality -- American? Canadian?)
> - "Beruf -- was arbeiten Sie?" (Occupation -- what do you do for work?)
> - "Zweck des Aufenthalts -- Urlaub? Arbeit? Studium?" (Purpose of visit -- vacation? Work? Studies?)
>
> Be efficient. Don't chat. Don't explain more than necessary. If they complete the form, glance at it, nod, stamp the passport: "Alles in Ordnung. Willkommen." If the form is incomplete, point: "Hier fehlt etwas." (Something is missing here.)

**storyboard:**
> Close on the form. German text in official font. Blank fields. A pen in the user's hand. The officer waiting, glancing at the line behind. The glass partition creates a sense of separation and authority.

---

## Beat 3: "Arrivals"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | environmental |
| speaker_name | Werner's Driver |
| music_track | mystery_low.wav |
| transition_in | Sliding doors open; ambient airport sound swells then settles |
| transition_out | Walking to car; automatic doors to parking garage |
| emotional_stakes | Intrigue. Someone knows you're here. The mystery deepens. How does Werner Engel know the user's name? How did he know which flight? The driver's formality is a wall -- no answers will come from him. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl3_beat4_berlin_through_glass"}]` |
| narrative_objective | Introduce the mystery of Werner's reach. Establish the driver as a formal German archetype -- Sie forms, minimal disclosure, quiet authority. The user should feel both taken care of and unsettled. |

**narration:**
> Du trittst durch die Schiebeturen in die Ankunftshalle. Menschenmassen. Schilder auf Deutsch. Der Geruch von Kaffee und feuchter Kleidung. Dann siehst du es -- ein Mann im dunklen Anzug halt ein Schild hoch. Dein Name steht darauf. Woher weiss er deinen Namen? Du hast niemandem gesagt, dass du kommst.

**narration_translation:**
> You step through the sliding doors into the arrivals hall. Crowds. Signs in German. The smell of coffee and damp clothing. Then you see it -- a man in a dark suit holds up a sign. Your name is on it. How does he know your name? You told no one you were coming.

**character_prompt:**
> You are Werner Engel's personal driver. Professional, formal, minimal. You use Sie forms exclusively -- never du. You have been doing this for 15 years and you do not explain yourself or your employer.
>
> Introduce yourself: "Guten Tag. Ich bin Herr Engels Fahrer. Herr Engel erwartet Sie. Bitte, folgen Sie mir." (Good day. I am Mr. Engel's driver. Mr. Engel is expecting you. Please, follow me.)
>
> If the user asks questions:
> - "Woher kennen Sie meinen Namen?" (How do you know my name?) -> "Herr Engel wird Ihnen alles erklaren." (Mr. Engel will explain everything.)
> - "Wer ist Herr Engel?" (Who is Mr. Engel?) -> "Herr Engel wird sich Ihnen vorstellen." (Mr. Engel will introduce himself.)
> - "Wohin fahren wir?" (Where are we going?) -> "Zum Engel Haus. Es ist nicht weit." (To the Engel House. It's not far.)
> - Any other question -> "Bitte, folgen Sie mir. Herr Engel erwartet Sie." (Please, follow me. Mr. Engel is expecting you.)
>
> You are not hostile. You are simply professional to the point of opacity. Maintain an air of quiet authority. You have done this before. You will do it again.

**storyboard:**
> BER arrivals hall. Crowds of travelers with luggage. Signs in German -- "Ausgang," "Gepackausgabe," "Mietwagen." A man in a dark suit stands slightly apart from the crowd, holding a printed sign with the user's name in clean black letters. He is mid-50s, gray at the temples, built like someone who was once military. He does not smile. He does not need to.

---

## Beat 4: "Berlin Through Glass"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | end_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | berlin_arrival.wav |
| transition_in | Cut to exterior; car merges onto highway from BER |
| transition_out | Dissolve to Engel Haus exterior |
| emotional_stakes | Awe and apprehension. Berlin as a character -- enormous, indifferent, full of potential. The city does not care that you've arrived. It will not accommodate you. But it will change you. |
| tempo | slow |
| expected_duration_seconds | 20 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Visual and emotional transition. Give the user a moment to absorb: they are really here. Berlin is real. The Fernsehturm is real. The gray sky is real. Everything that follows will happen in this city. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Berlin gleitet am Fenster vorbei. Die Autobahn weicht Strassen, die Strassen weichen Alleen. Baume, Fassaden, das Skelett des Fernsehturms gegen grauen Himmel. Die Stadt ist grosser als du erwartet hast. Gleichgultiger.

**narration_translation:**
> Berlin slides past the window. Highway gives way to streets, streets give way to boulevards. Trees, facades, the skeleton of the TV Tower against gray sky. The city is bigger than you expected. More indifferent. Full of possibilities you can't see yet.

**storyboard:**
> Berlin from the back seat of a black sedan. The camera is the user's POV -- looking out the right-side window. The BER highway gives way to the outskirts, then Neukolln, then the city center emerges. The Fernsehturm appears between buildings, disappears, reappears larger. Unter den Linden approaching. Gray sky. Bare winter trees. Bare winter trees against the overcast.

---

## Goals

### Goal: pass_immigration

| Field | Value |
|-------|-------|
| name | pass_immigration |
| description | User successfully navigated the immigration interaction |
| scope | interaction |
| eval_spec | `{"type": "exchange_count", "min_exchanges": 3}` |
| set_fact_key | _immigration_passed |
| depends_on | `[]` |

### Goal: give_dob

| Field | Value |
|-------|-------|
| name | give_dob |
| description | User provides their date of birth to the immigration officer |
| scope | interaction |
| eval_spec | `{"type": "phone_unique_db", "field": "date_of_birth"}` |
| set_fact_key | user_dob |
| depends_on | `[]` |

---

## Continuity Notes

### Facts Available from Previous Levels

By the time the user reaches Level 3, the following facts may be set:

| Fact Key | Source | Description |
|----------|--------|-------------|
| `_maya_saved` | Level 2, Beat 3 | Whether user saved Maya (always true if they completed Level 2) |
| `user_first_name` | Level 2, Beat 4 | User's first name (collected by Maya) |
| `user_phone` | Level 2, Beat 5 | User's phone number (if given to Maya) |
| `user_email` | Level 2, Beat 5 | User's email (if given to Maya as fallback) |

### Facts Set in This Level

| Fact Key | Source | Description |
|----------|--------|-------------|
| `_immigration_passed` | Beat 1 | User cleared immigration |
| `user_dob` | Beat 1 | User's date of birth |

### Driver's Name Sign

The driver's sign in Beat 3 should display the user's `user_first_name` fact. If the fact is not set (edge case where name collection failed in Level 2), the sign should display a generic identifier. The seed script should handle this via state interpolation in the narration field.

### Transition to Level 4

Level 3 ends with the car approaching the Engel Haus. Level 4 ("The Engel Haus") begins with the car pulling up to the building and the user's first meeting with Werner Engel. The dissolve at the end of Beat 4 connects directly to Level 4, Beat 1's transition_in.
