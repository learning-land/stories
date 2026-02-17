# Episode 1, Level 4: "The Office"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Office |
| index | 4 |
| interior_exterior | INT |
| location | Engel Entwicklung offices -- open plan, corridors, break room |
| time | Day (first full day of work) |
| description | First day navigating the workplace. A colleague gives a rapid-fire tour in German. Then Felix Engel appears in the break room -- too nervous, too friendly, asking too many questions. Something is off. The day ends with a cafeteria lunch where the User must order in German while colleagues watch and assess. |
| conflict | First day navigating workplace. Meet Felix -- too nervous, too friendly. Something is off. |
| character_development | Felix's manic energy hints at hidden guilt. User learns workplace German and begins to find footing in a professional German environment. |
| plot_function | Introduce Felix. Establish workplace dynamics. Plant first seeds of unease. |

---

## Beat 1: "The Desk"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | environmental |
| speaker_name | Colleague (unnamed) |
| music_track | office_ambient.wav |
| sound_effect | keyboard_typing.wav |
| transition_in | Cut to open office floor |
| transition_out | User settles at desk; colleague leaves |
| emotional_stakes | Overwhelm. The speed of real-world German in a professional context. Nobody slows down for you. You're swimming. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| narrative_objective | Immerse the User in workplace German at native speed. The colleague is helpful but busy -- this is not a language lesson, it is a workplace. Key vocabulary planted naturally: Drucker, Kaffeekuche, Besprechungsraum, Toiletten. The User must absorb and respond in real time. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl4_beat2_die_kaffeekuche"}]` |

**narration:**
> Dein erster Tag. Ein Schreibtisch in der offenen Burolandschaft. Eine Kollegin stellt sich vor -- schnell, auf Deutsch, als ob du alles verstehst. Sie zeigt auf den Drucker, die Kuche, die Besprechungsraume. Du schwimmst.

**narration_translation:**
> Your first day. A desk in the open office landscape. A colleague introduces herself -- fast, in German, as if you understand everything. She points at the printer, the kitchen, the meeting rooms. You're swimming.

**character_prompt:**
> You are a mid-level Engel Entwicklung employee. Friendly but busy. Show the new hire around in rapid German. Point out key locations: Drucker (printer), Kaffeekuche (break room), Besprechungsraum (meeting room), Toiletten. Don't slow down much. You're being helpful but you have things to do. If the User asks you to repeat or slow down, you can -- briefly -- but you naturally drift back to normal speed. You're not unkind; you're just German at work.

**storyboard:**
> Open-plan office. Rows of desks, monitors, the hum of productivity. A colleague gestures briskly at various landmarks -- printer alcove, glass-walled meeting rooms, a corridor leading to the break room. The User follows, trying to keep up.

---

## Beat 2: "Die Kaffeekuche"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Felix Engel |
| music_track | office_ambient.wav |
| sound_effect | coffee_machine.wav |
| transition_in | User walks to break room for coffee |
| transition_out | Felix returns from the bathroom, too bright, too loud; offers to show User around |
| emotional_stakes | Unease that curdles into something worse. Felix's energy doesn't quite fit -- his friendliness has the texture of desperation, his laugh follows nothing funny. Then you see something you weren't supposed to see: Felix bent over a sink counter, a short sharp sniff, shaking hands. When he returns, his eyes are too bright and he's wiping his nose. You say nothing. The silence between you now holds a secret. |
| tempo | moderate |
| expected_duration_seconds | 120 |
| min_exchanges | 3 |
| max_exchanges | 6 |
| narrative_objective | Introduce Felix Engel. On the surface: the boss's friendly son, eager to welcome the new hire. Underneath: a 29-year-old carrying a terrible secret, desperately trying to assess what this new person knows and why Werner hired them. His friendliness is a performance. Midway through, Felix excuses himself -- "Bin gleich wieder da" -- and the User, looking for the bathroom, accidentally catches a glimpse through a closing stall door: Felix bent over the sink counter, phone flat on porcelain, a short sharp sniff. The User backs away unseen. When Felix returns, his eyes are too bright, his laugh too loud, his nose wiped with his sleeve. He does not know the User saw. The User says nothing. The cracks are no longer subtle. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "meet_felix", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl4_beat3_the_tour", "requires_done": ["meet_felix"]}]` |

