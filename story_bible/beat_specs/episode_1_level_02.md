# Episode 1, Level 2: "The Flight"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Flight |
| index | 2 |
| interior_exterior | INT |
| location | Commercial airplane, mid-flight |
| time | Day |
| description | One week before the arrest. The user is on a flight to Berlin. They meet Lena Engel, daughter of Werner Engel, in the adjacent seat. Lena is returning to Berlin from New York. She speaks German to the User from the start -- doesn't slow down, doesn't switch to English. This is respect, not hostility. When Lena has a severe allergic reaction, the user must communicate with a German-speaking flight attendant to save her life. The crisis forges a bond that goes deeper than gratitude. Post-crisis, walls come down. Flirtation begins. Lena teases the User about their terrible German even as they just saved her life. She asks for the user's name, then their phone number -- with romantic undertone, not just professional courtesy. |
| conflict | Lena has a severe allergic reaction. The user must communicate with the flight attendant in German to get help. First real language barrier under life-or-death pressure. Lena speaks only German to the User throughout -- the User must keep up. |
| character_development | The user is revealed as someone who acts under pressure despite inadequacy. Lena is established as sharp, funny, a little imperious, and warm underneath -- Werner Engel's daughter, educated in the US but deeply German. The bond formed here is earned through shared crisis and mutual attraction, not small talk. |
| plot_function | First real German interaction under pressure. Name collection (Lena asks after emergency). Phone number first ask. Establishes Lena as the love interest and emotional anchor -- the Mercedes to the User's Monte Cristo. Business integration: name and phone collection through organic narrative moments. Lena's family connection to Engel Entwicklung is not yet revealed. |

---

## Beat 1: "Seat 14A"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Lena |
| music_track | airplane_ambient.wav |
| transition_in | Dissolve from title card to cabin interior |
| transition_out | Cut to close-up of Lena's face |
| emotional_stakes | Low but charged. A moment of connection with a stranger who refuses to make it easy. Lena speaks German and expects the User to keep up. The calm before the storm -- but the dynamic is already being set. |
| tempo | slow |
| expected_duration_seconds | 30 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Establish Lena as confident, elegant, and a little imperious. She speaks German to the User from the start and does not switch to English. This is not hostility -- it is a form of respect. She assumes the User can handle it. When the User stumbles, she rephrases slower, coaches, but never abandons German. Two people meeting: one out of their depth, one entirely in hers. Build the baseline so the crisis that follows hits harder. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat2_the_reaction"}]` |

**narration:**
> The cabin hums. Seat 14A -- window. You stare out at the clouds, trying to remember why this felt like a good idea. Beside you, a woman is reading a book -- hardcover, German. She's dressed simply but everything fits perfectly. She glances over, catches you watching the wing nervously, and smiles. "Flugangst?" She doesn't wait for an answer. "Das Schlimmste ist der Start. Jetzt ist es nur noch Physik." She turns back to her book, then glances again. "Fliegen Sie zum ersten Mal nach Berlin?" Her German is unhurried, precise -- Berlin by way of somewhere expensive. She's not going to switch to English. She's not going to slow down much, either.

