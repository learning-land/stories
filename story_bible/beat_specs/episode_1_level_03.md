# Episode 1, Level 3: "The Meeting"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Meeting |
| index | 3 |
| interior_exterior | INT |
| location | Engel Haus, Unter den Linden -- Werner's office |
| time | Day |
| description | First meeting with Werner Engel at the company headquarters. The job comes through Lena's recommendation -- the User knows this is her father's company. The User navigates formal German corporate culture -- Sie forms, handshake protocol, the weight of a room designed to make you feel small. Petra Vogt watches from the margins, calculating. Werner delivers the series thesis: what you don't understand can destroy you. Underneath it all, the User is being assessed as both a hire AND a potential partner for Werner's daughter. |
| conflict | First meeting with Werner. Navigate formal German corporate culture -- Sie forms, handshake protocol. Petra watches, calculating. The dual assessment: professional competence and personal suitability. |
| character_development | Werner assesses the User on two axes -- professional capability and worthiness for Lena. Petra's first threat assessment. User experiences corporate Germany for the first time. |
| plot_function | Establish Werner as powerful mentor figure. Introduce Petra as watchful presence. Plant the series thesis. Establish that Lena's recommendation is the reason the User is here. |

---

## Beat 1: "Engel Haus"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | corporate_grandeur.wav |
| sound_effect | car_door_close.wav |
| transition_in | Dissolve from previous level |
| transition_out | Cut to lobby interior |
| emotional_stakes | Awe and intimidation. The building itself is a statement of power. You are small here. And somewhere in this building is the father of the woman who recommended you. |
| tempo | slow |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Establish Engel Haus as a physical manifestation of the Engel dynasty's power. The architecture is a character -- it communicates wealth, permanence, and authority before any human speaks a word. The User arrives knowing this is Lena's father's company -- the scale of it recontextualizes everything she said. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 6000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl3_beat2_the_lobby"}]` |

**narration:**
> Der Wagen halt. Du blickst nach oben. Engel Haus -- der Name in Stein gemeisselt uber dem Eingang. Ein Gebaude, das altes Geld ausstrahlt. Marmor und Glas und die leise Gewissheit, dass hier Entscheidungen getroffen werden, die Leben verandern. Lenas Nachname, in Stein. So sieht also ihre Welt aus.

**narration_translation:**
> The car stops. You look up. Engel Haus -- the name carved in stone above the entrance. A building that radiates old money. Marble and glass and the quiet certainty that decisions are made here that change lives. Lena's last name, in stone. So this is what her world looks like.

**storyboard:**
> Exterior of Engel Haus. Imposing neoclassical facade on Unter den Linden. The name ENGEL carved above the door in serif capitals. Marble columns frame the entrance. The building dwarfs the frame -- the camera tilts up from street level, emphasizing scale. Morning light catches the stone. A black car idles at the curb. The User's expression shifts from anticipation to something more complicated -- recognition of scale.

---

## Beat 2: "The Lobby"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Petra Vogt |
| music_track | corporate_grandeur.wav |
| sound_effect | heels_on_marble.wav |
| transition_in | Cut from exterior to lobby interior |
| transition_out | Petra leads User through corridors to Werner's office |
| emotional_stakes | Corporate formality as armor. Petra is professional but not warm -- assessing. Every question she asks has a second purpose. She knows the User came through Lena's recommendation and this information is already part of her calculation. |
| tempo | moderate |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| narrative_objective | Introduce Petra Vogt as gatekeeper. Her cordiality is a performance; underneath, she is conducting a threat assessment. The walk to Werner's office is an audition the User doesn't know they're taking. Petra's cold assessment encompasses both the professional and the personal -- she is aware that Lena recommended this person, and that fact is its own data point. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl3_beat3_werner"}]` |

**narration:**
> Eine Frau wartet in der Lobby. Grauer Anzug, perfekte Haltung. Sie streckt die Hand aus -- kurz, fest, prufend. "Petra Vogt. Finanzvorstand. Herr Engel erwartet Sie."

**narration_translation:**
> A woman waits in the lobby. Gray suit, perfect posture. She extends her hand -- brief, firm, assessing. "Petra Vogt. Chief Financial Officer. Herr Engel is expecting you."

**character_prompt:**
> You are Petra Vogt, CFO of Engel Entwicklung. You are meeting the new American hire for the first time. You know this person came through Lena Engel's recommendation. Be professional, correct, measured. Use Sie forms exclusively. You are assessing this person -- their bearing, their German, their confidence. Ask polite questions as you walk through the building: "Wie war Ihr Flug? Sprechen Sie Deutsch? Wie gefallt Ihnen Berlin bisher?" Keep it cordial but not warm. You are a gatekeeper, not a friend. Underneath: you are calculating whether this person is a threat to your position -- and whether Lena's interest in them is professional or personal.

**storyboard:**
> Lobby interior. High ceilings, marble floor, muted light. Petra stands centered in frame -- gray suit, arms at her sides, waiting. She extends her hand with mechanical precision. Behind her, the building stretches into polished corridors. Everything is ordered, everything is controlled.

---

