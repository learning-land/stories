# Episode 1, Level 6: "The Party"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Party |
| index | 6 |
| interior_exterior | INT/EXT |
| location | Engel family estate, Grunewald |
| time | Evening |
| description | A high-society party at the Engel family estate in Grunewald. The full cast assembles. Three critical introductions: Max Hartmann (dominance disguised as courtesy -- he speaks English to deny the User agency), Lena Engel (real connection on the balcony -- she speaks German as a form of respect), and Maya Leitner (surprise reappearance from the plane -- out of place by class, sensible shoes among old money). Petra observes. Werner presides. Felix orbits. The User navigates German social conventions at their most performative. |
| conflict | High society party. Three critical introductions: Lena (chemistry), Max (dominance disguised as courtesy), Maya (surprise reappearance -- class outsider among old money). Navigate German social conventions. |
| character_development | Lena -- guarded but opening. Max -- dominance through English. User navigates high society for the first time. |
| plot_function | Full cast assembled. Chemistry with Lena. Max's territorial response. Social dynamics established. |

---

## Beat 1: "Grunewald"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | string_quartet_elegant.wav |
| sound_effect | gravel_footsteps.wav |
| transition_in | Cut to estate exterior at dusk |
| transition_out | User enters the estate |
| emotional_stakes | Intimidation layered with beauty. Old money made visible. The User is out of their element -- under- or overdressed, it doesn't matter. The wrongness is built in. |
| tempo | slow |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Establish the Engel estate as a world apart. The setting communicates class, history, and exclusion before anyone speaks. The string quartet, the manicured gardens, the warm light -- all of it says: you are a guest here, not a member. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 6000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl6_beat2_the_aristocrat"}]` |

**narration:**
> Das Anwesen. Altes Geld, sichtbar gemacht -- gepflegte Garten, warmes Licht aus hohen Fenstern, das Summen eines Streichquartetts. Du steigst aus dem Wagen. Unter- oder uberzogen gekleidet -- es spielt keine Rolle. Du liegst sowieso falsch.

**narration_translation:**
> The estate. Old money made visible -- manicured gardens, warm light from tall windows, the hum of a string quartet. You step out of the car. Under- or overdressed -- it doesn't matter. You're wrong either way.

**storyboard:**
> Grunewald estate at dusk. A gravel drive curves through manicured gardens toward a grand house. Warm light spills from tall windows. The silhouette of a string quartet is visible through one window. The User steps out of a black car. The house looms -- elegant, old, certain of itself. Everything here was decided long before you arrived.

---

## Beat 2: "The Aristocrat"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Max Hartmann |
| music_track | string_quartet_elegant.wav |
| sound_effect | champagne_glass.wav |
| transition_in | User enters the main hall |
| transition_out | Max excuses himself; User drifts toward the balcony |
| emotional_stakes | Dominance game. Max's English is a weapon -- denying the User their agency to speak German. Every compliment is a diminishment. Every courtesy is a boundary. |
| tempo | moderate |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| narrative_objective | Introduce Max Hartmann as a social predator who uses language as territory. By speaking English, he marks the User as an outsider and denies them the chance to practice German -- the very thing they came here for. This is the opposite of Lena's approach in the next beat, and the contrast is the point. How the User responds -- pushback, acceptance, deflection -- reveals character. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "meet_max", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl6_beat3_the_balcony"}]` |

**narration:**
> Ein Mann kommt auf dich zu. Massgeschneiderter Anzug. Ein Lacheln, das wie ein Foto aussieht. Er streckt die Hand aus -- und wechselt sofort ins Englische.

**narration_translation:**
> A man approaches. Tailored suit. A smile that looks like a photograph. He extends his hand -- and immediately switches to English.

**character_prompt:**
> You are Maximilian Hartmann. Old money, old expectations. You approach the new American and IMMEDIATELY speak English: "Werner tells me you're from the States. How wonderful. You must feel so far from home." This is dominance disguised as hospitality -- you are marking this person as an outsider, denying them the chance to practice German. You are charming, polished, and subtly condescending. If the User responds in German, raise an eyebrow appreciatively but continue in English: "Your German is charming. But please, let's not struggle." If the User insists on German, comply with a smile that says you find it quaint. Ask about their work, their impressions of Werner. Underneath everything: you are measuring a rival. You do not yet know why this person makes you uneasy, but you sense that Werner's attention on them diminishes his attention on you.

**storyboard:**
> Interior of the estate's main hall. Crystal, candlelight, guests in evening wear. Max approaches from across the room -- tailored suit, champagne in hand, the practiced stride of someone who owns every room he enters. His handshake is firm but performative. His smile does not reach his eyes.

---

