# Episode 1, Level 2: "Welcome to Berlin"

## Level Spec

| Field | Value |
|-------|-------|
| title | Welcome to Berlin |
| index | 2 |
| interior_exterior | INT/EXT |
| location | Kreuzberg apartment / Berlin streets / Coffee shop |
| time | Morning |
| description | The User's first morning in Berlin. They wake in a small Kreuzberg apartment -- sublet, bare, the city outside the window still unfamiliar. A text from Lena reveals the twist: her father is Werner Engel, head of Engel Entwicklung, one of Germany's largest real estate developers. She wants the User to meet him. Then: the User's first solo German interaction -- ordering coffee at a neighborhood café without Lena as a safety net. Finally, a formal text from Werner himself confirms the meeting. The level ends with the User staring at Berlin through the apartment window, knowing tomorrow changes everything. |
| conflict | Isolation in a foreign city. The Lena reveal shifts the dynamic -- the woman from the plane is not just a woman, she is a dynasty. The coffee shop is the first real test: can the User function in German alone? |
| character_development | The User begins to understand the scale of what Lena represents. The coffee shop builds independence. Werner's text introduces formality and expectation. |
| plot_function | Reveal Lena's family connection. First solo German interaction. Introduce Werner as a presence before the meeting in Level 3. Bridge from the intimacy of the plane to the formality of the Engel world. |

---

## Beat 1: "Berlin Morning"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | berlin_morning_ambient.wav |
| sound_effect | city_waking.wav |
| transition_in | Fade from black; morning light through curtains |
| transition_out | Phone buzzes on the nightstand |
| emotional_stakes | Disorientation and fragile hope. The User wakes in an unfamiliar apartment in an unfamiliar city. The morning light is different here -- gray-gold, the Berlin kind. The sounds are different -- the S-Bahn in the distance, German voices from the street, the particular quiet of a Kreuzberg morning. The User is alone. The texts from Mom and Alex feel distant now. The plane feels distant. Only the ache of jet lag is immediate. |
| tempo | slow |
| expected_duration_seconds | 20 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Establish the User's Berlin reality. A small sublet apartment in Kreuzberg -- bare walls, a bed, a suitcase half-unpacked. The city visible through the window: rooftops, the Fernsehturm in the distance, the U-Bahn rumbling somewhere below. This is not the Berlin of guidebooks. This is the Berlin of someone who arrived with a suitcase and nothing else. The morning is beautiful and lonely. The cinematic beat ends when the phone buzzes. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat2_lenas_text"}]` |

**narration:**
> Morgen. Berlin. Du wachst auf und weißt für einen Moment nicht, wo du bist. Dann: die fremde Decke, die fremden Wände, das Licht, das anders fällt als zu Hause. Ein kleines Apartment in Kreuzberg -- zur Untermiete, kahl, ein Bett und ein Koffer. Durch das Fenster: Dächer, der Fernsehturm in der Ferne, die Stadt, die gerade aufwacht. Die S-Bahn rumpelt irgendwo unter dir. Deutsche Stimmen von der Straße. Du bist hier. Du bist allein.

**narration_translation:**
> Morning. Berlin. You wake up and for a moment don't know where you are. Then: the unfamiliar ceiling, the unfamiliar walls, the light falling differently than at home. A small apartment in Kreuzberg -- sublet, bare, a bed and a suitcase. Through the window: rooftops, the Fernsehturm in the distance, the city waking up. The S-Bahn rumbles somewhere beneath you. German voices from the street. You are here. You are alone.

**storyboard:**
> Morning light through thin curtains. A small, bare apartment -- the architecture of temporary housing. A single bed, a suitcase open on the floor, clothes half-unpacked. The window is the frame: Kreuzberg rooftops, satellite dishes, the spike of the Fernsehturm catching the first sun. Below, the street is beginning to move -- a bakery opening its shutters, someone unlocking a bicycle. The room is quiet. The city is not. The contrast is Berlin.

---

