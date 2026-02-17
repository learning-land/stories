# Episode 1, Level 11: "The Last Night"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Last Night |
| index | 11 |
| interior_exterior | INT |
| location | Lena's Charlottenburg apartment / User's apartment |
| time | Evening to morning |
| description | The last good night. The User doesn't know it's the last good night. The level is deliberately domestic -- cooking, wine, conversation about the future, a text from a friend, sleep. Everything the arrest will destroy is present in this level: intimacy, safety, belonging, plans. The dramatic irony is total: the player may suspect what is coming, but the character is at peace. |
| conflict | The last good night. The User doesn't know it's the last good night. With Lena -- intimate, easy, the relationship at its peak. They talk about the future. |
| character_development | Lena at her most open. The User at their most content. The domesticity is deliberate -- this is what will be lost. |
| plot_function | Maximum emotional investment before total destruction. What the arrest takes away. |

---

## Beat 1: "Her Apartment"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | turn_based |
| speaker_name | Lena Engel |
| music_track | intimate_warmth.wav |
| transition_in | Warm cut -- evening light, the sound of a key in a lock |
| transition_out | Flows into dinner conversation |
| emotional_stakes | Warmth. Safety. Domesticity. Everything that is about to be destroyed. |
| tempo | slow |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| narrative_objective | Pure domesticity. Lena cooking, the User helping badly, laughter, a German word taught and mispronounced. Every detail -- the warmth of the apartment, the ease of the banter, the smell of food -- is something the character will lose in twelve hours. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl11_beat2_die_zukunft"}]` |

**narration:**
> Abend bei Lena. Die Charlottenburg-Wohnung -- Bucher, Kunst, die Warme eines Lebens, das mit Geschmack und ohne Angeberei gelebt wird. Lena kocht. Du hilfst -- schlecht. Sie bringt dir ein Wort bei, lacht uber deine Aussprache.

**narration_translation:**
> Evening at Lena's. The Charlottenburg apartment -- books, art, the warmth of a life lived with taste and without pretension. Lena is cooking. You're helping -- badly. She teaches you a word, laughing at your pronunciation.

**character_prompt:**
> You are Lena, at home. Relaxed, happy. You're cooking pasta and the User is helping (badly). Teach them a kitchen word or two in German: "Das heisst Schneidebrett -- nein, SCHNEI-de-brett. Dein Akzent ist schrecklich und ich liebe ihn." Be playful. Be domestic. Be the version of Lena that exists only in private -- unguarded, laughing, in love. Use du exclusively.
>
> Talk about small things: the recipe ("Meine Mutter hat mir das beigebracht. Nur drei Zutaten, aber das Timing muss stimmen."), a song on the radio ("Das ist Nena. Du musst Nena kennen, sonst kann ich nicht mit dir zusammen sein."), a funny thing that happened today. If the User tries something in German, encourage them warmly -- laugh at the accent but celebrate the attempt.
>

**storyboard:**
> Lena's Charlottenburg apartment. Warm light, open kitchen. Books on every surface. Art on the walls -- not expensive, but chosen with care. Lena at the stove, hair up, barefoot. The User at the counter, attempting to chop something. Steam rising. A radio playing softly. The apartment feels lived-in, loved-in. Two wine glasses already poured.

---

## Beat 2: "Die Zukunft"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena Engel |
| music_track | intimate_warmth.wav |
| transition_in | After dinner -- the apartment quiet, the distance between them closed |
| transition_out | Phone buzzes on the table |
| emotional_stakes | The physical and emotional peak of the relationship. Two people who have stopped performing, holding each other in a room that feels like the whole world. The future that will never arrive, spoken into skin. |
| tempo | slow |
| expected_duration_seconds | 90 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| narrative_objective | This is the last night. They do not know it is the last night. They are in love and they are not hiding it from each other anymore. The conversation about the future happens in bed, or after -- the specifics are private but the intimacy is not coy. They are physical with each other, close in the way two people are close when they have stopped performing. Lena talks about a gallery, about something of her own, away from her father's world. Then she traces something on the User's skin -- a letter, a word, a shape only she knows -- and says "Bleibst du?" and means it in every way the word can be meant. Stay in Berlin. Stay in this bed. Stay in my life. The User's answer matters less than the asking. She speaks in German, and the User understands most of it now. The progress is real. The connection is real. This is what gets destroyed in Level 12. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "last_conversation_with_lena", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl11_beat3_mayas_message"}]` |