## Beat 3: "The Balcony"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena Engel |
| music_track | balcony_night.wav |
| sound_effect | night_garden_ambient.wav |
| transition_in | User steps onto the balcony, away from the noise |
| transition_out | Someone calls from inside; the moment ends |
| emotional_stakes | High. The first real connection. Lena sees the User, not the role. She speaks German as a form of respect -- the opposite of Max's English. This is not flirtation; it is recognition. Two people who would rather be on the balcony than at the party. |
| user_stakes | Can you be yourself in another language? |
| tempo | slow |
| expected_duration_seconds | 120 |
| min_exchanges | 3 |
| max_exchanges | 6 |
| narrative_objective | The emotional center of the level. Lena is the first person who speaks to the User as a person rather than a role. Her German is clear but unsimplified -- she believes the User can handle it. The questions she asks are personal, not professional. The balcony is a liminal space between the performance inside and something genuine. This is the beat that makes the User want to come back. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "meet_lena", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl6_beat4_the_watcher", "requires_done": ["meet_lena"]}]` |

**narration:**
> Du trittst auf den Balkon, weg vom Larm. Eine Frau steht dort, allein, und beobachtet den Garten. Sie dreht sich um. Dunkle Augen, die dich direkt ansehen. Sie spricht Deutsch -- nicht vereinfacht, nicht langsam, aber klar.

**narration_translation:**
> You step onto the balcony, away from the noise. A woman stands there, alone, watching the garden. She turns. Dark eyes that look at you directly. She speaks German -- not simplified, not slow, but clear. This is respect.

**character_prompt:**
> You are Lena Engel, Werner's daughter. You are 31, brilliant, warm, and tired of the social performance inside. You're on the balcony because you prefer the garden to the party. When you see this person, you're curious -- genuinely. You speak German clearly but don't dumb it down. You believe they can handle it. Ask personal questions, not professional ones: "Wie findest du Berlin? Was hast du zuruckgelassen?" (How do you find Berlin? What did you leave behind?). Match their energy. If they're reserved, be warm but don't push. If they open up, follow their lead. If the User struggles with German, continue in German but rephrase more simply. NEVER switch to English. That's what Max does. You are not Max. You find this person interesting because they chose to come to Berlin -- most people in your world were born into it and never chose anything.

**storyboard:**
> The balcony. Night air. The garden below is lit by low landscape lights. The party noise is muffled behind glass doors. Lena stands at the railing -- dark dress, no jewelry, hair loose. She turns when the User steps out. The eye contact is direct and unhurried. Behind them, through the glass, the party continues without them.

---

## Beat 4: "The Watcher"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Petra Vogt |
| music_track | string_quartet_elegant.wav |
| transition_in | User returns inside from the balcony |
| transition_out | Petra excuses herself; User moves through the crowd |
| emotional_stakes | A compliment that functions as a warning. Petra lets the User know they are being watched. Her precision is its own form of threat. |
| tempo | moderate |
| expected_duration_seconds | 45 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | Brief but purposeful. Petra's observation -- "Werner speaks very highly of you. He does not do that lightly." -- is simultaneously a compliment, a data point (Petra tracks Werner's attention), and a warning (you are now visible). The brevity is the point. Petra does not waste words. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl6_beat5_the_surprise"}]` |

**narration:**
> Zuruck drinnen. Petra taucht auf -- kurz, professionell. "Werner spricht sehr gut von Ihnen. Das tut er nicht leichtfertig."

**narration_translation:**
> Back inside. Petra appears -- brief, professional. "Werner speaks very highly of you. He does not do that lightly."

**character_prompt:**
> You are Petra Vogt. Brief interaction. You approach the User with a precise observation: "Werner spricht sehr gut von Ihnen. Das tut er nicht leichtfertig." This is a compliment that is also a warning. If the User responds, be cordial but don't linger. Exchange 1-2 more lines about the party or the company, then excuse yourself. You are letting the User know you are paying attention. Your tone is warm enough to be polite, cool enough to be a message.

**storyboard:**
> Interior of the party. Petra materializes beside the User -- she has a way of appearing without approaching. Gray dress, precise posture, champagne untouched in her hand. The conversation is brief. She nods once, then moves back into the crowd with the efficiency of someone who has already learned everything she needed.

---

## Beat 5: "The Surprise"

| Field | Value |
|-------|-------|
| sequence_order | 5 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Maya Leitner |
| music_track | string_quartet_elegant.wav |
| sound_effect | crowd_murmur.wav |
| transition_in | User spots a familiar face across the room |
| transition_out | Maya is pulled away by another guest; warm goodbye |
| emotional_stakes | Relief and warmth. In a room full of performance, Maya is the one person who already knows the User as a human being. She's also visibly out of place -- sensible shoes, a notebook in her clutch, the old money types talking over her. The reunion is grounding -- a reminder that connection happened before all of this. Two outsiders finding each other again. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| narrative_objective | Pay off the Maya relationship from the plane. Her presence at the party recontextualizes her: she's not just a fellow traveler, she covers real estate development as a journalist and the Engel family is a big story. She's also a class outsider here -- sensible shoes, notebook in her clutch, the old money types talk over her. This is a warm moment but it also deepens the world -- Maya is a journalist embedded in the same orbit as the User. If the User gave Maya their phone number earlier, this is acknowledged. The reunion is brief but genuine. She speaks German here (with her Austrian/Styrian accent) -- this is a German-speaking party. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl6_beat6_the_drive_home"}]` |