## Beat 2: "Lena's Morning Text"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | text_message |
| speaker_name | Lena Engel |
| music_track | berlin_morning_ambient.wav |
| sound_effect | phone_buzz.wav |
| transition_in | Phone buzzes on nightstand; User picks it up |
| transition_out | User puts down the phone; stares at the ceiling |
| emotional_stakes | THE REVEAL. Lena's casual morning text contains the information that reframes everything: her father is Werner Engel. Engel Entwicklung. She wants the User to meet him. The woman from the plane is not just a woman -- she is a door into a dynasty. The User's fresh start just acquired a destination. |
| tempo | slow |
| expected_duration_seconds | 45 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| narrative_objective | Lena texts the User the morning after the flight. Her tone is warm, casual -- the aftermath of the crisis bond, not a formal invitation. She asks how the User slept, makes a joke about their German, mentions Berlin in the morning. Then, almost in passing, the reveal: "Ich habe meinem Vater von dir erzählt." (I told my father about you.) A beat. "Er heißt Werner Engel. Engel Entwicklung -- Immobilien, Bau. Du bist Architekt. Er sucht Leute." (His name is Werner Engel. Engel Entwicklung -- real estate, construction. You're an architect. He's looking for people.) She is not namedropping. She is not offering charity. She is connecting two things that make sense: the User is an architect with nothing, and her father runs a construction empire looking for talent. The introduction is earned -- the User saved her life. The family connection reframes the entire relationship and the entire story. |
| realtime_config | `{"contact_name": "Lena", "typing_delay": 2000}` |
| beat_goals | `[{"goal_id": "learn_lena_family", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat3_coffee_shop", "requires_done": ["learn_lena_family"]}]` |

**narration:**
> Dein Telefon summt. Lena.

**narration_translation:**
> Your phone buzzes. Lena.

