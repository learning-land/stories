# Episode 1, Level 5: "The Party"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Party |
| index | 5 |
| interior_exterior | INT/EXT |
| location | Engel family estate, Grunewald |
| time | Evening |
| description | A high-society party at the Engel family estate in Grunewald. The User already knows Lena -- they met on a plane, shared a dinner in Berlin, and Lena referred them to Werner for a job. But knowing Lena privately and entering Lena's world publicly are two different things. Three critical encounters: Max Hartmann (dominance disguised as courtesy -- he speaks English to deny the User agency, and he is sizing up a romantic rival), Lena on the balcony (deepening an existing connection in a space where everyone is watching), and Petra observing from the margins. Werner presides. Felix orbits. The User navigates German social conventions at their most performative -- and learns that the private Lena and the public Lena occupy different frequencies. |
| conflict | High society party. The User must survive Lena's world -- Max's territorial posturing, Petra's surveillance, the social performance of old money. Knowing Lena doesn't mean belonging here. |
| character_development | Lena -- the private warmth from dinner collides with public expectation. She shows vulnerability about her family and position. Max -- dominance through English, assessing a romantic rival. User navigates high society for the first time and sees Lena's world from the inside. |
| plot_function | Full cast assembled in social context. Lena connection deepens beyond private moments. Max's territorial response established. Social dynamics and power structures made visible. The gap between knowing someone and understanding their world. |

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
| emotional_stakes | Intimidation layered with beauty. Old money made visible. The User has been inside Lena's private world -- a dinner, real conversation, warmth -- but this is her public world, and it operates by different rules. The wrongness is built in. You were invited, but you were not born to this. |
| tempo | slow |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Establish the Engel estate as a world apart. The setting communicates class, history, and exclusion before anyone speaks. The string quartet, the manicured gardens, the warm light -- all of it says: you are a guest here, not a member. The User knows Lena, but knowing Lena and belonging in Grunewald are not the same thing. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 6000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl5_beat2_the_aristocrat"}]` |

**narration:**
> Das Anwesen. Altes Geld, sichtbar gemacht -- gepflegte Garten, warmes Licht aus hohen Fenstern, das Summen eines Streichquartetts. Du steigst aus dem Wagen. Du kennst Lena. Du kennst ihr Lacheln, ihre Stimme bei Kerzenlicht. Aber das hier -- das ist ihre andere Welt. Unter- oder uberzogen gekleidet -- es spielt keine Rolle. Du liegst sowieso falsch.

**narration_translation:**
> The estate. Old money made visible -- manicured gardens, warm light from tall windows, the hum of a string quartet. You step out of the car. You know Lena. You know her smile, her voice by candlelight. But this -- this is her other world. Under- or overdressed -- it doesn't matter. You're wrong either way.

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
| emotional_stakes | Dominance game with an edge. Max's English is a weapon -- denying the User their agency to speak German. Every compliment is a diminishment. Every courtesy is a boundary. But there is something else underneath: Max already knows about the User and Lena. Berlin social circles talk. He is not just asserting professional territory -- he is sizing up a romantic rival, and his charm has teeth. |
| tempo | moderate |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| narrative_objective | Introduce Max Hartmann as a social predator who uses language as territory. By speaking English, he marks the User as an outsider and denies them the chance to practice German -- the very thing they came here for. But Max's motivation is layered: he has heard about Lena's new American friend, and what sounds like idle curiosity is actually reconnaissance. He mentions the dinner in Berlin obliquely -- "I hear you and Lena had dinner. She rarely does that with Werner's colleagues." The subtext is: I know, I am watching, and I was here first. This is the opposite of Lena's approach on the balcony, and the contrast is the point. How the User responds -- pushback, acceptance, deflection -- reveals character. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "meet_max", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl5_beat3_the_balcony"}]` |

**narration:**
> Ein Mann kommt auf dich zu. Massgeschneiderter Anzug. Ein Lacheln, das wie ein Foto aussieht. Er streckt die Hand aus -- und wechselt sofort ins Englische.

