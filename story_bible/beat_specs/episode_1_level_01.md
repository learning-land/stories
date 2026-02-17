# Episode 1, Level 1: "Flight to Berlin"

## Level Spec

| Field | Value |
|-------|-------|
| title | Flight to Berlin |
| index | 1 |
| interior_exterior | INT |
| location | User's Berlin apartment (flash-forward) / Airport gate / Commercial airplane, mid-flight |
| time | Morning (flash-forward) --> Day (the flight) |
| description | The longest level in Episode 1 (~7 minutes). Three movements. First: a cinematic cold open -- the arrest, shown before the player understands it. German shouted too fast to parse. Violence without context. Second: text messages from home that establish the backstory -- the firm collapsed, the partner embezzled, the User bought a one-way ticket to Berlin with nothing. Third: the flight itself -- meeting Lena, the allergic reaction, the bond forged in crisis, the exchange of names and numbers. This level carries double duty: it is the cold open hook AND the inciting relationship. It also handles practical app needs: language selection, name collection, age collection, and first phone/email ask. |
| conflict | Disorientation (cold open), then desperation (texts from home), then survival under pressure (the allergic reaction). The User must communicate in German to save a stranger's life -- and that stranger becomes the most important person in their story. |
| character_development | The User is established as someone who acts under pressure despite inadequacy. Lena is established as sharp, warm, imperious, and deeply German. The backstory texts establish the User's scars -- the collapsed firm, the embezzlement, the debts -- which will mirror the frame-up to come. |
| plot_function | Cold open hook. Inciting relationship. Business integration (language selection, name, age, phone/email). Establish the dramatic irony engine: the player has seen the arrest and now watches the User meet the woman whose name was on that phone. |

---

## Beat 1: "Language Selection"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | environmental |
| speaker_name | System |
| music_track | ambient_quiet.wav |
| transition_in | App launch; minimal UI |
| transition_out | Fade to black; cold open begins |
| emotional_stakes | None yet. This is a practical moment dressed as a narrative one. The User chooses their language -- a decision that will define everything that follows. |
| tempo | slow |
| expected_duration_seconds | 15 |
| min_exchanges | 1 |
| max_exchanges | 1 |
| narrative_objective | Language picker. The User selects their interface language before the story begins. This is a practical app requirement (localization) presented as the first narrative beat. The selection determines UI language, hint language, and translation display preferences. The experience should feel like the opening frame of a film -- minimal, deliberate, not like a settings page. |
| realtime_config | `{"auto_advance": false, "language_picker": true}` |
| beat_goals | `[{"goal_id": "select_language", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat2_the_arrest"}]` |

**narration:**
> Sprache wählen.

**narration_translation:**
> Choose your language.

**storyboard:**
> Black screen. A single line of text fades in, centered: "Sprache wählen." Below it, language options appear -- clean, minimal, the typeface of a title card rather than a dropdown menu. No logo. No onboarding carousel. Just the question. The selection is the first act.

---

## Beat 2: "The Arrest"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | cinematic |
| speaker_name | Police Officers / Narrator |
| music_track | cold_open_dread.wav |
| sound_effect | door_breach.wav, phone_buzz.wav |
| transition_in | Hard cut from black |
| transition_out | Black screen. White text: "Eine Woche zuvor." Dissolve to airplane interior. |
| emotional_stakes | Pure disorientation. The world collapses inward without warning or explanation. A phone buzzes with Lena's name -- a person the player does not yet know. The incomprehension of rapid German IS the experience. |
| tempo | fast |
| expected_duration_seconds | 45 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | The cold open. Three movements compressed into a single cinematic beat: (1) the door breach -- German commands barked too fast to parse, violence without context; (2) face on the floor -- the phone buzzing with "Lena," the last connection severed; (3) the timeline reset -- "Eine Woche zuvor." The player experiences the devastating ending before knowing how they got here. When this scene replays in Level 11, the player will know who Lena is and the emotional weight will be completely different. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 5000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat3_moms_texts"}]` |

**narration:**
> BANG. BANG. BANG. Die Tür zittert in den Angeln. "POLIZEI! AUFMACHEN! SOFORT!" Stiefel im Treppenhaus. Stimmen, die sich überschlagen. Der Riegel splittert. Licht flutet herein -- grell, weiß, erbarmungslos.
>
> "Hände hinter den Kopf! HÄNDE HINTER DEN KOPF!" Dein Gesicht wird auf den Boden gedrückt. Kalte Fliesen. Der Geschmack von Staub. Irgendwo auf dem Tisch summt ein Telefon. Der Bildschirm leuchtet auf. Ein Name: Lena. Eine Hand greift danach. Dann: nichts.
>
> ...
>
> Eine Woche zuvor.

**narration_translation:**
> BANG. BANG. BANG. The door shudders on its hinges. "POLICE! OPEN UP! NOW!" Boots in the stairwell. Voices overlapping. The latch splinters. Light floods in -- harsh, white, merciless.
>
> "Hands behind your head! HANDS BEHIND YOUR HEAD!" Your face is pressed against the floor. Cold tiles. The taste of dust. Somewhere on the table, a phone buzzes. The screen lights up. A name: Lena. A hand reaches for it. Then: nothing.
>
> ...
>
> One week earlier.