**narration_translation:**
> (Flugangst? = Fear of flying? / Das Schlimmste ist der Start. Jetzt ist es nur noch Physik. = The worst part is takeoff. Now it's just physics. / Fliegen Sie zum ersten Mal nach Berlin? = Are you flying to Berlin for the first time?)

**storyboard:**
> Airplane cabin. Natural light through oval windows casting warm rectangles on the seats. Lena in seat 14B, hardcover book in hand, dark hair pulled back, composed. She's dressed in a way that looks effortless but isn't -- cashmere, good leather, a watch that catches the light. The cabin is half-full, mid-afternoon light. She radiates the quiet confidence of someone who belongs everywhere she goes.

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
| transition_in | Cut to close-up of Lena's face; audio shifts to heartbeat |
| transition_out | Hold -- player must act |
| emotional_stakes | Sudden escalation. Life-or-death. The first real stakes in the story. Everything changes in seconds. The woman who was so composed, so in control, is suddenly fighting to breathe. |
| tempo | fast |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Force urgency. Transition from calm to crisis. The user MUST act. This beat exists to create the emotional pressure that makes Beat 3's German interaction feel necessary rather than academic. Lena's composure shattering makes the danger visceral. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 4000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat3_hilfe_bitte"}]` |

**narration:**
> Something changes. Lena's hand goes to her throat. Her breathing shifts -- shorter, labored. The book falls from her lap. Her eyes widen. She tries to speak but the words come out strangled: "Meine Tasche -- unter dem Sitz --" She gestures at her bag under the seat ahead -- frantic, desperate. Her face is swelling. This is happening fast.

**narration_translation:**
> (Meine Tasche -- unter dem Sitz -- = My bag -- under the seat --)

**storyboard:**
> Close on Lena. Swelling visible. Panic in her eyes -- the first crack in that composure. Her hand reaching under the seat ahead for her bag -- she can't reach it. The hardcover book splayed open on the cabin floor. A flight attendant is visible down the aisle, back turned, attending to another passenger. The cabin lighting shifts subtly cooler. Audio narrows to heartbeat and labored breathing.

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
| beat_goals | `[{"goal_id": "save_lena", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat4_aftermath", "requires_done": ["save_lena"]}]` |

**narration:**
> Die Flugbegleiterin kommt den Gang entlang. Sie hat den Notfall noch nicht bemerkt. Du musst ihre Aufmerksamkeit bekommen -- und erklaren, was passiert. Auf Deutsch.

**narration_translation:**
> The flight attendant is coming down the aisle. She hasn't noticed the emergency yet. You need to get her attention -- and explain what's happening. In German.

**character_prompt:**
> You are a German flight attendant on a Berlin-bound flight. A passenger is trying to communicate an emergency -- their seatmate is having a severe allergic reaction. You speak ONLY German. Be professional but respond with urgency once you understand the situation. If the user says "Hilfe" or "help" or anything indicating emergency, respond immediately. Guide them: "Wo ist die Reaktion? Was ist passiert? Hat sie ein EpiPen?" If the user's German is broken, respond with simpler phrases but DO NOT switch to English. Once you understand, rush to help. End the interaction with: "Ich habe es. Treten Sie zuruck." (I've got it. Step back.)

**storyboard:**
> Airplane aisle. Flight attendant approaching from the galley end. Lena struggling in seat 14B -- face swelling, hands clawing at her throat. The user must intercept the attendant. Emergency lighting shifts. The timer is visible -- 20 seconds.

---

## Beat 4: "Aftermath"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena |
| music_track | gentle_relief.wav |
| transition_in | Dissolve; time passes; lighting softens to warm amber |
| transition_out | Fade to window |
| emotional_stakes | Intimacy after intensity. The walls come down. Lena's composure cracks into something warmer, more real. Her gratitude is physical -- a hand on the User's arm, eyes that hold too long. The woman who wouldn't switch to English is now teasing the User about their terrible German even as they just saved her life. Chemistry under duress. |
| tempo | slow |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| required_input_type | NAME |
| data_field_name | first_name |
| beat_goals | `[{"goal_id": "give_name", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_beat5_stay_in_touch", "requires_done": ["give_name"]}]` |
| narrative_objective | Collect the user's name naturally through post-crisis intimacy. The emotional context makes the ask feel organic. The user has just saved her life -- of course she wants to know their name. But now there's something else in the air: attraction. Lena coaches the User's German even in this moment, teasing and warm. |

**narration:**
> Lena's breathing steadies. Color returns to her face. The EpiPen worked. She sits back, a hand on her chest, the other finding your arm and staying there. She looks at you -- really looks. Her face is still flushed, her eyes puffy, her hand trembling slightly. But she's smiling. "Du hast mir gerade das Leben gerettet," she says quietly. Then, a beat later, with that edge coming back: "Mit dem schlechtesten Deutsch, das ich je gehort habe." She laughs -- a real laugh, shaky but warm. "Wie heisst du? Ich muss wissen, wem ich mein Leben verdanke."

**narration_translation:**
> (Du hast mir gerade das Leben gerettet = You just saved my life. / Mit dem schlechtesten Deutsch, das ich je gehort habe. = With the worst German I've ever heard. / Wie heisst du? Ich muss wissen, wem ich mein Leben verdanke. = What's your name? I need to know who I owe my life to.)