**narration_translation:**
> A man approaches. Tailored suit. A smile that looks like a photograph. He extends his hand -- and immediately switches to English.

**character_prompt:**
> You are Maximilian Hartmann. Old money, old expectations. You approach the new American and IMMEDIATELY speak English: "Werner tells me you're from the States. How wonderful. You must feel so far from home." This is dominance disguised as hospitality -- you are marking this person as an outsider, denying them the chance to practice German. You are charming, polished, and subtly condescending. If the User responds in German, raise an eyebrow appreciatively but continue in English: "Your German is charming. But please, let's not struggle." If the User insists on German, comply with a smile that says you find it quaint. Here is what makes this interaction sharp: you KNOW about the User and Lena. Berlin's social circles talk. At some point, work it in casually: "I hear you and Lena had dinner the other night. She rarely does that with her father's new hires." Smile. Let the implication land. Ask about their work, their impressions of Werner. Underneath everything: you are measuring a rival. You have known Lena since childhood. You consider her orbit yours. This American does not know the rules of the game they have entered.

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
| emotional_stakes | High. This is not a first meeting -- it is two people who already have chemistry finding a private moment at a party full of people watching. The balcony is an escape from the performance inside, and Lena is different here than she was at dinner. At dinner she was just Lena. Here she is Lena Engel, Werner's daughter, and the weight of that name is visible. She shows a side of herself the User hasn't seen: vulnerability about her family, her position, what people expect of her. The "accidental honesty" works because the context has shifted -- this is deepening, not sparking. |
| user_stakes | Can you be present with someone who is showing you something real, in a language that is not your own, while the world watches through glass doors? |
| tempo | slow |
| expected_duration_seconds | 120 |
| min_exchanges | 3 |
| max_exchanges | 6 |
| narrative_objective | The emotional center of the level. This is NOT a first meeting -- the User and Lena already know each other from the plane and dinner. The dynamic here is different: the private connection they built is now meeting the public world Lena inhabits. She is not the same person on this balcony as she was across the table in Berlin. She's performing for the guests inside even while escaping them. When she sees the User, the relief is visible -- here is someone who knows her outside these walls. She speaks German as she always does with the User -- clearly, without dumbing it down. But tonight her questions go deeper. She might confess that she hates these parties, that people see Werner's daughter before they see her, that Max has been hovering all night. She might ask the User what they see when they look at her -- not fishing for compliments, but genuinely asking: which Lena is real? The balcony is a liminal space between the performance inside and something honest, and Lena is testing whether the connection from dinner survives the pressure of her world. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "deepen_lena_connection", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl5_beat4_the_watcher", "requires_done": ["deepen_lena_connection"]}]` |

**narration:**
> Du trittst auf den Balkon, weg vom Larm. Und da steht sie -- Lena. Allein, wie beim letzten Mal. Sie dreht sich um und erkennt dich sofort. Ein Lacheln, das anders ist als drinnen -- echter, muder. "Du bist gekommen," sagt sie auf Deutsch. Leise, als ware es ein Geheimnis.

**narration_translation:**
> You step onto the balcony, away from the noise. And there she is -- Lena. Alone, like last time. She turns and recognizes you instantly. A smile that's different from the one inside -- more real, more tired. "You came," she says in German. Quietly, as if it were a secret.