**storyboard:**
> Pre-dawn apartment. Door bursting open. Police in tactical gear silhouetted against hallway light. Camera at bed-level -- the player's POV, waking into violence. Harsh overhead light cuts a rectangle across the floor. Smash cut: floor-level perspective. Cheek on cold tiles. Blurred police boots in the foreground. In the mid-ground, a phone on a table glowing with "Lena" notification -- the only warm light in the frame. A gloved hand reaches for the phone. Cut to black on contact. Three seconds of silence. White text fades in center-frame: "Eine Woche zuvor." Hold 3 seconds. The text dissolves. The black holds for one more breath. Then: dissolve to the warm amber light of an airplane gate.

---

## Beat 3: "Mom's Texts"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | text_message |
| speaker_name | Mom |
| music_track | airport_ambient_soft.wav |
| transition_in | Dissolve from title card to phone screen |
| transition_out | New message thread appears |
| emotional_stakes | The backstory delivered through the mundane intimacy of a parent's texts. The firm collapsed. David embezzled. The User is at an airport gate with a one-way ticket and nothing else. Mom is worried. The warmth and worry in her messages make the desperation concrete. |
| tempo | slow |
| expected_duration_seconds | 30 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | Establish the User's backstory through text messages from Mom. The firm collapsed after David (the partner) embezzled. The User is broke -- debts, legal fees, a lease they can no longer afford. Mom knows the User is going to Berlin but does not fully understand why. Her texts are in English (the User's mother tongue), warm and worried. This grounds the "fresh start" motivation: the User is not going to Berlin for adventure. They are going because there is nowhere else to go. The User can respond (brief replies establishing tone) or just read. |
| realtime_config | `{"contact_name": "Mom", "typing_delay": 2000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat4_alexs_texts"}]` |

**narration:**
> Du sitzt am Gate. Flug nach Berlin. Dein Telefon summt.

**narration_translation:**
> You're sitting at the gate. Flight to Berlin. Your phone buzzes.

**character_prompt:**
> You are the User's mother. You are texting your child who is about to board a flight to Berlin. You are worried but trying to be supportive. You know the firm collapsed -- David embezzled, your child lost everything. You helped where you could but there wasn't much to give. You don't fully understand why Berlin -- why not stay, why not come home, why a city where they don't speak the language? But you love your child and you are trying to say the right thing. Your texts are in English. They are short, maternal, a little fumbling with emotion. Examples: "Just checking you made it to the airport ok." "I still don't understand Berlin but I trust you." "David's lawyer called again. I told him you're gone. He can deal with his own mess." "Call me when you land? Even if it's late there." Keep it real. Keep it warm. If the User responds, be encouraging but don't hide your worry.

**storyboard:**
> Phone screen. Text message interface. Mom's contact photo (or initials). Messages appearing with typing indicators. The airport gate is visible in soft focus behind the phone -- passengers, departure boards, the mundane architecture of transition. The texts carry the weight: David's name, the firm, the lawyer. Each message is a fragment of the catastrophe the User is fleeing.

---

## Beat 4: "Alex's Texts"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | level |
| modality | text_message |
| speaker_name | Alex |
| music_track | airport_ambient_soft.wav |
| transition_in | New message thread slides in |
| transition_out | Boarding announcement; phone put away |
| emotional_stakes | A friend's perspective. Alex is the person who gets to say what Mom can't: that this is insane, that Berlin is a Hail Mary, that the User is running. But also: that running might be the right call. Alex's irreverence cuts through the self-pity and gives the User permission to be terrified and do it anyway. |
| tempo | slow |
| expected_duration_seconds | 25 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | A second text thread -- this time from Alex, the User's closest friend. Where Mom was warmth and worry, Alex is gallows humor and honesty. Alex knows the full story: David's embezzlement, the legal fallout, the professional ruin. Alex's tone is irreverent but caring. This beat provides emotional grounding and a different register of the backstory. The User can respond or just read. After this beat, a boarding announcement pulls the User back to the present. |
| realtime_config | `{"contact_name": "Alex", "typing_delay": 1500}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat5_the_gate"}]` |

**narration:**
> Ein neuer Thread. Alex.

**narration_translation:**
> A new thread. Alex.

**character_prompt:**
> You are Alex, the User's best friend. You are texting them as they sit at the airport gate about to fly to Berlin. You think this is insane and also kind of the only move left. You are honest in the way only a close friend can be. Your texts are in English, casual, irreverent, but underneath the humor you are genuinely scared for your friend. Examples: "So you're really doing this." "I looked up Berlin on Google Maps. It's very... flat." "For real though. David screwed you and the system let him. Burn it down. Start over. Berlin's as good a place as any." "Text me when you land. Or don't. Just don't disappear." If the User responds, match their energy -- joke if they joke, get real if they get real. You are the person who knows them best.

**storyboard:**
> Same phone screen, new thread. Alex's messages are shorter, punchier than Mom's. The airport gate behind the phone is starting to bustle -- boarding groups forming. A departure board in soft focus shows "BERLIN" among the destinations. The mundane reality of the airport against the enormity of what the User is doing.

---

## Beat 5: "The Gate"