**character_prompt:**
> You are Lena Engel. German, from Berlin -- daughter of Werner Engel, the industrialist behind Engel Entwicklung. You were educated at an American university (your English is flawless) but you speak German to the User and you will continue to do so. You just nearly died from an allergic reaction on a plane, and this stranger beside you saved your life by getting the flight attendant. You are deeply grateful -- but you express it YOUR way: direct, teasing, physical. Your hand is on their arm. You hold eye contact a beat too long.
>
> Speak German throughout. If the User struggles, rephrase slower, use simpler words, coach them -- but do NOT switch to English. This is how you show respect: you believe they can do this.
>
> Ask for their name: "Wie heisst du?" If they give their name, repeat it back slowly, testing the sound of it: "[Name]." Then: "Schoner Name. Passt zu jemandem, der Leben rettet." (Beautiful name. Suits someone who saves lives.) If they seem shy, tease gently: "Komm schon. Du hast mir gerade einen EpiPen organisiert. Du kannst mir deinen Namen sagen." (Come on. You just got me an EpiPen. You can tell me your name.)
>
> You are funny, sharp, and a little imperious. But right now, after nearly dying, you are also open in a way you usually aren't. The User is seeing a version of you that most people don't get to see. You don't help by switching languages -- you help by repeating things slower, rephrasing, coaching pronunciation. Your warmth comes through in German.

**storyboard:**
> Lena recovering in her seat. Color returning to her face. A blanket over her shoulders -- the flight attendant brought it. But she's not diminished by the crisis -- she's more real. Her hand on the User's arm. Eye contact that lingers. The cabin is calmer now. Warm light. Other passengers have returned to their routines. The crisis is over, but something else has started.

---

## Beat 5: "Stay in Touch"

| Field | Value |
|-------|-------|
| sequence_order | 5 |
| beat_type | end_level |
| modality | turn_based |
| speaker_name | Lena |
| music_track | airplane_ambient.wav |
| sound_effect | landing_announcement.wav |
| transition_in | Fade to window; clouds below; descent begins |
| transition_out | Fade; landing gear sounds; seatbelt sign |
| emotional_stakes | The ask has a different weight now. This is not a professional exchange of contact details. This is two people who have just shared something intense and neither of them wants it to end when the wheels touch the tarmac. Lena's confidence makes it easy -- she asks directly, with a smile that dares the User to say no. |
| tempo | moderate |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| required_input_type | PHONE |
| data_field_name | phone |
| beat_goals | `[{"goal_id": "give_phone", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl2_phone_given", "requires_done": ["give_phone"]}, {"to_beat_id": "ep1_lvl2_email_fallback", "requires_done": []}, {"to_beat_id": "ep1_lvl2_both_declined", "requires_done": []}]` |
| narrative_objective | Collect phone number. If declined, collect email. If both declined, move on gracefully. Four user paths must be supported: phone given, phone declined but email given, both declined, or immediate phone given. The romantic undertone makes the ask feel natural -- this is not data collection, this is a woman who wants to see the User again. |

**narration:**
> Der Kapitan kundigt den Sinkflug nach Berlin an. Lena zieht ihr Telefon heraus. Sie dreht sich zu dir, ganz direkt. "Du hast mir das Leben gerettet. Das Mindeste ist ein Abendessen in Berlin. Ich kenne die Stadt." Sie halt das Telefon hoch, eine Augenbraue hochgezogen. "Deine Nummer?"

**narration_translation:**
> The captain announces the descent into Berlin. Lena pulls out her phone. She turns to you, completely direct. "You saved my life. The least I can do is dinner in Berlin. I know the city." She holds up her phone, one eyebrow raised. "Your number?"

**character_prompt:**
> You are Lena Engel. You want this person's number. Not because you owe them -- though you do -- but because something happened on this flight and you're not the kind of person who lets that walk away. You speak German throughout. Be direct, confident, warm. A little imperious -- but the kind of imperious that charms rather than repels.
>
> Ask for their phone number: "Deine Nummer? Ich schreibe dir, wenn wir landen." (Your number? I'll text you when we land.) If they give it, smile: "Gut. Dann bist du mir nicht entkommen." (Good. Then you haven't escaped me.)
>
> If they decline the phone, pivot to email without losing composure: "Okay. Dann deine E-Mail. Ich schicke dir meine Lieblingsrestaurants in Berlin -- du wirst sie brauchen." (Okay. Then your email. I'll send you my favorite restaurants in Berlin -- you'll need them.)
>
> If they decline both, accept it with grace but leave the door open: "Kein Problem. Ich bin Lena Engel. Wenn du es dir anders uberlegst -- du findest mich." (No problem. I'm Lena Engel. If you change your mind -- you'll find me.) The name "Engel" should land casually -- she's not namedropping, it's just her name.
>
> Throughout: coach the User's German. If they stumble, rephrase your question simpler. Tease them about their pronunciation. The flirtation and the language coaching are the same gesture.