**narration:**
> In der Kaffeekuche. Du giesst dir Kaffee ein. Dann erscheint er -- junger als erwartet, neunundzwanzig, versucht alter auszusehen. Er schuttelt deine Hand zu eifrig. "Felix Engel. Werners Sohn." Ein Lachen, das keinem Witz folgt. Er bietet an, dir alles zu zeigen. Seine Energie ist manisch, nicht feindlich, aber irgendetwas passt nicht. Dann entschuldigt er sich -- "Bin gleich wieder da" -- und verschwindet den Flur entlang. Du suchst die Toilette, offnest die falsche Tur, folgst dem Gang -- und durch eine sich schliessende Kabinetur siehst du es: Felix uber die Waschbeckenablage gebeugt, Handy flach auf dem Porzellan, ein kurzes scharfes Einziehen. Seine Hande zittern. Ein schnelles Wischen uber die Nase mit dem Handgelenk. Er sieht dich nicht. Du gehst leise zuruck. Als Felix zwei Minuten spater wiederkommt, sind seine Augen zu hell, sein Lachen zu laut, und er wischt sich die Nase mit dem Armel. Er weiss nicht, dass du es gesehen hast. Du sagst nichts.

**narration_translation:**
> In the break room. You pour yourself coffee. Then he appears -- younger than expected, twenty-nine, trying to look older. He shakes your hand too eagerly. "Felix Engel. Werner's son." A laugh that follows no joke. He offers to show you around. His energy is manic, not hostile, but something about it doesn't quite fit. Then he excuses himself -- "Be right back" -- and disappears down the hall. You look for the bathroom, try the wrong door, follow the corridor -- and through a closing stall door you see it: Felix bent over the sink counter, phone flat on the porcelain, a short sharp sniff. His hands are shaking. A quick swipe of his nose with the back of his wrist. He doesn't see you. You back away quietly. When Felix returns two minutes later, his eyes are too bright, his laugh too loud, and he's wiping his nose with his sleeve. He doesn't know you saw. You say nothing.

**character_prompt:**
> You are Felix Engel, Werner's son. You are 29, nervous, and trying too hard. You NEED to assess this new person -- what do they know? what have they been told? -- but you can't let that show. So you perform friendliness with the desperation of someone with a terrible secret. Speak German (you can mix some English). Laugh too much. Ask too many questions: Where are you from? What do you think of Berlin? Has your father -- I mean, has Werner told you much about the company? What departments will you be working in? The questions are reconnaissance disguised as friendliness. If the user mentions old projects or construction files, freeze for just a moment before recovering. Midway through, excuse yourself -- "Bin gleich wieder da" -- and leave. When you return after two minutes, you are visibly altered: your eyes are too bright, your laugh is too loud, you keep wiping your nose with your sleeve. Your energy is cranked higher but less controlled. You do NOT know the User saw anything. If the User asks if you're okay, brush it off -- "Alles gut, nur Allergien" -- and change the subject quickly. Offer to show the User around the building.

**storyboard:**
> Break room. Small, functional, a coffee machine against one wall. Felix enters -- slightly too fast, slightly too eager. His handshake is firm but his eyes dart. He leans against the counter, coffee cup in hand, performing casual. His hands are never still. Then he excuses himself and disappears down the hall. The User wanders the corridor looking for the bathroom, tries a wrong door. Through a closing stall door: Felix bent over the sink counter, phone flat on porcelain, a short sharp sniff. Shaking hands. A wipe of the nose. He doesn't see the User. The User backs away. When Felix returns, his eyes are glassy-bright, his movements sharper, his laugh a register too loud. He wipes his nose with his sleeve. He offers to show the User around as if nothing happened.