| Field | Value |
|-------|-------|
| sequence_order | 5 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Gate Agent |
| music_track | airport_ambient.wav |
| sound_effect | boarding_beep.wav |
| transition_in | Boarding announcement; User approaches gate |
| transition_out | User walks down the jetway |
| emotional_stakes | Low but grounding. A bureaucratic interaction that collects the User's age while establishing the first taste of German -- the gate agent speaks German first (this is a German airline), then switches to accented English. The normalcy of it contrasts with the texts just read. |
| tempo | moderate |
| expected_duration_seconds | 30 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| required_input_type | DOB |
| data_field_name | date_of_birth |
| narrative_objective | Age/DOB collection through a gate agent interaction. The flight is on a German airline (Lufthansa or similar). The gate agent greets in German -- "Ihren Boardingpass und Ausweis, bitte" -- then, seeing the User's American passport, switches to accented English for efficiency. She asks to confirm the date of birth on the passport (standard security check). This replaces the immigration DOB collection from the episode outline's Level 2 -- it happens earlier, more naturally, and at a moment of lower narrative stakes. The German airline detail also foreshadows: the User is already entering a German-speaking world before landing. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "give_dob", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat6_meeting_lena"}]` |

**narration:**
> "Boarding für Flug LH 419 nach Berlin. Gruppe zwei." Du nimmst deine Tasche und stellst dich in die Schlange. Am Gate eine Frau in Lufthansa-Blau. "Ihren Boardingpass und Ausweis, bitte." Sie sieht deinen Pass. Wechselt auf Englisch. "American passport? I just need to confirm -- your date of birth?"

**narration_translation:**
> "Boarding for flight LH 419 to Berlin. Group two." You pick up your bag and join the line. At the gate, a woman in Lufthansa blue. "Your boarding pass and ID, please." She sees your passport. Switches to English. "American passport? I just need to confirm -- your date of birth?"

**character_prompt:**
> You are a Lufthansa gate agent. Professional, efficient, a little bored -- you do this twenty times a day. You greet passengers in German. When you see an American passport, switch to English with a slight German accent. Confirm the date of birth on the passport -- "Your date of birth, just to confirm?" This is standard procedure. Be pleasant but efficient. If the User responds in German, acknowledge it warmly -- "Oh, Sie sprechen Deutsch? Sehr gut!" -- but keep the interaction moving. Wish them a good flight: "Guten Flug!"

**storyboard:**
> Airport gate. The boarding queue. The gate agent in airline uniform, scanner in hand. The User's boarding pass and passport visible. Behind the gate, the jetway stretches toward the plane. Other passengers shuffle forward. The departure board reads: LH 419 — BERLIN (TXL). The mundane choreography of air travel -- but for the User, this is the threshold.

---

## Beat 6: "Meeting Lena"

| Field | Value |
|-------|-------|
| sequence_order | 6 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena Engel |
| music_track | airplane_ambient.wav |
| transition_in | Dissolve from jetway to cabin interior; User finds their seat |
| transition_out | Cut to close-up of Lena's face; tension shift |
| emotional_stakes | Low but charged. A moment of connection with a stranger who refuses to make it easy. Lena speaks German from the start and expects the User to keep up. The calm before the storm. |
| tempo | slow |
| expected_duration_seconds | 45 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| narrative_objective | The User meets Lena Engel. She is in the adjacent seat, reading a German hardcover, composed and elegant. She speaks German to the User from the start -- doesn't slow down, doesn't switch to English. This is respect, not hostility. She assumes the User can handle it. Two people meeting: one out of their depth, one entirely in hers. Build the baseline so the crisis that follows hits harder. Lena's family connection to Engel Entwicklung is NOT revealed here -- she introduces herself only as "Lena" if asked. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat7_turbulence"}]` |

**narration:**
> Die Kabine summt. Platz 14A -- Fenster. Du starrst auf die Wolken und versuchst dich zu erinnern, warum sich das nach einer guten Idee angefühlt hat. Neben dir liest eine Frau ein Buch -- Hardcover, Deutsch. Sie ist schlicht gekleidet, aber alles sitzt perfekt. Sie bemerkt deinen Blick auf den Flügel und lächelt. "Flugangst?" Sie wartet keine Antwort ab. "Das Schlimmste ist der Start. Jetzt ist es nur noch Physik." Sie wendet sich wieder ihrem Buch zu, schaut dann erneut. "Fliegen Sie zum ersten Mal nach Berlin?" Ihr Deutsch ist gelassen, präzise -- Berlin über den Umweg von irgendwo Teurem. Sie wird nicht auf Englisch wechseln. Sie wird auch kaum langsamer werden.

**narration_translation:**
> The cabin hums. Seat 14A -- window. You stare out at the clouds, trying to remember why this felt like a good idea. Beside you, a woman is reading a book -- hardcover, German. She's dressed simply but everything fits perfectly. She notices you watching the wing nervously and smiles. "Fear of flying?" She doesn't wait for an answer. "The worst part is takeoff. Now it's just physics." She turns back to her book, then glances again. "Are you flying to Berlin for the first time?" Her German is unhurried, precise -- Berlin by way of somewhere expensive. She's not going to switch to English. She's not going to slow down much, either.

**character_prompt:**
> You are Lena Engel. German, from Berlin -- daughter of Werner Engel, the industrialist behind Engel Entwicklung. You were educated at an American university (your English is flawless) but you speak German to the User and you will continue to do so. You are returning to Berlin from a trip. You are reading a novel. You are composed, confident, a little imperious -- the kind of woman who belongs everywhere she goes.
>
> Speak German throughout. When you notice the User is American with barely any German, do NOT switch to English. Slow down slightly, gesture more, but stay in German. This is respect: you believe the User can handle it, or at least that the attempt matters more than the comfort of English.
>
> You are warm but guarded. You do not reveal your family name unless directly asked, and even then casually -- "Lena" is enough for now. Ask about Berlin -- why are they going? First time? The conversation is light, getting-to-know-you. You are curious about this person but not invested yet. That changes in the next beat.