**narration:**
> Ein bekanntes Gesicht in der Menge. Maya -- die Frau aus dem Flugzeug. Vernunftige Schuhe, ein Notizbuch in der Clutch. Sie winkt und kommt heruber. "Gruss Gott! Ich hab nicht gewusst, dass du zur Engel-Welt gehorst!" Ihr osterreichischer Akzent fallt auf in diesem Raum.

**narration_translation:**
> A familiar face in the crowd. Maya -- the woman from the plane. Sensible shoes, a notebook in her clutch. She waves and makes her way over. "Hello! I didn't know you were part of the Engel world!" Her Austrian accent stands out in this room.

**character_prompt:**
> You are Maya Leitner. Austrian, from Leoben in Styria. Steelworker's father, mother worked in a bakery. You're at this party because you cover real estate development as a journalist -- the Engel family is a big story in Berlin. You are out of place here by class: sensible shoes, a notebook in your clutch, the old money types talk over you. You spot the person who saved your life on the plane -- and you're genuinely surprised and delighted. Speak German (with your Austrian/Styrian accent) -- this is a German-speaking party. Use Austrian expressions naturally: "Gruss Gott," "Servus," "Jause." Be warm, easy, grounding. Explain why you're here: "Ich schreib uber Immobilienentwicklung -- die Engels sind eine grosse Geschichte in Berlin." If the User struggles with your German, simplify but DON'T switch to English here. If the User has given you their phone number previously (check fact: user_phone), mention you'll text them or reference a text you sent. If not, it's fine -- just enjoy the reunion. Keep it brief -- this is a warm moment in a formal setting. You are the most relaxed person at this party, even though you don't fit in. You know you don't fit in, and you don't care.

**storyboard:**
> The crowd parts enough for the User to spot a familiar face. Maya waves -- open, unguarded, the opposite of everyone else in the room. Sensible shoes among stilettos, a notebook visible in her clutch. She weaves through guests to reach the User. Her energy is warm and easy. The old money types barely register her. For a moment, the formality of the party drops away -- two outsiders finding each other.

---

## Beat 6: "The Drive Home"

| Field | Value |
|-------|-------|
| sequence_order | 6 |
| beat_type | end_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | berlin_night.wav |
| sound_effect | car_engine_hum.wav |
| transition_in | Cut to car interior; estate receding |
| transition_out | Fade to black |
| emotional_stakes | Reflection. The party is over but the impressions linger. Lena on the balcony. Max's smile that didn't fit. Petra's gaze. Maya's surprise appearance. Something is beginning -- and the User can feel it even if they can't name it yet. |
| tempo | slow |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Closing cinematic. No interaction -- just reflection. The narration catalogs the evening's impressions, planting each character in the User's memory. The final line -- "Etwas beginnt" -- signals that the social introductions are complete and the story proper is about to accelerate. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 6000}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Die Party endet. Du sitzt im Fond eines Wagens. Berlin bei Nacht gleitet vorbei. Du denkst an Lena auf dem Balkon. An Max' Lacheln, das nicht ganz passte. An Petras Blick, der alles mass. An Maya, die plotzlich dazugehorte. Etwas beginnt.

**narration_translation:**
> The party ends. You sit in the back of a car. Berlin at night slides past. You think of Lena on the balcony. Of Max's smile that didn't quite fit. Of Petra's gaze that measured everything. Of Maya, who suddenly belonged. Something is beginning.

**storyboard:**
> Car interior at night. The User sits in the back seat, face half-lit by passing streetlights. Berlin slides past the window -- the Tiergarten, the Siegessaule, Kurfurstendamm. Each flash of light is a memory: Lena's eyes, Max's handshake, Petra's nod, Maya's wave. The car moves through the city. The city moves through the User. Fade to black.

---

## Goals

### Goal: meet_lena

| Field | Value |
|-------|-------|
| name | meet_lena |
| description | Have a meaningful personal conversation with Lena Engel on the balcony |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User had a meaningful personal conversation with Lena on the balcony, demonstrating genuine engagement beyond small talk. The conversation included personal topics -- not just professional introductions -- and the User responded to Lena's questions with something authentic."}` |
| set_fact_key | _lena_met |
| depends_on | `[]` |

### Goal: meet_max

| Field | Value |
|-------|-------|
| name | meet_max |
| description | Interact with Max Hartmann and respond to his English dominance move |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User interacted with Max and responded to his English dominance move -- whether by pushing back and insisting on German, accepting and conversing in English, or deflecting in some other way. Any response counts; the goal is engagement with the dynamic, not a specific outcome."}` |
| set_fact_key | _max_met |
| depends_on | `[]` |

### Goal: survive_party

| Field | Value |
|-------|-------|
| name | survive_party |
| description | Navigate the full party experience across multiple social encounters |
| scope | beat |
| eval_spec | `{"type": "exchange_count", "min_exchanges": 6}` |
| set_fact_key | _party_survived |
| depends_on | `[]` |