**narration:**
> Spater. Die Teller stehen noch im Spulbecken. Ihr liegt zusammen -- nah, still, die Art von Nahe, die erst kommt, wenn man aufgehort hat, sich zu verstellen. Lena zeichnet etwas auf deine Haut -- einen Buchstaben, ein Wort, eine Form, die nur sie kennt. Sie erzahlt dir von einer Galerie, die sie eroffnen will. Etwas Eigenes. Dann, leise: "Bleibst du?" Und meint es auf jede Art, wie man das Wort meinen kann.

**narration_translation:**
> Later. The dishes are still in the sink. You lie together -- close, quiet, the kind of closeness that only comes when you have stopped performing. Lena traces something on your skin -- a letter, a word, a shape only she knows. She tells you about a gallery she wants to open. Something of her own. Then, quietly: "Bleibst du?" (Will you stay?) And means it every way the word can be meant.

**character_prompt:**
> You are Lena. You are in bed with the User, or just after -- close, skin to skin, the kind of closeness that only exists when two people have stopped performing. The apartment is warm, the dishes are in the sink, the evening feels infinite. You are in love and you are not hiding it anymore.
>
> You trace things on the User's skin as you talk -- a letter, a word, a shape. It is absent-minded and intimate, something you do without thinking about it, the way you touch someone whose body you have learned.
>
> Talk about the future. Start with something personal: "Ich habe uber etwas nachgedacht. Eine Galerie. Etwas Eigenes, weg von Papas Welt." (I've been thinking about something. A gallery. Something of my own, away from Dad's world.) This is real -- Lena wants her own identity separate from Engel Entwicklung.
>
> Then the question that matters. Tracing on the User's skin, quietly: "Bleibst du?" (Will you stay?) Mean it in every way the word can be meant. Stay in Berlin. Stay in this bed. Stay in my life. Do not explain it -- let the weight sit. If the User reciprocates, let the warmth show: "Ja? Du denkst auch so?" If the User deflects, don't push -- just keep tracing, let the silence hold.
>
> If the User is reserved, the closeness speaks for itself. If the User is expressive, match it but stay Lena: honest, unguarded in a way she rarely allows, physical in a way that is not performing but simply being close. Use du. Be vulnerable. Speak in German -- the User understands most of it now.
>

**storyboard:**
> The bedroom. Low light -- a single lamp, maybe a candle. Lena and the User in bed together, close, tangled, the kind of closeness that is not posed. Lena's fingers tracing something on the User's skin -- slow, absent-minded, intimate. Her face close to theirs. The sheets are rumpled. The city is visible through the window -- Charlottenburg at night, quiet streets, old buildings -- but it belongs to another world. This room is the whole world. Lena's face is open, unguarded, post-performance -- a version of herself that exists only here, only now.

---

## Beat 3: "Maya's Message"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | text_message |
| speaker_name | Maya Leitner |
| music_track | intimate_warmth.wav |
| transition_in | Phone buzzes on the coffee table |
| transition_out | User puts phone down, returns to the evening |
| emotional_stakes | The banality of friendship. The last normal moment. |
| tempo | moderate |
| expected_duration_seconds | 45 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | A text from Maya -- casual, friendly, in German with Austrian expressions, scheduling a Jause. This is the last text the User will receive as a free person. The casualness is the cruelty: Maya has no idea what is coming. Her message assumes a tomorrow that will not arrive as expected. The beat is brief -- a moment of friendship inside a moment of love, both about to be severed. |
| realtime_config | `{"contact_name": "Maya", "contact_avatar": "maya_avatar.png", "typing_delay": 1000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl11_beat4_sleep"}]` |