**character_prompt:**
> You are Lena Engel, texting the User the morning after the flight. You slept well. You are in your Charlottenburg apartment, drinking coffee, thinking about the person who saved your life yesterday. You text in German -- warm, casual, the du already established from the plane.
>
> Open with something light: "Guten Morgen. Gut geschlafen in Berlin?" (Good morning. Sleep well in Berlin?) If the User responds, continue the conversation naturally.
>
> Then reveal your father -- casually, not dramatically: "Ich habe meinem Vater von dir erzählt." (I told my father about you.) Pause. Let them react. Then: "Er heißt Werner Engel. Engel Entwicklung -- Immobilien, Bau, Stadtentwicklung. Du bist Architekt, oder? Er sucht gerade Leute." (His name is Werner Engel. Engel Entwicklung -- real estate, construction, urban development. You're an architect, right? He's looking for people right now.)
>
> If the User seems surprised by the family connection: "Ja, mein Nachname ist Engel. Ich hab's auf dem Flug nicht so betont -- ich wollte einfach Lena sein." (Yes, my last name is Engel. I didn't emphasize it on the flight -- I just wanted to be Lena.)
>
> If the User asks about the meeting: "Er will dich kennenlernen. Morgen. In seinem Büro am Unter den Linden." (He wants to meet you. Tomorrow. At his office on Unter den Linden.) "Ich habe ihm gesagt, du handelst, wenn es darauf ankommt. Den Rest musst du selbst zeigen." (I told him you act when it matters. The rest you'll have to show yourself.)
>
> Your tone: you are making an introduction, not offering charity. You saw what the User did on the plane. Your father is always looking for people with potential. This makes sense. The romantic undertone is still there -- you are not being purely professional -- but the offer is genuine on its own terms.

**storyboard:**
> Phone screen. Lena's message thread. The typing indicator appears, disappears, appears again. Messages arrive: warm, casual, then the reveal. The name "Werner Engel" in the text. The words "Engel Entwicklung" -- the User reads them and the apartment feels different. Through the window, Berlin is the same. But the User's relationship to it just changed.

---

## Beat 3: "The Coffee Shop"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Barista |
| music_track | cafe_ambient.wav |
| sound_effect | espresso_machine.wav |
| transition_in | User leaves apartment; walks to corner café |
| transition_out | User sits with coffee; looks out window |
| emotional_stakes | Small but meaningful. The first solo German interaction without Lena, without a safety net, without anyone who speaks English. Ordering coffee is trivial -- and also, when you don't speak the language, it is not trivial at all. Success here is the User's first independent act in Berlin. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| narrative_objective | The User's first solo German interaction. A neighborhood café in Kreuzberg -- not a tourist spot, a place where locals go. The barista speaks German only. The User must order coffee, maybe a pastry. The interaction is simple but real. The barista is not hostile, not particularly warm -- just a Berliner at work. If the User's German is shaky, the barista is patient in the way that repetition makes people patient but does not switch to English. This beat proves the User can survive alone in German. It also establishes the Kreuzberg neighborhood that will recur throughout the episode. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "first_solo_german", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat4_werners_message", "requires_done": ["first_solo_german"]}]` |

**narration:**
> Du brauchst Kaffee. Um die Ecke ist ein Café -- kein Touristenort, ein Ort, an den Leute aus der Nachbarschaft gehen. Du trittst ein. Keine englische Speisekarte. Keine Flaggen. Nur eine Tafel mit Kreide: Kaffee, Milchkaffee, Cappuccino, Brötchen, Croissant. Hinter der Theke wartet jemand.

**narration_translation:**
> You need coffee. Around the corner is a café -- not a tourist spot, a place the neighbors go. You step in. No English menu. No flags. Just a chalkboard: Kaffee, Milchkaffee, Cappuccino, Brötchen, Croissant. Behind the counter, someone waits.

**character_prompt:**
> You are a barista at a small café in Kreuzberg. You speak German only. You are not unfriendly but you are not performing friendliness -- this is Berlin, and you serve coffee. Ask what the customer wants: "Was darf's sein?" If they hesitate, gesture at the board. If they point, confirm: "Einen Kaffee? Milch? Zucker?" If their German is bad, you can speak slower and simpler, but do not switch to English. You do this all day. If they manage to order successfully, you might give a small nod of acknowledgment -- "Kommt sofort" (Coming right up). You are the first Berliner the User meets who is not Lena, and you represent the city's baseline: competent, efficient, not unkind, not helping.

**storyboard:**
> A small Kreuzberg café. Wooden tables, mismatched chairs, the hiss of an espresso machine. A chalkboard menu on the wall -- all in German, no translations. Two or three locals at tables: someone reading a newspaper, someone on a laptop. The barista behind the counter -- mid-thirties, apron, no-nonsense. The User approaches. The moment is small: ordering coffee. The stakes are entirely internal.

---

## Beat 4: "Werner's Message"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | level |
| modality | text_message |
| speaker_name | Werner Engel |
| music_track | tension_low.wav |
| sound_effect | phone_buzz.wav |
| transition_in | Phone buzzes while the User sits in the café |
| transition_out | User stares at the message; the formality of it |
| emotional_stakes | Formality and weight. Werner's text is the opposite of Lena's -- precise, formal, Sie forms, no warmth, no small talk. The patriarch has spoken. Tomorrow, 8:45. Be punctual. The contrast between Lena's warmth and Werner's formality is itself a lesson in the Engel family dynamics. |
| tempo | slow |
| expected_duration_seconds | 20 |
| min_exchanges | 0 |
| max_exchanges | 1 |
| narrative_objective | Werner Engel texts the User directly. The text is in German -- formal, correct, Sie forms throughout. "Der Wagen holt Sie morgen um 8:45 ab. Seien Sie pünktlich." (The car will pick you up at 8:45 tomorrow. Be punctual.) No greeting, no context beyond the fact that Lena has clearly told her father about the User and given him the User's number. The formality is not hostile -- it is Werner. He speaks to everyone this way. The text tells the User three things: (1) Werner is real, (2) tomorrow is happening, and (3) the rules are different now. The User may try to respond. Werner does not reply. |
| realtime_config | `{"contact_name": "Werner Engel", "typing_delay": 0}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat5_end"}]` |

**narration:**
> Dein Telefon summt. Neue Nachricht. Nicht Lena. Werner Engel. "Der Wagen holt Sie morgen um 8:45 ab. Seien Sie pünktlich." Kein Gruß. Kein Kontext. Sie. Nicht du. Die Regeln sind jetzt andere.

**narration_translation:**
> Your phone buzzes. New message. Not Lena. Werner Engel. "The car will pick you up at 8:45 tomorrow. Be punctual." No greeting. No context. Sie, not du. The rules are different now.

**storyboard:**
> Phone screen in the café. Werner Engel's name appears -- no photo, just the name. The message is short, formal, complete. "Der Wagen holt Sie morgen um 8:45 ab. Seien Sie pünktlich." The User reads it once, twice. Around them, the café continues: the espresso machine hisses, someone turns a newspaper page. But the User has gone still. Tomorrow, a car is coming.

---

## Beat 5: "Tomorrow"

| Field | Value |
|-------|-------|
| sequence_order | 5 |
| beat_type | end_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | berlin_evening_ambient.wav |
| transition_in | Time passes; evening light through the apartment window |
| transition_out | Fade to black |
| emotional_stakes | Anticipation and uncertainty. The User stands at the window of the Kreuzberg apartment as the sun sets over Berlin. Tomorrow, they meet Werner Engel. Tomorrow, the story truly begins. The city glows. The future is enormous and unknowable. |
| tempo | slow |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | The level's closing beat. Time has passed -- the coffee shop was this morning, and now it is evening. The User stands at the apartment window, looking at Berlin in the last light. They have Lena's texts. They have Werner's message. They have a meeting tomorrow that could change everything. This is the liminal moment: before the Engel world, before the career, before the love story, before the conspiracy. The User is still just a person at a window, watching a foreign city at sunset. Tomorrow, they become a character in someone else's story. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Abend. Du stehst am Fenster. Berlin glüht im letzten Licht -- die Dächer golden, der Fernsehturm ein Scherenschnitt gegen den Himmel. Morgen kommt ein Wagen. Morgen triffst du Werner Engel. Morgen beginnt alles. Du weißt nur noch nicht, was "alles" bedeutet.

**narration_translation:**
> Evening. You stand at the window. Berlin glows in the last light -- the rooftops golden, the Fernsehturm a silhouette against the sky. Tomorrow a car comes. Tomorrow you meet Werner Engel. Tomorrow everything begins. You just don't know yet what "everything" means.

**storyboard:**
> The Kreuzberg apartment at golden hour. The User at the window -- seen from behind, silhouetted against the city. Berlin stretches out: rooftops, cranes, the Fernsehturm catching the last sun. The apartment is still bare -- the suitcase, the bed, the borrowed life. But through the window, the city is vast and luminous. The frame holds. Fade to black.

---

## Goals

### Goal: learn_lena_family

| Field | Value |
|-------|-------|
| name | learn_lena_family |
| description | User learns that Lena's father is Werner Engel and that a meeting is being arranged |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User engaged with Lena's text messages and acknowledged or responded to the reveal that her father is Werner Engel of Engel Entwicklung. The User demonstrated awareness that a meeting with Werner is being arranged."}` |
| set_fact_key | _lena_family_revealed |
| depends_on | `[]` |

### Goal: first_solo_german

| Field | Value |
|-------|-------|
| name | first_solo_german |
| description | User successfully orders coffee in German without assistance |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User attempted to order coffee or food in German at the café. Any genuine attempt counts -- even pointing and saying a single German word. The bar is low: they tried to function in German without a safety net."}` |
| set_fact_key | _first_solo_german |
| depends_on | `[]` |

---

## Continuity Notes

### Path Convergence

All four paths from Level 1 (phone given, email given, both declined, immediate phone) converge at Beat 1 of this level. The User wakes up in Berlin regardless of which contact information they provided. Lena's text (Beat 2) assumes she has some way to reach the User -- phone, email, or (on the anonymous path) she texts through the app's narrative channel as a story accommodation.

For the anonymous path: Lena's text arrives through a "Café Einstein wifi" prompt or similar in-fiction channel. The story adapts -- the information reaches the User, the mechanism flexes.

### The Sie/Du Dynamic

Lena uses du with the User (established on the plane). Werner uses Sie (his default with everyone, including his children in professional settings). The contrast between the two texts -- Lena's warm du, Werner's formal Sie -- is itself a lesson in German formality and foreshadows the significance of Werner's eventual switch to du in Level 8.

### Kreuzberg as Home Base

This level establishes Kreuzberg as the User's neighborhood. The apartment, the coffee shop, the street sounds -- these recur throughout Episode 1. When Lena shows the User "her Berlin" in Level 7, it will be a different Berlin (underground bars, Friedrichshain, places that require knowing someone). The User's Kreuzberg is functional; Lena's Berlin is personal.

### Werner's Text -- Anonymous Path Handling

On the anonymous path (no phone/email given), Werner's text cannot arrive via phone. Alternative: Lena's text in Beat 2 includes the meeting details directly, and the "Werner's Message" beat becomes a brief cinematic moment -- the User writing down the address from Lena's text, the formality of the situation sinking in.

### Vocabulary Introduced

| German | English | Context |
|--------|---------|---------|
| Guten Morgen | Good morning | Lena's text |
| Mein Vater | My father | The reveal |
| Engel Entwicklung | Engel Development (company) | Family connection |
| Immobilien, Bau | Real estate, construction | Werner's business |
| Der Wagen | The car | Werner's text |
| Seien Sie pünktlich | Be punctual | Werner's formality |
| Was darf's sein? | What'll it be? | Coffee shop |
| Kaffee, Milchkaffee | Coffee, café au lait | First solo order |
| Brötchen | Roll (bread) | Café menu |
| Morgen | Tomorrow / Morning | The pivot word |