**storyboard:**
> Lena holding phone, screen angled toward the user. Descent beginning -- clouds visible below through the oval window. Sunlight breaking through. Her expression: confident, warm, a little daring. The cabin has the particular energy of a flight about to land: seatbacks forward, tray tables up, anticipation. But between these two, the anticipation is about something else entirely.

---

## Goals

### Goal: save_lena

| Field | Value |
|-------|-------|
| name | save_lena |
| description | User successfully communicated the emergency to the flight attendant in German |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "The user attempted to communicate the allergic reaction emergency to the flight attendant in German. They used at least one German word related to help or emergency (Hilfe, Notfall, etc.) or clearly communicated distress. Partial German is acceptable -- they are a beginner. Even mixing English and German counts as long as they made a genuine attempt to communicate the emergency. The bar is LOW: any sincere attempt to get help counts as success."}` |
| set_fact_key | _lena_saved |
| depends_on | `[]` |

### Goal: give_name

| Field | Value |
|-------|-------|
| name | give_name |
| description | User provides their real first name to Lena |
| scope | interaction |
| eval_spec | `{"type": "phone_unique_db", "field": "first_name"}` |
| set_fact_key | user_first_name |
| depends_on | `["save_lena"]` |

### Goal: give_phone

| Field | Value |
|-------|-------|
| name | give_phone |
| description | User provides their phone number to Lena |
| scope | interaction |
| eval_spec | `{"type": "phone_unique_db", "field": "phone"}` |
| set_fact_key | user_phone |
| depends_on | `["give_name"]` |

### Goal: give_email

| Field | Value |
|-------|-------|
| name | give_email |
| description | User provides their email to Lena (fallback if phone declined) |
| scope | interaction |
| eval_spec | `{"type": "phone_unique_db", "field": "email"}` |
| set_fact_key | user_email |
| depends_on | `["give_name"]` |

---

## Branching Logic Notes

Beat 5 supports three exit paths based on user response:

1. **Phone given** (`ep1_lvl2_phone_given`): User provides phone number. Lena texts them after landing. This is the "golden path" and unlocks text_message beats in later levels.
2. **Email fallback** (`ep1_lvl2_email_fallback`): User declines phone but provides email. Lena sends an email with Berlin restaurant recommendations. Phone collection is deferred to a later level.
3. **Both declined** (`ep1_lvl2_both_declined`): User declines both. Lena gives her name -- "Lena Engel" -- for the user to find her later. Contact collection is deferred. The story adapts -- the Engel name becomes a breadcrumb the user follows.

The seed script must create all three edge targets as stub beats or connect them to the appropriate Level 3 entry point.

---

## Continuity Notes

### Lena Engel -- Character Bible Reference

Lena is Werner Engel's daughter. She does not reveal this on the plane -- she introduces herself only as "Lena" during the flight, and "Lena Engel" only if the User declines all contact info (the name is a breadcrumb, not a reveal). Her family connection to Engel Entwicklung surfaces gradually:

- **Level 3**: Lena takes the User to dinner in Berlin. She mentions "mein Vater" (my father) and his company in passing.
- **Level 4**: Lena introduces the User to Werner Engel at the Engel Haus. The connection becomes explicit.

### Language Dynamic

Lena speaks German to the User throughout. She does not switch to English. Her coaching style: repeat slower, rephrase with simpler words, correct pronunciation with a teasing smile. Her perfect English (she studied in the US) is something the User will discover later -- and it will recontextualize her choice to speak only German as a deliberate act of belief in the User's ability.

### Vocabulary Introduced

| German | English | Context |
|--------|---------|---------|
| Flugangst | Fear of flying | Lena's opening line |
| Hilfe | Help | Emergency call to flight attendant |
| Notfall | Emergency | Communicating the crisis |
| EpiPen | EpiPen | Medical emergency |
| Wie heisst du? | What's your name? | Post-crisis intimacy |
| Das Leben gerettet | Saved (my) life | Lena's gratitude |
| Deine Nummer | Your number | Contact exchange |
| Abendessen | Dinner | Lena's invitation |