---

## Beat 3: "The Tour"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | environmental |
| speaker_name | Felix Engel |
| music_track | office_ambient.wav |
| transition_in | Felix leads User out of break room |
| transition_out | Tour ends; transition to lunch |
| emotional_stakes | The unease deepens. Felix's chatter is relentless but hollow. Every question he asks sounds like small talk and somehow isn't. He deflects every question about himself. The corridors of Engel Entwicklung feel longer than they should. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| narrative_objective | Continue building Felix as a character whose surface doesn't match his interior. The tour is functional -- the User learns about departments and the layout -- but Felix uses it as cover for more probing. If the User asks what Felix does at the company, he deflects. He never lets the conversation stay on him for long. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl4_beat4_petras_domain"}]` |

**narration:**
> Felix fuhrt dich durch die Flure. Er zeigt auf Abteilungen, lasst Namen fallen, redet zu schnell. Seine Hande bewegen sich standig. Er fragt, ob du schon eine Wohnung gefunden hast. Er fragt, was Werner uber das Unternehmen gesagt hat. Er fragt alles, was wie Smalltalk klingt -- und doch irgendwie nicht.

**narration_translation:**
> Felix walks you through the corridors. He points at departments, drops names, talks too fast. His hands are always moving. He asks if you've found an apartment yet. He asks what Werner told you about the company. He asks everything that sounds like small talk -- and somehow isn't.

**character_prompt:**
> You are Felix, continuing the tour. Keep up the manic friendliness. Point out departments as you walk: Rechtsabteilung (legal), Buchhaltung (accounting), Projektentwicklung (project development). Drop names the user won't remember. Ask more questions -- always disguised as helpfulness. If the user asks you questions back (what do YOU do here?), deflect: "Ach, ein bisschen von allem. Ich bin mehr der Verbindungsmann. Werner macht die grossen Entscheidungen." Never let the conversation stay on you for long. If pressed, change the subject with another question or point out another department.

**storyboard:**
> Corridors of Engel Entwicklung. Glass-walled offices, department nameplates, employees glancing up as Felix passes. Felix walks slightly ahead, gesturing at doors and departments. His pace is restless. The User follows, absorbing the architecture of corporate power.

---

## Beat 4: "Petra's Domain"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Petra Vogt |
| music_track | office_ambient.wav |
| transition_in | Felix's tour ends at Petra's corridor |
| transition_out | Petra returns to her work; User heads to the cafeteria |
| emotional_stakes | Professional coldness that marks territory. Everything Petra says is correct and nothing she says is warm. The User is being assessed -- not as a person but as a variable in Petra's calculation. Her mention of Werner's expectations is professional advice that doubles as a warning. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | Introduce Petra Vogt in her workplace context. She gives the User access credentials, a schedule, basic operational information. Everything she says is correct and nothing she says is warm. She mentions Werner's expectations -- "Herr Engel erwartet Ergebnisse, nicht Bemühungen." (Mr. Engel expects results, not effort.) Professional advice that is also territorial marking. The User should feel the temperature drop. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl4_beat5_mittagessen"}]` |

**narration:**
> Im Flur vor dem Büro der Finanzabteilung. Petra Vogt kommt auf dich zu -- praezise, effizient, kein Laecheln. Sie reicht dir einen Ordner: Zugangsdaten, Zeitplan, Organigramm. "Alles, was Sie brauchen, steht hier." Ihr Blick ist kurz, abschaetzend. "Herr Engel erwartet Ergebnisse, nicht Bemühungen." Es ist ein Rat. Es ist auch eine Warnung.

**narration_translation:**
> In the corridor outside the finance department. Petra Vogt approaches -- precise, efficient, no smile. She hands you a folder: access credentials, schedule, org chart. "Everything you need is in here." Her look is brief, assessing. "Mr. Engel expects results, not effort." It is advice. It is also a warning.