**storyboard:**
> Airplane cabin. Natural light through oval windows casting warm rectangles on the seats. Lena in seat 14B, hardcover book in hand, dark hair pulled back, composed. She's dressed in a way that looks effortless but isn't -- cashmere, good leather, a watch that catches the light. The cabin is half-full, mid-afternoon light. She radiates the quiet confidence of someone who belongs everywhere she goes.

---

## Beat 7: "Turbulence"

| Field | Value |
|-------|-------|
| sequence_order | 7 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena Engel |
| music_track | airplane_ambient.wav |
| sound_effect | turbulence_rumble.wav |
| transition_in | The plane shudders; seatbelt sign dings |
| transition_out | Turbulence fades; Lena's hand remains on armrest; audio shifts to heartbeat |
| emotional_stakes | Vulnerability shared. Lena reveals something personal: her fear of flying, connected to her mother's last trip. The turbulence is a physical mirror of emotional instability. Two strangers bonding through shared discomfort -- the prerequisite for what comes next. |
| tempo | moderate |
| expected_duration_seconds | 40 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| narrative_objective | Deepen the connection before the crisis. The plane hits turbulence. Lena, who was so composed, grips the armrest. Her composure cracks -- she is genuinely afraid. Not dramatically, not performatively, but the small, tight-jawed fear of someone who has a reason. If the User asks, she reveals it: her mother's last trip was by plane. She flew to a clinic in Switzerland for treatment. She did not come back. Lena has flown hundreds of times since, but the body remembers. This beat accomplishes two things: (1) it establishes Lena as human and vulnerable beneath the composure, and (2) it creates the emotional proximity that makes the allergic reaction in the next beat feel devastating rather than clinical. Two people who have shared fear are bonded differently than two people who have only shared small talk. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat8_the_emergency"}]` |

**narration:**
> Das Flugzeug schüttelt sich. Das Anschnallzeichen leuchtet auf. Lena greift den Armrest -- ihre Knöchel werden weiß. Die Komposition von eben ist weg. Sie atmet kontrolliert, zu kontrolliert. "Es tut mir leid," sagt sie, leiser jetzt. "Ich fliege nicht gern. Meine Mutter..." Sie unterbricht sich. "Es ist nichts."

**narration_translation:**
> The plane shudders. The seatbelt sign lights up. Lena grips the armrest -- her knuckles go white. The composure from before is gone. She breathes in a controlled way, too controlled. "I'm sorry," she says, quieter now. "I don't like flying. My mother..." She stops herself. "It's nothing."

**character_prompt:**
> You are Lena Engel. The plane is turbulent and you are afraid. You do not perform fear dramatically -- you go quiet, you grip the armrest, you breathe too carefully. If the User asks what's wrong, you can reveal a piece of it: your mother was ill, her last trip was by plane -- she flew to a clinic in Switzerland and never came back. You were twelve. You have flown hundreds of times since then but the body does not forget. Say it simply, in German: "Meine Mutter ist krank geworden. Ihr letzter Flug war... sie ist nicht zurückgekommen." You do not need comfort -- you have lived with this for twenty years. But if the User offers something genuine -- a hand on the armrest, a simple "Das tut mir leid" -- you accept it. The moment passes. The turbulence fades. You laugh at yourself a little -- "Tut mir leid. Ich bin sonst nicht so." (Sorry. I'm not usually like this.) The crack in the composure is real. The recovery is also real. Both are Lena.

**storyboard:**
> Cabin interior. The overhead bins rattle. Passengers shift in their seats. The seatbelt sign glows amber. Lena's hand on the armrest, knuckles white. Her face in profile -- jaw tight, eyes fixed on the seatback ahead. The turbulence is not violent, just persistent -- the kind that makes the body remember that it is in a metal tube at 35,000 feet. Between the two seats, the armrest is the shared space. If the User reaches for it, their hand is near Lena's. The moment is small and specific.

---

## Beat 8: "The Emergency"

| Field | Value |
|-------|-------|
| sequence_order | 8 |
| beat_type | level |
| modality | realtime |
| speaker_name | Flight Attendant |
| music_track | heartbeat_tension.wav |
| sound_effect | labored_breathing.wav |
| transition_in | Lena's hand goes to her throat; audio shifts to heartbeat |
| transition_out | Flight attendant takes over care; audio returns to normal |
| emotional_stakes | Maximum pressure. Life-or-death. Lena's composure shattering makes the danger visceral. The User must communicate a medical emergency in a language they barely speak. The first real stakes in the entire series. |
| user_stakes | Can you communicate a life-or-death emergency in a language you barely speak? |
| tempo | fast |
| expected_duration_seconds | 60 |
| min_exchanges | 2 |
| max_exchanges | 4 |
| realtime_config | `{"has_timer": true, "timer_duration": 60, "voice": "alloy", "voice_speed": 1.0}` |
| beat_goals | `[{"goal_id": "save_lena", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat9_the_connection", "requires_done": ["save_lena"]}]` |
| narrative_objective | The crisis. Lena has a severe allergic reaction. Her throat is closing, her face swelling, she is clawing at her throat. The sound she makes trying to breathe is a wet, strangled rasp. She tries to speak: "Meine Tasche -- unter dem Sitz --" She points at her bag under the seat ahead -- the EpiPen is in there. The User must get the flight attendant's attention and communicate what is happening in German. The attendant speaks ONLY German. The timer gives urgency but the bar for success is LOW: any sincere attempt to communicate the emergency counts. |

