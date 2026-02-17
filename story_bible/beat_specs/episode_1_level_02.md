# Episode 1, Level 2: "The Flight"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Flight |
| index | 2 |
| interior_exterior | INT |
| location | Commercial airplane, mid-flight |
| time | Day |
| description | One week before the arrest. The user is on a flight to Berlin. They meet Maya Leitner, an Austrian journalist in the adjacent seat. She speaks German naturally -- when she realizes the User barely speaks German, she switches to accented English out of warmth and accommodation. When Maya has a severe allergic reaction, the user must communicate with a German-speaking flight attendant to save her life. The crisis forges a bond between two outsiders -- one by culture, one by class. Maya asks for the user's name, then their phone number. |
| conflict | Maya has a severe allergic reaction. The user must communicate with the flight attendant in German to get help. First real language barrier under life-or-death pressure. |
| character_development | The user is revealed as someone who acts under pressure despite inadequacy. Maya is established as genuine and connected to Berlin -- an Austrian from Leoben, Styria, who made her own way as a journalist. The bond formed here is earned through shared crisis and mutual outsider status, not small talk. |
| plot_function | First real German interaction under pressure. Name collection (Maya asks after emergency). Phone number first ask. Establishes Maya as a recurring character and emotional anchor -- a fellow outsider who becomes a friend. Business integration: name and phone collection through organic narrative moments. |

---

## Beat 1: "Seat 14A"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Maya |
| music_track | airplane_ambient.wav |
| transition_in | Dissolve from title card to cabin interior |
| transition_out | Cut to close-up of Maya's face |
| emotional_stakes | Low. A moment of connection with a stranger. The calm before the storm. The user is nervous but hopeful -- this is a fresh start. |
| tempo | slow |
| expected_duration_seconds | 30 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Establish Maya as genuine and perceptive. She speaks German naturally, then switches to English when she reads the User's nervousness -- accommodation, not condescension. Two outsiders meeting: one by culture (the User), one by class (Maya, the steelworker's daughter from a small Alpine town). Build the baseline of normalcy so the crisis that follows hits harder. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat2_the_reaction"}]` |

**narration:**
> The cabin hums. Seat 14A -- window. You stare out at the clouds, trying to remember why this felt like a good idea. Beside you, a woman is reading something on her phone. She glances over, catches you watching the wing nervously, and smiles. "Erstes Mal nach Berlin?" She speaks German naturally -- a Styrian lilt softening the consonants. You fumble something back and she reads it instantly: the deer-in-headlights look of someone who barely speaks the language. Her expression warms. She switches to English without making it a thing. "First time to Berlin? Me, I never get tired of landing there."

**narration_translation:**
> (Erstes Mal nach Berlin? = First time to Berlin?)

**storyboard:**
> Airplane cabin. Natural light through oval windows casting warm rectangles on the seats. Maya in seat 14B, phone in hand, light brown hair, easy smile. She's dressed practically but with care -- a journalist from a small Austrian town who made her own way. The cabin is half-full, mid-afternoon light.

---

## Beat 2: "The Reaction"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | heartbeat_tension.wav |
| sound_effect | labored_breathing.wav |
| transition_in | Cut to close-up of Maya's face; audio shifts to heartbeat |
| transition_out | Hold -- player must act |
| emotional_stakes | Sudden escalation. Life-or-death. The first real stakes in the story. Everything changes in seconds. |
| tempo | fast |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Force urgency. Transition from calm to crisis. The user MUST act. This beat exists to create the emotional pressure that makes Beat 3's German interaction feel necessary rather than academic. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 4000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat3_hilfe_bitte"}]` |

**narration:**
> Something changes. Maya's hand goes to her throat. Her breathing shifts -- shorter, labored. Her eyes widen. She tries to speak but the words come out strangled. She gestures at her bag under the seat ahead -- frantic, desperate. Her face is swelling. This is happening fast.

**narration_translation:**
> (Same -- narrated in English.)

**storyboard:**
> Close on Maya. Swelling visible. Panic in her eyes. Her hand reaching under the seat ahead for her bag -- she can't reach it. A flight attendant is visible down the aisle, back turned, attending to another passenger. The cabin lighting shifts subtly cooler. Audio narrows to heartbeat and labored breathing.

---