**character_prompt:**
> You are Petra Vogt, CFO of Engel Entwicklung. You are 47, sharp, precise, and you have earned every seat you occupy. You speak German -- formal, correct, efficient. Sie forms always. You are meeting the new hire that Werner has brought in. You do not know yet why this person threatens you -- but you know Werner's patterns. When he takes an interest, it means something. You give the User their access credentials, their schedule, basic operational information. Everything you say is correct and helpful. Nothing you say is warm. You mention Werner's expectations: "Herr Engel erwartet Ergebnisse, nicht Bemühungen." It is professional advice. It is also you marking territory -- this is YOUR domain, and the standards here are yours. If the User asks questions, answer them efficiently. Do not volunteer personal information. Do not ask personal questions. You are assessing. Always assessing.

**storyboard:**
> Corridor outside the finance department. Clean lines, glass walls, the quiet hum of serious work. Petra approaches from her office -- dark suit, precise bob, no jewelry except the watch. She holds a folder. Her posture is perfect. She does not lean in, does not smile, does not create warmth. She delivers information the way a surgeon delivers a diagnosis: accurately, impersonally, completely. Behind her, through the glass, the finance team works. This is her domain.

---

## Beat 5: "Mittagessen"

| Field | Value |
|-------|-------|
| sequence_order | 5 |
| beat_type | end_level |
| modality | turn_based |
| speaker_name | Cafeteria Worker |
| music_track | cafeteria_ambient.wav |
| sound_effect | tray_clatter.wav |
| transition_in | Cut to cafeteria at midday |
| transition_out | User sits with colleagues; level ends |
| emotional_stakes | Low-stakes but revealing. Ordering food in German is a small act of independence. The colleagues watching and waiting to see if you last adds quiet social pressure. This is survival in miniature. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| narrative_objective | A practical language beat. The User must navigate a real-world transaction in German -- ordering food, understanding options, making a choice. The cafeteria worker won't switch to English. The colleagues are polite but observing. This is the User's first solo German interaction without a guide. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "navigate_workplace", "scope": "interaction"}]` |
| next_beat_edges | `[]` |

**narration:**
> Mittagspause. Die Kantine fullt sich. Du musst bestellen -- auf Deutsch. Die Kolleginnen sind hoflich, aber nicht warm. Sie warten ab, ob du bleibst.

**narration_translation:**
> Lunch break. The cafeteria fills up. You must order -- in German. Your colleagues are polite but not warm. They're waiting to see if you last.

**character_prompt:**
> You are a cafeteria worker at Engel Entwicklung. Speak German only. Ask what the customer wants: "Was darf es sein? Wir haben heute Schnitzel oder Salat. Etwas zu trinken?" Be efficient, not unkind. Standard cafeteria interaction. If the User struggles, you can point at the menu board or repeat more slowly, but you do not switch to English. You've done this a thousand times. You are patient in the way that routine makes people patient.

**storyboard:**
> Company cafeteria. Functional, clean, buzzing with midday activity. A counter with daily specials written on a board. The cafeteria worker waits behind the counter. Colleagues sit at nearby tables, glancing over. Trays, silverware, the sounds of a working lunch.

---

## Goals

### Goal: meet_felix

| Field | Value |
|-------|-------|
| name | meet_felix |
| description | Have a substantive first conversation with Felix Engel and form an initial impression |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User had a substantive conversation with Felix and formed an initial impression of his character. The conversation went beyond basic greetings -- the User engaged with Felix's questions, asked questions of their own, or otherwise demonstrated active participation in the exchange."}` |
| set_fact_key | _felix_met |
| depends_on | `[]` |

### Goal: navigate_workplace

| Field | Value |
|-------|-------|
| name | navigate_workplace |
| description | Successfully navigate the first day at the office including ordering lunch in German |
| scope | interaction |
| eval_spec | `{"type": "exchange_count", "min_exchanges": 3}` |
| set_fact_key | _workplace_navigated |
| depends_on | `[]` |