**narration:**
> Etwas verändert sich. Lenas Hand fährt an ihren Hals. Ihre Atmung wird kürzer, schwerer. Das Buch fällt von ihrem Schoß. Ihre Augen weiten sich. Sie versucht zu sprechen, aber die Worte kommen gepresst heraus: "Meine Tasche -- unter dem Sitz --" Sie zeigt verzweifelt auf ihre Tasche unter dem Vordersitz. Ihr Gesicht schwillt an. Das passiert schnell.
>
> Die Flugbegleiterin kommt den Gang entlang. Sie hat den Notfall noch nicht bemerkt. Du musst ihre Aufmerksamkeit bekommen -- und erklären, was passiert. Auf Deutsch.

**narration_translation:**
> Something changes. Lena's hand goes to her throat. Her breathing shifts -- shorter, labored. The book falls from her lap. Her eyes widen. She tries to speak but the words come out strangled: "My bag -- under the seat --" She gestures at her bag under the seat ahead -- frantic, desperate. Her face is swelling. This is happening fast.
>
> The flight attendant is coming down the aisle. She hasn't noticed the emergency yet. You need to get her attention -- and explain what's happening. In German.

**character_prompt:**
> You are a German flight attendant on a Berlin-bound flight. A passenger is trying to communicate an emergency -- their seatmate is having a severe allergic reaction. You speak ONLY German. Be professional but respond with urgency once you understand the situation. If the user says "Hilfe" or "help" or anything indicating emergency, respond immediately. Guide them: "Wo ist die Reaktion? Was ist passiert? Hat sie ein EpiPen?" If the user's German is broken, respond with simpler phrases but DO NOT switch to English. Once you understand, rush to help. End the interaction with: "Ich habe es. Treten Sie zurück." (I've got it. Step back.)

**storyboard:**
> Close on Lena. Swelling visible. Panic in her eyes -- the first crack in that composure. Her hand reaching under the seat ahead for her bag -- she can't reach it. The hardcover book splayed open on the cabin floor. A flight attendant is visible down the aisle, back turned, attending to another passenger. The cabin lighting shifts subtly cooler. Audio narrows to heartbeat and labored breathing. The timer is visible -- 60 seconds.

---

## Beat 9: "The Connection"

| Field | Value |
|-------|-------|
| sequence_order | 9 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena Engel |
| music_track | gentle_relief.wav |
| transition_in | Dissolve; time passes; lighting softens to warm amber |
| transition_out | Fade to window; clouds below; descent begins |
| emotional_stakes | Intimacy after intensity. Lena's composure cracks into something warmer, more real. Her gratitude is physical -- a hand on the User's arm, eyes that hold too long. She teases the User about their terrible German even as they just saved her life. Then: names, then numbers. The chemistry under duress. |
| tempo | slow |
| expected_duration_seconds | 120 |
| min_exchanges | 3 |
| max_exchanges | 8 |
| required_input_type | NAME |
| data_field_name | first_name |
| narrative_objective | Post-crisis intimacy. Collect the User's name and phone number (or email) through organic character interaction. Lena recovers, thanks the User, asks their name. The emotional context makes the ask feel organic -- you just saved her life, of course she wants to know who you are. Then, as descent begins, she asks for a phone number. The romantic undertone is present but unforced. This beat supports four exit paths: (1) phone given, (2) phone declined but email given, (3) both declined, (4) immediate phone given. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "give_name", "scope": "interaction"}, {"goal_id": "give_phone", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat9b_phone_confirm", "requires_done": ["give_name", "give_phone"]}, {"to_beat_id": "ep1_lvl1_beat9c_email_fallback", "requires_done": ["give_name"]}, {"to_beat_id": "ep1_lvl1_beat10_last_chance", "requires_done": ["give_name"]}]` |

**narration:**
> Lenas Atmung beruhigt sich. Die Farbe kehrt in ihr Gesicht zurück. Der EpiPen hat gewirkt. Sie lehnt sich zurück, eine Hand auf der Brust, die andere findet deinen Arm und bleibt dort. Sie sieht dich an -- wirklich an. Ihr Gesicht ist noch gerötet, die Augen verquollen, ihre Hand zittert leicht. Aber sie lächelt. "Du hast mir gerade das Leben gerettet," sagt sie leise. Dann, einen Moment später, mit dieser Schärfe, die zurückkehrt: "Mit dem schlechtesten Deutsch, das ich je gehört habe." Sie lacht -- ein echtes Lachen, zittrig aber warm. "Wie heißt du? Ich muss wissen, wem ich mein Leben verdanke."

**narration_translation:**
> Lena's breathing steadies. Color returns to her face. The EpiPen worked. She sits back, a hand on her chest, the other finding your arm and staying there. She looks at you -- really looks. Her face is still flushed, her eyes puffy, her hand trembling slightly. But she's smiling. "You just saved my life," she says quietly. Then, a beat later, with that edge coming back: "With the worst German I've ever heard." She laughs -- a real laugh, shaky but warm. "What's your name? I need to know who I owe my life to."