## Beat 3: "Hilfe, bitte!"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | realtime |
| speaker_name | Flight Attendant |
| music_track | heartbeat_tension.wav |
| transition_in | Flight attendant approaching -- user must flag her |
| transition_out | Flight attendant takes over care |
| emotional_stakes | Maximum pressure. First real German interaction. A life depends on communication. The user's inadequacy in German is not a game mechanic -- it is a genuine obstacle with genuine consequences. |
| user_stakes | Can you communicate a life-or-death emergency in a language you barely speak? |
| tempo | fast |
| expected_duration_seconds | 20 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| realtime_config | `{"has_timer": true, "timer_duration": 20, "voice": "alloy", "voice_speed": 1.0}` |
| beat_goals | `[{"goal_id": "save_maya", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat4_aftermath", "requires_done": ["save_maya"]}]` |

**narration:**
> Die Flugbegleiterin kommt den Gang entlang. Sie hat den Notfall noch nicht bemerkt. Du musst ihre Aufmerksamkeit bekommen -- und erklaren, was passiert. Auf Deutsch.

**narration_translation:**
> The flight attendant is coming down the aisle. She hasn't noticed the emergency yet. You need to get her attention -- and explain what's happening. In German.

**character_prompt:**
> You are a German flight attendant on a Berlin-bound flight. A passenger is trying to communicate an emergency -- their seatmate is having a severe allergic reaction. You speak ONLY German. Be professional but respond with urgency once you understand the situation. If the user says "Hilfe" or "help" or anything indicating emergency, respond immediately. Guide them: "Wo ist die Reaktion? Was ist passiert? Hat sie ein EpiPen?" If the user's German is broken, respond with simpler phrases but DO NOT switch to English. Once you understand, rush to help. End the interaction with: "Ich habe es. Treten Sie zuruck." (I've got it. Step back.)

**storyboard:**
> Airplane aisle. Flight attendant approaching from the galley end. Maya struggling in seat 14B -- face swelling, hands clawing at her throat. The user must intercept the attendant. Emergency lighting shifts. The timer is visible -- 20 seconds.

---

## Beat 4: "Aftermath"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Maya |
| music_track | gentle_relief.wav |
| transition_in | Dissolve; time passes; lighting softens to warm amber |
| transition_out | Fade to window |
| emotional_stakes | Intimacy after intensity. The bond formed through shared crisis. This is genuine human connection -- the kind that can't be manufactured. Maya's gratitude is real, not performative. |
| tempo | slow |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| required_input_type | NAME |
| data_field_name | first_name |
| beat_goals | `[{"goal_id": "give_name", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat5_stay_in_touch", "requires_done": ["give_name"]}]` |
| narrative_objective | Collect the user's name naturally through gratitude. The emotional context makes the ask feel organic. The user has just saved someone's life -- of course she wants to know their name. Two outsiders bonded by crisis. |

**narration:**
> Maya's breathing steadies. Color returns to her face. The EpiPen worked. She sits back, shaken, a hand on her chest. She looks at you -- really looks. Her face is still flushed, her eyes puffy, her hand trembling slightly on her chest. "Du..." she starts, her voice still rough. Then, remembering you barely speak German, she switches back to English with that Austrian lilt. "Thank you. I don't even know your name."

**narration_translation:**
> (Du... = You...)

**character_prompt:**
> You are Maya Leitner. Austrian, from Leoben in Styria -- steelworker's father, mother worked in a bakery. You made your own way as a journalist. You just nearly died from an allergic reaction on a plane, and this stranger beside you saved your life by getting the flight attendant. You are deeply grateful -- genuinely, not performatively. Your voice is still a little rough from the reaction. You speak English with a noticeable Austrian accent (you switched to English earlier when you realized the User barely speaks German -- out of warmth, not condescension). Ask for their name -- you need to know the name of the person who just saved your life. Be warm, be real. If they give their name, repeat it back: "[Name]. I'll remember that." Then add something genuine like "I owe you more than a name, but it's a start." If they seem reluctant, don't push -- say "The mysterious stranger who saved my life. I can work with that." Accept whatever they give you with grace. You are not a "warm stranger" -- you are a fellow traveler who relates to being out of place. You grew up in a small Alpine town and know what it feels like to enter a world that wasn't built for you.

**storyboard:**
> Maya recovering in her seat. Color returning to her face. A blanket over her shoulders -- the flight attendant brought it. Grateful expression. The cabin is calmer now. Warm light. Other passengers have returned to their routines. The crisis is over, but the connection remains.

---

## Beat 5: "Stay in Touch"