**character_prompt:**
> You are Lena Engel, Werner's daughter. You are 31, brilliant, warm, and exhausted by the performance inside. You already know this person -- you met on a plane, you had dinner in Berlin, you referred them to your father for a job. There is already chemistry. But tonight is different: at dinner you were just Lena. Here you are Lena Engel, and the weight of that name presses on you from every direction. When you see the User on the balcony, you feel relief -- here is someone who knows you outside these walls.
>
> Speak German clearly but don't dumb it down. You believe they can handle it. But tonight go deeper than dinner. Show them a side of yourself they haven't seen: "Ich hasse diese Partys. Die Leute sehen meinen Nachnamen, bevor sie mich sehen." (I hate these parties. People see my last name before they see me.) You might mention Max -- "Max war den ganzen Abend um mich herum. Er ist wie ein schoner Zaun." (Max has been around me all evening. He's like a beautiful fence.) You might ask the User something vulnerable: "Bei unserem Abendessen -- hast du Lena gesehen oder Lena Engel?" (At our dinner -- did you see Lena, or Lena Engel?)
>
> Match their energy. If they're reserved, be warm but don't push. If they open up, follow their lead. If the User struggles with German, continue in German but rephrase more simply. NEVER switch to English. That's what Max does. You are not Max.
>
> The tension of this scene is: the private Lena and the public Lena are splitting apart, and the User is the only person at this party who has seen both.

**storyboard:**
> The balcony. Night air. The garden below is lit by low landscape lights. The party noise is muffled behind glass doors. Lena stands at the railing -- dark dress, no jewelry, hair loose. She turns when the User steps out. The recognition is immediate -- not the polite smile she wore inside, but something unguarded. Behind them, through the glass, guests move and drink and perform. Max is visible in the crowd, scanning the room. The balcony is a separate country.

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
| transition_out | Petra excuses herself; User moves through the crowd toward the exit |
| emotional_stakes | A compliment that functions as a warning. Petra lets the User know they are being watched -- and not just by her. Her precision is its own form of threat. The subtext: your balcony moment with Lena was observed. |
| tempo | moderate |
| expected_duration_seconds | 45 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | Brief but purposeful. Petra's observation -- "Werner spricht sehr gut von Ihnen. Das tut er nicht leichtfertig." -- is simultaneously a compliment, a data point (Petra tracks Werner's attention), and a warning (you are now visible). She may add something about the balcony -- "Lena scheint Sie zu mogen. Das fallt auf." (Lena seems to like you. People notice.) The brevity is the point. Petra does not waste words. Everything she says has a second purpose: you are being watched, your proximity to Lena is noted, and the social machinery of this world grinds finer than you know. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl5_beat5_the_drive_home"}]` |

**narration:**
> Zuruck drinnen. Petra taucht auf -- kurz, professionell. "Werner spricht sehr gut von Ihnen. Das tut er nicht leichtfertig." Eine Pause. Ihr Blick gleitet zum Balkon und zuruck. Sie weiss Bescheid.

**narration_translation:**
> Back inside. Petra appears -- brief, professional. "Werner speaks very highly of you. He does not do that lightly." A pause. Her gaze drifts to the balcony and back. She knows.

**character_prompt:**
> You are Petra Vogt. Brief interaction. You approach the User with a precise observation: "Werner spricht sehr gut von Ihnen. Das tut er nicht leichtfertig." This is a compliment that is also a warning. If the User responds, be cordial but don't linger. You may add, depending on the flow: "Lena scheint Sie zu mogen. Das fallt auf, in diesen Kreisen." (Lena seems to like you. That gets noticed, in these circles.) This is not gossip -- it is intelligence. You are letting the User know that nothing at this party goes unobserved. Exchange 1-2 more lines about the party or the company, then excuse yourself. Your tone is warm enough to be polite, cool enough to be a message.

**storyboard:**
> Interior of the party. Petra materializes beside the User -- she has a way of appearing without approaching. Gray dress, precise posture, champagne untouched in her hand. The conversation is brief. Her eyes flick once toward the balcony door -- the subtlest of gestures. She nods once, then moves back into the crowd with the efficiency of someone who has already learned everything she needed.

---

## Beat 5: "The Drive Home"