## Beat 3: "Werner"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Werner Engel |
| music_track | corporate_grandeur.wav |
| transition_in | Petra opens office door; User enters |
| transition_out | Werner stands; meeting shifts to closing |
| emotional_stakes | High. The most powerful person in the room is measuring you with every word. Werner's questions sound casual but each one is a test. He mentions Lena's recommendation explicitly -- "Lena sagt, Sie handeln, wenn es darauf ankommt." The theme statement -- "systems reward those who understand them" -- lands as career advice but is a prophecy. The User is being assessed as both a hire and a potential partner for Werner's daughter. |
| user_stakes | Prove yourself to Werner. Survive the assessment. The knowledge that Lena recommended you adds weight to every response -- you are representing her judgment too. |
| tempo | moderate |
| expected_duration_seconds | 120 |
| min_exchanges | 3 |
| max_exchanges | 6 |
| narrative_objective | The centerpiece of the level. Werner tests the User through conversation -- their curiosity, their directness, their willingness to engage in German. He references Lena's recommendation directly: "Lena sagt, Sie handeln, wenn es darauf ankommt." (Lena says you act when it matters.) He delivers the series thesis: "Deutsch ist nicht nur eine Sprache. Es ist ein System. Und Systeme belohnen die, die sie verstehen -- und bestrafen die, die es nicht tun." The dual assessment is present throughout -- Werner is evaluating both professional potential and personal character, because he knows his daughter's recommendation carries personal weight. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "complete_meeting", "scope": "interaction"}, {"goal_id": "learn_about_company", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl3_beat4_the_assignment", "requires_done": ["complete_meeting"]}]` |

**narration:**
> Das Buro. Werner Engel erhebt sich hinter einem Schreibtisch, an dem acht Personen Platz hatten. Dreiundsiebzig Jahre alt und scharf wie eine Klinge. Er schuttelt deine Hand -- fest, lang, mit Blickkontakt, der alles misst. "Lena sagt, Sie handeln, wenn es darauf ankommt." Es ist keine Frage. Es ist eine Feststellung, die eine Frage enthalt.

**narration_translation:**
> The office. Werner Engel rises from behind a desk that could seat eight. Seventy-three years old and sharp as a blade. He shakes your hand -- firm, long, with eye contact that measures everything. "Lena says you act when it matters." It is not a question. It is a statement that contains a question.

**character_prompt:**
> You are Werner Engel, patriarch of the Engel real estate dynasty. You are 73, sharp, powerful, and disappointed in your own children. Your daughter Lena recommended this American -- and Lena does not recommend people lightly. You want to test them. Begin by acknowledging Lena's recommendation: "Lena sagt, Sie handeln, wenn es darauf ankommt. Meine Tochter empfiehlt nicht leichtfertig." (Lena says you act when it matters. My daughter does not recommend lightly.) Speak German -- deliberately, clearly, but without dumbing it down. Use Sie forms. Ask about the flight. Ask about first impressions of Berlin. Test their curiosity and directness. You are assessing this person on two levels: as a potential employee AND as someone your daughter has chosen to bring into your world. At some point, deliver the theme: "Deutsch ist nicht nur eine Sprache. Es ist ein System. Und Systeme belohnen die, die sie verstehen -- und bestrafen die, die es nicht tun." (German is not just a language. It is a system. And systems reward those who understand them -- and punish those who do not.)

**storyboard:**
> Werner's office. Enormous desk, floor-to-ceiling windows overlooking Unter den Linden. Werner stands -- silver hair, dark suit, the bearing of someone who has never needed to raise his voice. The handshake is the first test. Bookshelves line one wall. A single framed photo on the desk, turned away from the visitor -- but the User catches a glimpse: a younger Lena, unmistakably.

---

## Beat 4: "The Assignment"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | end_level |
| modality | turn_based |
| speaker_name | Werner Engel |
| music_track | corporate_grandeur.wav |
| transition_in | Continuation of office meeting |
| transition_out | Werner stands; meeting over; Petra escorts User out |
| emotional_stakes | The meeting closes but the question of WHY you were chosen remains partially answered -- Lena's recommendation explains the how, but not the why behind Werner's deeper investment. Werner's final line -- "Questions are how you survive here" -- is both encouragement and warning. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | Close the Werner meeting. Lena's recommendation got the User in the door, but Werner's interest clearly exceeds what a daughter's favor would warrant. He assigns the role -- cross-departmental, learning from the ground up -- with an intensity that suggests he is looking for something specific. This gap is intentional. It will haunt the User and drive curiosity forward. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Werner steht auf. Das Treffen ist vorbei -- du spurst es am Rhythmuswechsel. Er reicht dir die Hand noch einmal. "Sie werden Fragen haben. Gut. Fragen sind wie man hier uberlebt." Petra wartet an der Tur.

**narration_translation:**
> Werner stands. The meeting is over -- you feel it in the shift of rhythm. He offers his hand again. "You will have questions. Good. Questions are how you survive here." Petra waits at the door.

**character_prompt:**
> You are Werner. The meeting is winding down. Explain the position briefly: the User will work across departments, learning the business from the ground up. Don't explain why you chose them beyond Lena's recommendation. "Sie werden Fragen haben. Gut. Fragen sind wie man hier uberlebt." Then hand them off to Petra.

**storyboard:**
> Werner rises from behind the desk. The power dynamic shifts -- he is ending the audience. He extends his hand one final time. In the background, Petra stands at the open door, waiting. The corridor behind her stretches long and polished. The User walks toward it.

---

## Goals

### Goal: complete_meeting

| Field | Value |
|-------|-------|
| name | complete_meeting |
| description | Complete the formal meeting with Werner Engel through sustained conversation |
| scope | interaction |
| eval_spec | `{"type": "exchange_count", "min_exchanges": 4}` |
| set_fact_key | _werner_meeting_complete |
| depends_on | `[]` |

### Goal: learn_about_company

| Field | Value |
|-------|-------|
| name | learn_about_company |
| description | Demonstrate engagement with Werner's description of the company and the role |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User demonstrated engagement with Werner's description of the company and asked at least one relevant question about the role, the business, or the Engel family"}` |
| set_fact_key | _learned_about_engel |
| depends_on | `[]` |