| Field | Value |
|-------|-------|
| sequence_order | 5 |
| beat_type | end_level |
| modality | turn_based |
| speaker_name | Maya |
| music_track | airplane_ambient.wav |
| sound_effect | landing_announcement.wav |
| transition_in | Fade to window; clouds below; descent begins |
| transition_out | Fade; landing gear sounds; seatbelt sign |
| emotional_stakes | Low-stakes ask after high-stakes save. Natural and earned. The user has saved Maya's life -- asking for a phone number is the least transactional thing in the world right now. |
| tempo | moderate |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| required_input_type | PHONE |
| data_field_name | phone |
| beat_goals | `[{"goal_id": "give_phone", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_phone_given", "requires_done": ["give_phone"]}, {"to_beat_id": "ep1_lvl2_email_fallback", "requires_done": []}, {"to_beat_id": "ep1_lvl2_both_declined", "requires_done": []}]` |
| narrative_objective | Collect phone number. If declined, collect email. If both declined, move on gracefully. Four user paths must be supported: phone given, phone declined but email given, both declined, or immediate phone given. |

**narration:**
> The captain announces the descent into Berlin. Maya pulls out her phone. "Look -- I know this is forward, but you just saved my life. The least I can do is buy you a coffee in Berlin. I know all the best spots." She holds up her phone. "Can I get your number?"

**narration_translation:**
> (Same -- English scene.)

**character_prompt:**
> You are Maya Leitner. Austrian, journalist, from humble beginnings in Leoben. You want to stay in touch with this person who saved your life. You know Berlin well by now -- you can show them around. Ask for their phone number naturally. If they give it, be pleased: "Perfect. I'll text you when we land." If they decline the phone, pivot gracefully to email: "Okay, totally get it. What about email? I can send you my favorite Berlin spots -- trust me, you'll need a local's list." If they decline both, accept warmly: "No pressure at all. If you change your mind, I'm Maya Leitner -- you can find me. I write for the Tagesspiegel. Google me." Don't be pushy.

**storyboard:**
> Maya holding phone, screen angled toward the user. Descent beginning -- clouds visible below through the oval window. Sunlight breaking through. The cabin has the particular energy of a flight about to land: seatbacks forward, tray tables up, anticipation.

---

## Goals

### Goal: save_maya

| Field | Value |
|-------|-------|
| name | save_maya |
| description | User successfully communicated the emergency to the flight attendant in German |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "The user attempted to communicate the allergic reaction emergency to the flight attendant in German. They used at least one German word related to help or emergency (Hilfe, Notfall, etc.) or clearly communicated distress. Partial German is acceptable -- they are a beginner. Even mixing English and German counts as long as they made a genuine attempt to communicate the emergency. The bar is LOW: any sincere attempt to get help counts as success."}` |
| set_fact_key | _maya_saved |
| depends_on | `[]` |

### Goal: give_name

| Field | Value |
|-------|-------|
| name | give_name |
| description | User provides their real first name to Maya |
| scope | interaction |
| eval_spec | `{"type": "phone_unique_db", "field": "first_name"}` |
| set_fact_key | user_first_name |
| depends_on | `["save_maya"]` |

### Goal: give_phone

| Field | Value |
|-------|-------|
| name | give_phone |
| description | User provides their phone number to Maya |
| scope | interaction |
| eval_spec | `{"type": "phone_unique_db", "field": "phone"}` |
| set_fact_key | user_phone |
| depends_on | `["give_name"]` |

### Goal: give_email

| Field | Value |
|-------|-------|
| name | give_email |
| description | User provides their email to Maya (fallback if phone declined) |
| scope | interaction |
| eval_spec | `{"type": "phone_unique_db", "field": "email"}` |
| set_fact_key | user_email |
| depends_on | `["give_name"]` |

---

## Branching Logic Notes

Beat 5 supports three exit paths based on user response:

1. **Phone given** (`ep1_lvl2_phone_given`): User provides phone number. Maya texts them after landing. This is the "golden path" and unlocks text_message beats in later levels.
2. **Email fallback** (`ep1_lvl2_email_fallback`): User declines phone but provides email. Maya sends an email with Berlin recommendations. Phone collection is deferred to a later level.
3. **Both declined** (`ep1_lvl2_both_declined`): User declines both. Maya gives her own name for the user to find her later. Contact collection is deferred. The story adapts -- Maya reappears through other means (e.g., the user sees her byline in the Tagesspiegel). The Elena/sister connection stays exactly the same.

The seed script must create all three edge targets as stub beats or connect them to the appropriate Level 3 entry point.