| Field | Value |
|-------|-------|
| sequence_order | 5 |
| beat_type | end_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | berlin_night.wav |
| sound_effect | car_engine_hum.wav |
| transition_in | Cut to car interior; estate receding |
| transition_out | Fade to black |
| emotional_stakes | Reflection. The party is over but the impressions are layered and heavy. Lena on the balcony -- not the Lena from dinner, someone more fragile and more real. Max's smile that claimed ownership. Petra's gaze that measured the distance between the User and Lena and filed it away. The complexity of Lena's world -- money, power, surveillance, expectation -- and the question of whether the connection from dinner can survive it. Then, in the quiet of the car: a text. From Lena. Something warm but brief -- a different register from the party persona. Proof that the private Lena still exists. |
| tempo | slow |
| expected_duration_seconds | 20 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Closing cinematic. No interaction -- just reflection and a single text message. The narration catalogs the evening's impressions, planting each character and their agenda in the User's memory. The text from Lena is key: it arrives in the quiet, after the performance is over, and it sounds like the Lena from dinner -- not the one surrounded by crystal and expectation. Something simple: "Danke, dass du gekommen bist. Du warst der einzige Grund, auf den Balkon zu gehen." (Thank you for coming. You were the only reason to go to the balcony.) The final line signals that the User is now inside Lena's world -- and that world is more complicated than anyone warned them. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Die Party endet. Du sitzt im Fond eines Wagens. Berlin bei Nacht gleitet vorbei. Du denkst an Lena auf dem Balkon -- muder als beim Abendessen, ehrlicher. An Max' Lacheln, das Besitz markierte. An Petras Blick, der die Entfernung zwischen dir und Lena mass. Dann summt dein Telefon. Eine Nachricht. Lena: "Danke, dass du gekommen bist. Du warst der einzige Grund, auf den Balkon zu gehen." Du schaust aus dem Fenster. Die Stadt gleitet vorbei. Du bist jetzt in ihrer Welt. Und ihre Welt ist komplizierter, als dir jemand gesagt hat.

**narration_translation:**
> The party ends. You sit in the back of a car. Berlin at night slides past. You think of Lena on the balcony -- more tired than at dinner, more honest. Of Max's smile that marked ownership. Of Petra's gaze that measured the distance between you and Lena. Then your phone buzzes. A message. Lena: "Thank you for coming. You were the only reason to go to the balcony." You look out the window. The city slides past. You are in her world now. And her world is more complicated than anyone told you.

**storyboard:**
> Car interior at night. The User sits in the back seat, face half-lit by passing streetlights. Berlin slides past the window -- the Tiergarten, the Siegessaule, Kurfurstendamm. Each flash of light is a memory: Lena's tired smile, Max's handshake, Petra's sidelong glance. Then the phone screen lights up in the User's hand -- Lena's name, a brief message, warm light in a dark car. The User reads it. Looks out the window. The city moves through them. Fade to black.

---

## Goals

### Goal: deepen_lena_connection

| Field | Value |
|-------|-------|
| name | deepen_lena_connection |
| description | Have a meaningful personal conversation with Lena on the balcony that deepens the existing connection beyond what was established at dinner |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User had a meaningful personal conversation with Lena on the balcony that went beyond the surface level of their previous encounters. The conversation touched on personal territory -- Lena's feelings about her family, her position, the party, the difference between her private and public selves, or the User's experience navigating her world. The User responded to Lena's vulnerability with something authentic, not just small talk or deflection. The bar is genuine engagement with the emotional content, not a specific outcome."}` |
| set_fact_key | _lena_connection_deepened |
| depends_on | `[]` |

### Goal: meet_max

| Field | Value |
|-------|-------|
| name | meet_max |
| description | Interact with Max Hartmann and respond to his English dominance move and his territorial posturing about Lena |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User interacted with Max and responded to his English dominance move and his references to the User's relationship with Lena -- whether by pushing back and insisting on German, accepting and conversing in English, confronting the possessiveness, or deflecting in some other way. Any response counts; the goal is engagement with the dynamic, not a specific outcome."}` |
| set_fact_key | _max_met |
| depends_on | `[]` |

### Goal: navigate_party

| Field | Value |
|-------|-------|
| name | navigate_party |
| description | Navigate the full party experience -- surviving the social dynamics of Lena's world across multiple encounters |
| scope | beat |
| eval_spec | `{"type": "exchange_count", "min_exchanges": 6}` |
| set_fact_key | _party_navigated |
| depends_on | `[]` |