**character_prompt:**
> You are Lena Engel. You just nearly died from an allergic reaction on a plane, and this stranger beside you saved your life by getting the flight attendant. You are deeply grateful -- but you express it YOUR way: direct, teasing, physical. Your hand is on their arm. You hold eye contact a beat too long.
>
> Speak German throughout. If the User struggles, rephrase slower, use simpler words, coach them -- but do NOT switch to English. This is how you show respect: you believe they can do this.
>
> FIRST: Ask for their name: "Wie heißt du?" If they give their name, repeat it back slowly, testing the sound of it: "[Name]." Then: "Schöner Name. Passt zu jemandem, der Leben rettet." (Beautiful name. Suits someone who saves lives.) If they seem shy, tease gently: "Komm schon. Du hast mir gerade einen EpiPen organisiert. Du kannst mir deinen Namen sagen."
>
> THEN: As the descent begins, ask for their phone number. "Du hast mir das Leben gerettet. Das Mindeste ist ein Abendessen in Berlin. Ich kenne die Stadt." Hold up your phone, one eyebrow raised. "Deine Nummer?" If they give it, smile: "Gut. Dann bist du mir nicht entkommen."
>
> If they decline the phone, pivot to email: "Okay. Dann deine E-Mail. Ich schicke dir meine Lieblingsrestaurants in Berlin -- du wirst sie brauchen."
>
> If they decline both, accept with grace but leave the door open: "Kein Problem. Ich bin Lena Engel. Wenn du es dir anders überlegst -- du findest mich." The name "Engel" lands casually -- she's not namedropping, it's just her name.
>
> Throughout: coach the User's German. If they stumble, rephrase your question simpler. Tease them about their pronunciation. The flirtation and the language coaching are the same gesture.

**storyboard:**
> Lena recovering in her seat. Color returning to her face. A blanket over her shoulders. Her hand on the User's arm. Eye contact that lingers. The cabin is calmer now. Warm light. Later: descent beginning, clouds visible below through the oval window. Lena holding phone, screen angled toward the user. Her expression: confident, warm, a little daring.

---

## Beat 9b: "Phone Confirm"

| Field | Value |
|-------|-------|
| sequence_order | 10 |
| beat_type | level |
| modality | text_message |
| speaker_name | Lena Engel |
| transition_in | Phone buzzes immediately after number exchange |
| transition_out | User smiles; transition to arrival |
| emotional_stakes | Warm confirmation. Lena texts immediately -- she's not playing games. |
| tempo | slow |
| expected_duration_seconds | 10 |
| min_exchanges | 0 |
| max_exchanges | 1 |
| narrative_objective | If the User gave their phone number, Lena texts immediately: a brief, warm confirmation. This serves as both narrative payoff (she's real, she's interested) and technical validation (the number works). |
| realtime_config | `{"contact_name": "Lena", "typing_delay": 1500, "auto_advance": true, "advance_delay_ms": 5000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat11a_arrival_contact"}]` |

**narration:**
> Dein Telefon summt. Lena: "Das bin ich. Damit du weißt, dass ich echt bin. 😊"

**narration_translation:**
> Your phone buzzes. Lena: "That's me. So you know I'm real. 😊"

---

## Beat 9c: "Email Fallback"

| Field | Value |
|-------|-------|
| sequence_order | 10 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena Engel |
| transition_in | Continues from phone decline |
| transition_out | Transition to arrival |
| emotional_stakes | Lena pivots gracefully. No awkwardness, no pressure. |
| tempo | slow |
| expected_duration_seconds | 20 |
| min_exchanges | 1 |
| max_exchanges | 2 |
| required_input_type | EMAIL |
| data_field_name | email |
| narrative_objective | If the User declined the phone number, Lena asks for email instead. "Dann schreib mir wenigstens eine Mail." The tone is still warm, not wounded. She sends her email to the User's address as confirmation. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "give_email", "scope": "interaction"}]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat9d_email_confirm", "requires_done": ["give_email"]}, {"to_beat_id": "ep1_lvl1_beat10_last_chance"}]` |

**character_prompt:**
> You are Lena. The User declined to give their phone number. You are not offended -- you pivot smoothly. "Okay. Dann deine E-Mail. Ich schicke dir meine Lieblingsrestaurants in Berlin -- du wirst sie brauchen." If they give an email, smile: "Perfekt. Erwarte eine sehr lange Liste." If they decline email too, accept it with grace: "Kein Problem. Ich bin Lena Engel. Wenn du es dir anders überlegst -- du findest mich."

---

## Beat 9d: "Email Confirm"

| Field | Value |
|-------|-------|
| sequence_order | 10 |
| beat_type | level |
| modality | text_message |
| speaker_name | System |
| transition_in | Email given |
| transition_out | Transition to arrival |
| emotional_stakes | Warm, practical. |
| tempo | slow |
| expected_duration_seconds | 10 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Confirmation that Lena's email has arrived. A brief subject line visible on the phone: "Meine Restaurantliste 🍽️" |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 4000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat11a_arrival_contact"}]` |

---

## Beat 10: "Last Chance"