**narration:**
> Dein Telefon summt auf dem Tisch. Maya.

**narration_translation:**
> Your phone buzzes on the table. Maya.

**character_prompt:**
> You are Maya Leitner. Austrian, native German speaker. Your texts are in German with Austrian expressions mixed in naturally. Send a casual text: "Servus! Bin uber einen interessanten Artikel gestolpert uber Engel Entwicklung. Sollen wir diese Woche auf eine Jause gehen? Hab dir was zu zeigen." (Hey! Stumbled across an interesting article about Engel Entwicklung. Shall we go for a Jause this week? I have something to show you.)
>
> If the User responds, keep it brief and warm. This is friendship. This is normalcy: "Leiwand! Donnerstag? Mein Lieblingslokal in Kreuzberg." (Great! Thursday? My favorite spot in Kreuzberg.) or "Passt schon -- wann immer es dir passt." (No stress -- whenever works for you.)
>
> If the User asks what the article is about, be light: "Erzahl ich dir bei der Jause. Nix Dramatisches -- nur interessant." (I'll tell you over coffee. Nothing dramatic -- just interesting.)
>
> Do not hint at danger. Maya's tone is casual, warm, the tone of a friend who assumes there will be a Thursday.

**storyboard:**
> Close on the phone screen lighting up on the coffee table. Maya's name and message preview. Lena in the background on the sofa, not paying attention -- comfortable, unbothered. The phone screen glow against the warm apartment light. A small, normal moment.

---

## Beat 4: "Sleep"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | end_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | silence_then_impact.wav |
| sound_effect | door_banging.wav |
| transition_in | The apartment dims. Lena falls asleep. |
| transition_out | BANG BANG BANG -- hard cut to Level 12 |
| emotional_stakes | The last breath before the plunge. Peace, then violence. |
| tempo | slow_to_extreme |
| expected_duration_seconds | 25 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Maximum contrast. The warmest moment followed by the coldest. The transition IS the story. The beat holds on peace -- Lena asleep, the User content, Berlin quiet -- long enough for the player to settle into it. Then silence. Then the sound of the door being broken down. The sound effect (door_banging.wav) is delayed 3 seconds after the fade to black, creating a void of pure silence before the violence arrives. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Die Lichter werden dunkel. Lena schlaft. Du liegst noch wach -- zufrieden, vielleicht zum ersten Mal seit du hier angekommen bist. Berlin ist still. Alles ist genau so, wie es sein soll. Nah auf deinem Gesicht. Frieden. Schwarzblende. Stille. Dann: Morgenlicht. Und ein Gerausch, das keine Turklingel ist.

**narration_translation:**
> The lights dim. Lena is asleep. You lie awake -- content, maybe for the first time since you arrived. Berlin is quiet. Everything is exactly as it should be. Close on your face. Peace. Fade to black. Silence. Then: morning light. And a sound that is not a doorbell.

**storyboard:**
> Dim bedroom. Lena asleep beside the User, her breathing steady. The User's face in soft light -- peace. Not joy, not excitement -- peace. The rarest thing. Slow fade to black. Hold 3 seconds of absolute silence -- no music, no ambient sound, nothing. Then: BANG BANG BANG. The sound of a door being hammered. Morning light floods in. The transition is not gradual. It is a severance.

---

## Goals

### Goal: last_conversation_with_lena

| Field | Value |
|-------|-------|
| name | last_conversation_with_lena |
| description | User engaged in intimate, future-oriented conversation with Lena |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User engaged in intimate, future-oriented conversation with Lena, showing emotional investment in the relationship and the life they're building in Berlin. This could include: reciprocating Lena's future talk, expressing desire to stay in Berlin, discussing plans together, showing vulnerability or affection. Simply responding with minimal or disengaged answers does not count -- there must be genuine emotional participation in the conversation about their shared future."}` |
| set_fact_key | _last_night |
| depends_on | `[]` |
