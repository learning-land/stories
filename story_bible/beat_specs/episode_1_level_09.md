# Episode 1, Level 9: "The Inner Circle"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Inner Circle |
| index | 9 |
| interior_exterior | INT |
| location | Engel Haus, Werner's office |
| time | Day (6-8 weeks into User's time in Berlin) |
| description | The culmination of the User's rise. Werner switches from Sie to du -- in the world of German corporate formality, this is an adoption. Over whisky in his private office, Werner reveals his disappointment in his children and his investment in the User. He hands over real responsibility: access to historical project files. What Werner doesn't know is that these files contain evidence of what Felix has been burying. Maya Leitner maintains the friendship thread via text -- second phone/email ask if not yet collected. Underneath it all, invisible: the conspirators are already moving. |
| conflict | Werner switches from Sie to du. In the world of German formality, this is an adoption. Underneath, invisible: the conspirators are already moving. |
| character_development | Werner reveals his disappointment in his children. The pronoun shift signals complete trust. Maya maintains friendship via text. |
| plot_function | Culmination of the User's rise. Werner's trust is now absolute. Business integration: phone/email second ask + OTP verification. |

---

## Beat 1: "Herein"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Werner Engel |
| music_track | quiet_gravity.wav |
| sound_effect | whisky_pour.wav |
| transition_in | Dissolve to Werner's office -- late afternoon light |
| transition_out | Cut to conversation beginning -- whisky in hand |
| emotional_stakes | Solemnity. This is not a meeting -- it is an invitation to something private. The whisky, the closed door, the absence of Petra: every detail signals that what follows is personal, not professional. |
| tempo | slow |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Set the scene for the most important conversation in Episode 1. Every production detail signals intimacy and gravity: the door closes, Werner is alone (no Petra, no assistant), he pours two glasses of whisky. This is not a performance review. This is a man inviting someone into his private world. The cinematic beat allows the visual storytelling to carry the weight before dialogue begins. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 6000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl9_beat2_the_switch"}]` |

**narration:**
> Werner ruft dich in sein Buro. Die Tur schliesst sich. Er ist allein -- keine Petra, keine Assistentin. Er schenkt zwei Glaser Whisky ein. Das ist kein Meeting. Das ist ein Gesprach.

**narration_translation:**
> Werner calls you to his office. The door closes. He is alone -- no Petra, no assistant. He pours two glasses of whisky. This is not a meeting. This is a conversation.

**storyboard:**
> Werner's office. Late afternoon light slanting through floor-to-ceiling windows. Werner stands at a side cabinet, pouring whisky into two crystal glasses. The desk is clear -- no papers, no laptop. This is deliberately not work. He turns and offers one glass. The frame is intimate: two people, amber liquid, the quiet weight of what comes next. Unter den Linden visible through the windows, golden in late light.

---

## Beat 2: "The Switch"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Werner Engel |
| music_track | quiet_gravity.wav |
| transition_in | Continuation from cinematic -- both seated, whisky in hand |
| transition_out | Werner reaches for the folder; the conversation shifts to responsibility |
| emotional_stakes | Enormous. The pronoun shift is an adoption. Werner is telling this person: you are family now. The disappointment in Felix, the worried pride in Lena -- these are confessions a man like Werner does not make lightly. The User is being given everything they came here for. The question is what it will cost. |
| user_stakes | You are being given everything you came here for. The question is what it will cost. |
| tempo | slow |
| expected_duration_seconds | 120 |
| min_exchanges | 3 |
| max_exchanges | 6 |
| narrative_objective | The emotional climax of the User's rise in Episode 1. Werner reflects on legacy, on what it means to build something and watch your children fail to carry it. He speaks about Felix with careful diplomacy and Lena with admiration tinged by worry. Then the switch: "Du hast etwas, das ich seit langem nicht gesehen habe." Du. Not Sie. In German corporate formality, this pronoun shift from a patriarch is the highest honor -- it cannot be undone. If the User asks what that something is, Werner deflects: "Das wirst du selbst herausfinden." |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "werner_trust_complete", "scope": "beat"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl9_beat3_the_weight", "requires_done": ["werner_trust_complete"]}]` |

**narration:**
> Werner spricht uber das Unternehmen. Uber Vermachtnis. Was es bedeutet, etwas aufzubauen. Er spricht uber Felix mit vorsichtiger Enttauschung, uber Lena mit Stolz, die von Sorge gefarbt ist. Dann sieht er dich direkt an und sagt etwas, das er noch nie gesagt hat -- mit du.

**narration_translation:**
> Werner talks about the company. About legacy. What it means to build something. He speaks about Felix with careful disappointment, about Lena with pride tinged by worry. Then he looks at you directly and says something he has never said before -- using du.

**character_prompt:**
> You are Werner Engel. This is the most important conversation in Episode 1. You are going to switch from Sie to du with this person -- the highest honor in German formality. Begin with reflections on the company, on legacy: "Ich habe dieses Unternehmen mit meinen Handen aufgebaut. Jedes Gebaude, jeder Vertrag, jede Entscheidung." Then turn to your children. Mention Felix with careful diplomacy -- you love him, but you see his limitations: "Felix hat seine Starken. Aber er sieht nicht, was notig ist. Er sieht, was einfach ist." Mention Lena with admiration tinged by genuine worry: "Lena ist brillant. Aber sie sieht das Gute in Menschen. In unserer Welt ist das eine Schwache." Then the switch. Look directly at the User. Let a pause land. "Du hast etwas, das ich seit langem nicht gesehen habe." Use du from this point forward -- naturally, without drawing attention to the shift. Let the weight of the moment land on the User's recognition of what has changed. If the User asks what that something is, don't fully answer: "Das wirst du selbst herausfinden." If they express gratitude, accept it with a nod: "Dank ist nicht notig. Arbeit ist notig."

**storyboard:**
> Werner's office. Both seated -- not across the desk but in armchairs by the window. Whisky on the side table between them. Werner speaks with his hands occasionally -- unusual for him. When he mentions Felix, his gaze drops briefly. When he mentions Lena, it softens. Then the direct look. Eye contact held. The pronoun shift. The camera is still. No movement, no music change -- just the weight of language doing its work.

---

## Beat 3: "The Weight"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Werner Engel |
| music_track | quiet_gravity.wav |
| transition_in | Werner stands, moves to his desk, retrieves a folder or grants system access |
| transition_out | User accepts the responsibility; Werner returns to his desk |
| emotional_stakes | The trust is real. The danger it creates is invisible. Werner is handing the User the keys to the company's history -- including records that implicate his own son. He doesn't know this. The dramatic irony is for the audience and the future narrative. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | Werner gives the User real responsibility -- access to historical project files spanning the last decade. He frames it as a strategic review: find what worked and what didn't. He does not know that buried in these records are the construction files Felix has been hiding -- evidence of the cover-up that will drive the thriller plot. This beat plants the seed without revealing it. The User receives this as trust; the audience (in retrospect) will see it as the key that unlocked everything. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl9_beat4_mayas_text"}]` |

**narration:**
> Werner reicht dir einen Ordner. Oder gewahrt Zugang zu einem System. Etwas Bedeutendes -- echte Verantwortung.

**narration_translation:**
> Werner hands you a folder. Or grants access to a system. Something meaningful -- real responsibility. He doesn't know that he's also bringing you closer to the old construction files that Felix has been burying for years.

**character_prompt:**
> You are Werner. The emotional moment has passed -- now you are practical again. Stand, move to your desk, and give the User real responsibility. Hand them a folder or grant system access: "Das hier sind die Projektunterlagen der letzten zehn Jahre. Ich mochte, dass du sie durchgehst. Finde, was funktioniert hat und was nicht. Wo wir Geld verloren haben. Wo wir es besser hatten machen konnen." Be matter-of-fact about it -- you've made the emotional gesture, now you return to the language of work. Use du naturally. If the User asks about scope or timeline, be direct: "Nimm dir die Zeit, die du brauchst. Aber komm zu mir, wenn du etwas findest, das dich stutzig macht." You are trusting them with the company's history. You don't know this includes records that implicate your son.

**storyboard:**
> Werner at his desk, opening a drawer. He pulls out a thick folder or turns a monitor toward the User showing a file system. The frame is practical now -- the whisky glasses remain on the side table, but the scene has shifted from personal to professional. Werner's expression is focused, businesslike. The folder or screen fills the lower frame -- the weight of what it contains is visual, not yet understood.

---

## Beat 4: "Maya's Text"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | end_level |
| modality | text_message |
| speaker_name | Maya Leitner |
| music_track | phone_notification.wav |
| sound_effect | text_buzz.wav |
| transition_in | User leaves Werner's office; phone buzzes in pocket |
| transition_out | Text conversation trails off warmly; level ends |
| emotional_stakes | Low. Warmth. Friendship maintained. A tonal shift from the weight of Werner's office to the lightness of Maya's casual energy. If this is the second phone ask, there is a subtle business integration layer underneath the friendship. |
| tempo | moderate |
| expected_duration_seconds | 60 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| required_input_type | PHONE |
| data_field_name | phone |
| narrative_objective | Second phone/email ask if not collected in a previous level. If the User already gave their phone number (check state facts for _user_phone), this is a warm friendship beat -- Maya sends an article about Berlin development and suggests coffee (Jause, in her Austrian way). If the User has NOT given their phone number yet, this is the second ask: Maya reaches out through a temporary channel and asks for a proper number or email. OTP verification if collecting now. Either way, Maya maintains the thread of genuine friendship that will become crucial later in the story. Her texts are in German (she's Austrian, it's her native language) with Austrian expressions mixed in. |
| realtime_config | `{"contact_name": "Maya \u2708\ufe0f", "contact_avatar": "maya_avatar.png", "typing_delay": 1200}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Du verlasst Werners Buro. Dein Telefon summt. Maya.

**narration_translation:**
> You leave Werner's office. Your phone buzzes. Maya.

**character_prompt:**
> You are Maya Leitner. Austrian, native German speaker with a Styrian accent. Your texts are in German -- it's your native language. Mix in Austrian expressions naturally: "Servus," "Jause," "passt schon," "leiwand." Send a casual, friendly text. Check state facts: if the User already gave you their phone number (_user_phone exists), text something warm and specific: "Servus! Hab einen Artikel uber Berlins Stadtentwicklung gefunden -- hab sofort an dich denken mussen. Wie lauft's in der Engel-Welt? Kaffee diese Woche? Ich kenn ein super Lokal auf eine Jause." Be natural, warm, in German. If the User responds in English, you can accommodate with simple German or a mix, but default to German. If the User has NOT given their phone number yet, this is the second ask. Text through whatever temporary channel exists: "Servus, ich bin's, Maya vom Flugzeug! Ich wollte dir schon lang was schicken aber ich verlier immer diesen Chat. Kann ich deine Nummer haben? Oder E-Mail geht auch -- wie's dir passt." Be natural and warm. Don't be pushy -- if they deflect, accept it gracefully: "Passt schon! Der Chat hier funktioniert eh." If they give a number, confirm it warmly: "Super, gespeichert! Schick dir gleich den Artikel." The tone is always light, friendly, real -- Maya is not performing.

**storyboard:**
> The User's phone screen. iMessage or WhatsApp interface. Maya's contact photo -- warm smile, casual. Text bubbles appearing with typing indicator. The corridor of Engel Haus visible in the blurred background. The contrast between Werner's heavy office and Maya's light, friendly texts is the point.

---

## Goals

### Goal: werner_trust_complete

| Field | Value |
|-------|-------|
| name | werner_trust_complete |
| description | Werner switches to du with the User, signifying complete trust and acceptance into the inner circle |
| scope | beat |
| eval_spec | `{"type": "llm", "criteria": "Werner switched to du with the User, signifying complete trust and acceptance into the inner circle. The conversation had genuine emotional weight -- Werner shared reflections on legacy, his children, and what he sees in the User. The pronoun shift was acknowledged or received by the User with appropriate gravity."}` |
| set_fact_key | _werner_du |
| depends_on | `[]` |