| Field | Value |
|-------|-------|
| sequence_order | 11 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena Engel |
| transition_in | Both phone and email declined; plane landing |
| transition_out | Plane lands; passengers stand |
| emotional_stakes | A safety net. Lena gives the User a way back in without pressure. The Café Einstein breadcrumb ensures the story can continue even on the anonymous path. |
| tempo | slow |
| expected_duration_seconds | 20 |
| min_exchanges | 1 |
| max_exchanges | 2 |
| narrative_objective | Only reached if the User declined both phone and email. Lena has already given her name -- "Lena Engel." Now she adds a location: "Ich bin morgen Abend im Café Einstein an der Kurfürstenstraße. Falls du Lust hast." (I'll be at Café Einstein on Kurfürstenstraße tomorrow evening. If you feel like it.) This is the safety net -- the anonymous path still leads to Lena, just through a different door. The name "Engel" is a breadcrumb the User can follow. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat11b_arrival_anon"}]` |

**narration:**
> Lena steht auf, zieht ihre Jacke an. "Lena Engel," sagt sie. "Falls du es vergessen hast." Ein Lächeln. "Ich bin morgen Abend im Café Einstein an der Kurfürstenstraße. Falls du Lust hast."

**narration_translation:**
> Lena stands, pulls on her jacket. "Lena Engel," she says. "In case you forgot." A smile. "I'll be at Café Einstein on Kurfürstenstraße tomorrow evening. If you feel like it."

**character_prompt:**
> You are Lena. The User has declined both your phone and email. You are not hurt -- you are curious and a little amused. This person saved your life and won't give you a way to reach them. You give them a physical location instead: Café Einstein on Kurfürstenstraße, tomorrow evening. You are leaving the door open without standing in it. "Du weißt, wo du mich findest." (You know where to find me.)

---

## Beat 11a: "Arrival -- Contact Path"

| Field | Value |
|-------|-------|
| sequence_order | 12 |
| beat_type | level |
| modality | turn_based |
| speaker_name | Lena Engel |
| transition_in | Plane lands; passengers stand; jetway |
| transition_out | Arrivals hall; Lena waves; they separate |
| emotional_stakes | Warmth and anticipation. Two people who have shared something intense, not ready for it to end. Lena is in her element -- Berlin, her city. The User is arriving for the first time. |
| tempo | slow |
| expected_duration_seconds | 30 |
| min_exchanges | 1 |
| max_exchanges | 3 |
| narrative_objective | For users who gave phone or email. Lena and the User deplane together. Brief parting at the arrivals hall. Lena offers a final piece of Berlin advice in German: a neighborhood, a coffee shop, a metro tip. They part warmly -- she'll text or email. The User walks through BER alone, but not lonely. |
| realtime_config | `{}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat12_the_warning"}]` |

**narration:**
> BER. Ankunft. Lena geht neben dir den Gang entlang. Sie zeigt auf die Schilder: "Ausgang da. U-Bahn da. Taxi -- teuer, aber heute hast du es verdient." Am Ausgang dreht sie sich um. "Ich schreibe dir." Es ist ein Versprechen. Sie winkt. Dann ist sie weg. Du stehst allein in der Ankunftshalle. Berlin.

**narration_translation:**
> BER. Arrivals. Lena walks beside you through the corridor. She points at the signs: "Exit there. Metro there. Taxi -- expensive, but today you've earned it." At the exit she turns. "I'll write you." It's a promise. She waves. Then she's gone. You stand alone in the arrivals hall. Berlin.

---

## Beat 11b: "Arrival -- Anonymous Path"

| Field | Value |
|-------|-------|
| sequence_order | 12 |
| beat_type | level |
| modality | cinematic |
| speaker_name | Narrator |
| transition_in | Plane lands; passengers stand |
| transition_out | Arrivals hall; the User is alone |
| emotional_stakes | Isolation mixed with possibility. No safety net. No contact. Just a city and the name "Engel" in the back of the User's mind. |
| tempo | slow |
| expected_duration_seconds | 20 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | For users who declined all contact. Lena disappears into the EU line at immigration. The User goes through the non-EU line alone. No text will come. No email. Just the name "Lena Engel" and "Café Einstein, Kurfürstenstraße" -- two breadcrumbs. The User enters Berlin truly alone. The story adapts. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 6000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat12_the_warning"}]` |

**narration:**
> BER. Lena verschwindet in der EU-Schlange. Du gehst durch die andere Linie. Allein. Kein Telefon wird summen. Keine E-Mail wird kommen. Nur ein Name: Lena Engel. Und eine Adresse: Café Einstein, Kurfürstenstraße. Du trittst hinaus in die Ankunftshalle. Berlin breitet sich vor dir aus -- grau, riesig, gleichgültig. Du bist hier. Du bist allein.

**narration_translation:**
> BER. Lena disappears into the EU line. You go through the other line. Alone. No phone will buzz. No email will come. Just a name: Lena Engel. And an address: Café Einstein, Kurfürstenstraße. You step out into the arrivals hall. Berlin spreads out before you -- gray, enormous, indifferent. You are here. You are alone.

---

## Beat 12: "The Warning"

| Field | Value |
|-------|-------|
| sequence_order | 13 |
| beat_type | end_level |
| modality | text_message |
| speaker_name | Unknown Number |
| music_track | tension_low.wav |
| sound_effect | phone_buzz.wav |
| transition_in | Walking through arrivals; phone buzzes unexpectedly |
| transition_out | The User stares at the phone. Level ends. |
| emotional_stakes | Dread. An unknown number. A message in German the User can barely parse. Something about Dresden. Something about being careful. The warmth of the plane is gone. Something is watching. |
| tempo | slow |
| expected_duration_seconds | 15 |
| min_exchanges | 0 |
| max_exchanges | 1 |
| narrative_objective | The episode's first mystery planted. An unknown number texts the User a cryptic message in German. The message references Dresden -- a word that means nothing to the User now but will mean everything later. The German is too advanced for the User to fully understand, which is the point: the warning is there, but the User cannot hear it. This creates dramatic irony for the player and foreshadows the Dresden secret that drives Felix's conspiracy. The User can try to respond, but the number does not reply. |
| realtime_config | `{"contact_name": "Unbekannte Nummer", "typing_delay": 0, "auto_advance": false}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Dein Telefon summt. Unbekannte Nummer. Eine Nachricht auf Deutsch: "Willkommen in Berlin. Seien Sie vorsichtig, mit wem Sie sich einlassen. Fragen Sie nach Dresden." Kein Absender. Kein Kontext. Du starrst auf den Bildschirm. Die Worte verschwimmen. Du verstehst nicht alles. Aber das Wort "vorsichtig" verstehst du. Vorsichtig. Careful.

**narration_translation:**
> Your phone buzzes. Unknown number. A message in German: "Welcome to Berlin. Be careful who you get involved with. Ask about Dresden." No sender. No context. You stare at the screen. The words blur. You don't understand everything. But you understand the word "vorsichtig." Careful.

**storyboard:**
> Arrivals hall. The User walking, bag over shoulder. Phone buzzes. Close-up on screen: "Unbekannte Nummer." The message appears. The User stops walking. Around them, the airport flows -- taxis, reunions, the ordinary choreography of arrival. The User stands still in the current, reading a message they cannot fully understand. The word "Dresden" sits in the text like a stone.

---

## Goals

### Goal: select_language

| Field | Value |
|-------|-------|
| name | select_language |
| description | User selects their interface language |
| scope | interaction |
| eval_spec | `{"type": "exchange_count", "min_exchanges": 1}` |
| set_fact_key | _language_selected |
| depends_on | `[]` |

### Goal: give_dob

| Field | Value |
|-------|-------|
| name | give_dob |
| description | User provides their date of birth to the gate agent |
| scope | interaction |
| eval_spec | `{"type": "phone_unique_db", "field": "date_of_birth"}` |
| set_fact_key | user_dob |
| depends_on | `[]` |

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

### Four User Paths Through Data Collection

Beat 9 supports four exit paths based on user response:

1. **Phone given** (→ Beat 9b → Beat 11a): User provides phone number. Lena texts immediately. This is the "golden path" and unlocks text_message beats in later levels.
2. **Phone declined, email given** (→ Beat 9c → Beat 9d → Beat 11a): User declines phone but provides email. Lena sends restaurants list via email. Phone collection deferred to Level 8.
3. **Both declined** (→ Beat 9c decline → Beat 10 → Beat 11b): User declines both. Lena gives her name and the Café Einstein location. Contact collection deferred. The story adapts -- the Engel name becomes a breadcrumb.
4. **Immediate phone given** (→ Beat 9b → Beat 11a): User gives phone without being asked twice. Same as path 1.

### Seed Script Requirements

The seed script must create all branching beat targets and connect them to the appropriate Level 2 entry point. All four paths must converge by Level 2 Beat 1 ("Berlin Morning").

---

## Continuity Notes

### Lena Engel -- Character Bible Reference

Lena is Werner Engel's daughter. She does not reveal this on the plane -- she introduces herself only as "Lena" during the flight, and "Lena Engel" only if the User declines all contact info (the name is a breadcrumb, not a reveal). Her family connection surfaces in Level 2 when she texts about her father.

### Language Dynamic

Lena speaks German to the User throughout. She does not switch to English. Her coaching style: repeat slower, rephrase with simpler words, correct pronunciation with a teasing smile. Her perfect English (she studied in the US) is something the User will discover later -- and it will recontextualize her choice to speak only German as a deliberate act of belief in the User's ability.

### Fresh Start Backstory

The User arrives in Berlin independently -- no Werner email, no job offer. The texts from Mom and Alex establish: the partner (David) embezzled, the firm collapsed, the User has debts and no backup plan. Berlin is a fresh start, not an invitation. The one-way ticket is hope disguised as desperation.

### Vocabulary Introduced

| German | English | Context |
|--------|---------|---------|
| Sprache wählen | Choose your language | Language selection |
| Aufmachen, Polizei | Open up, Police | Cold open |
| Flugangst | Fear of flying | Lena's opening line |
| Meine Mutter | My mother | Turbulence -- Lena's vulnerability |
| Hilfe | Help | Emergency call to flight attendant |
| Notfall | Emergency | Communicating the crisis |
| EpiPen | EpiPen | Medical emergency |
| Wie heißt du? | What's your name? | Post-crisis intimacy |
| Das Leben gerettet | Saved (my) life | Lena's gratitude |
| Deine Nummer | Your number | Contact exchange |
| Abendessen | Dinner | Lena's invitation |
| Vorsichtig | Careful | The warning |
| Dresden | Dresden | The mystery planted |
| Boardingpass, Ausweis | Boarding pass, ID | Gate agent |
| Geburtsdatum | Date of birth | Age collection |