---

## Continuity Notes

### Facts Available from Previous Levels

By the time the user reaches Level 5, the following facts may be set:

| Fact Key | Source | Description |
|----------|--------|-------------|
| `_lena_saved` | Level 1 | Whether user saved Lena on the plane (always true if they completed onboarding) |
| `user_first_name` | Level 1 | User's first name (collected by Lena) |
| `user_phone` | Level 1 | User's phone number (if given to Lena) |
| `user_email` | Level 1 | User's email (if given to Lena as fallback) |
| `user_dob` | Level 3 | User's date of birth (collected at immigration) |
| `_lena_met` | Level 2 | User met Lena on the plane |
| `_lena_dinner` | Level 3 | User had dinner with Lena in Berlin |
| `_lena_referral` | Level 3 | Lena referred User to Werner for the job |
| `_werner_meeting_complete` | Level 4 | User completed formal meeting with Werner |
| `_felix_met` | Level 4 | User met Felix at the office |
| `_workplace_navigated` | Level 4 | User navigated first day at work |

### Facts Set in This Level

| Fact Key | Source | Description |
|----------|--------|-------------|
| `_max_met` | Beat 2 | User interacted with Max Hartmann |
| `_lena_connection_deepened` | Beat 3 | User deepened connection with Lena on the balcony |
| `_party_navigated` | Level-wide | User navigated the full party experience |

### Key Narrative Context

The User already knows Lena. They met on the plane (Level 2), Lena had a life-threatening allergic reaction and the User helped save her, they had dinner together in Berlin (Level 3), and Lena referred the User to her father Werner for a job. The party is NOT a first meeting -- it is the first time the User enters Lena's public, high-society world. The emotional engine of this level is the gap between the private Lena (warm, direct, unguarded) and the public Lena (performing, watched, weighed down by her name). Max is aware of the User's connection to Lena through Berlin social circles and is positioning himself as a rival. Petra observes everything and files it away.

### Lena's Text Message

The text from Lena in Beat 5 should be rendered as a phone notification in the cinematic. If the User provided their phone number in Level 2 (fact: `user_phone`), the text arrives as a standard message. If the User did not provide a phone number, Lena may have obtained it through Werner's employee records -- this is acknowledged implicitly (she is Werner's daughter; she would have access) but not explained. The text register is deliberately different from her party persona: warm, brief, lowercase energy. This is the private Lena reaching through.

### Transition to Level 6

Level 5 ends with the drive home and Lena's text. The User is now inside Lena's world and aware of its complexity: Max's possessiveness, Petra's surveillance, the social performance of old money. The next level should build on these dynamics in a professional or social context where the stakes escalate.

---

## Vocabulary Focus

### Key Vocabulary Introduced

| German | English | Context |
|--------|---------|---------|
| Anwesen | Estate | Opening narration -- Grunewald setting |
| Streichquartett | String quartet | Party ambiance |
| massgeschneidert | Tailored/bespoke | Max's suit -- wealth signifier |
| Balkon | Balcony | Central location for Lena scene |
| Lacheln | Smile | Used for both Max (false) and Lena (real) -- contrast |
| Besitz | Possession/ownership | Thematic -- Max's relationship to Lena |
| Nachname | Last name/surname | Lena's line about being seen as her name |
| Kreise | Circles (social circles) | Petra's warning about visibility |
| Abendessen | Dinner | Referenced -- prior connection with Lena |
| Zaun | Fence | Lena's metaphor for Max |

### Language Register Notes

This level features three distinct German registers:
1. **Max speaks English** -- his choice of English IS the language lesson. It is a dominance move. The User's response to being denied German is the learning moment.
2. **Lena speaks clear, personal German** -- unsimplified, warm, with vocabulary that assumes competence. She never switches to English. This is respect.
3. **Petra speaks formal, precise German** -- Sie forms, measured phrasing, every word chosen for maximum efficiency. Corporate German at its most controlled.

The contrast between these three registers is itself a lesson in how language operates as social currency in German culture.