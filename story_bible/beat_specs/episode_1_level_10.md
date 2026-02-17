# Episode 1, Level 10: "The Shadows"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Shadows |
| index | 10 |
| interior_exterior | INT |
| location | Various -- Max's private meeting, Petra's office late at night, Felix's contacts |
| time | Over weeks (montage compression -- the conspiracy forming) |
| description | The conspiracy takes shape. Three people who don't trust each other find a common enemy: you. The level employs perspective shifts -- the player sees into the conspirators' world through cinematic beats, then returns to the User's perspective to feel the atmospheric shift without understanding its cause. Dramatic irony drives the tension: the player knows more than the character. |
| conflict | The conspiracy takes shape. Three people who don't trust each other find a common enemy: you. Perspective glimpses into the conspirators' world. The User senses something shifting. |
| character_development | Max revealed as cold strategist. Petra as exhausted survivor. Felix as desperate coward. User begins to sense environmental shift. |
| plot_function | Show the conspiracy forming. Create dramatic irony -- the player sees what the character cannot. The first cracks appear. |

---

## Beat 1: "Max's Study"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Max Hartmann |
| music_track | conspiracy_tension.wav |
| transition_in | Perspective shift -- hard cut from User's world to Max's private study |
| transition_out | Cut to Petra's office |
| emotional_stakes | The mask drops. Max's charm was always a performance -- now the predator underneath is visible. |
| tempo | moderate |
| expected_duration_seconds | 25 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Dramatic irony. The player now knows more than the character. The dread is building. Max is revealed as the architect -- cold, precise, enjoying the control. His charm was always a performance. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl10_beat2_petras_desk"}]` |

**narration:**
> Perspektivwechsel. Ein Arbeitszimmer. Dunkles Holz, Bucher, die nie gelesen wurden. Max am Telefon. Seine Stimme ist anders -- kalter, scharfer als sein Charme. "Es muss so aussehen, als ob er es selbst gemacht hat. Keine Spuren, die zu uns fuhren. Petra kummert sich um die Dokumente. Felix hat den technischen Teil." Eine Pause. "Nein. Bis Freitagabend." Er legt auf. Sein Blick geht zum Fenster. Berlin bei Nacht. Ein Lacheln, das niemand sehen soll.

**narration_translation:**
> Perspective shift. A study. Dark wood, books never read. Max on the phone. His voice is different -- colder, sharper than his charm. "It must look like he did it himself. No traces leading to us. Petra handles the documents. Felix has the technical part." A pause. "No. By Friday evening." He hangs up. His gaze goes to the window. Berlin at night. A smile no one is meant to see.

**storyboard:**
> Max's private study. Dark, expensive -- leather chair, mahogany desk, whiskey untouched. Phone to ear. His face in profile -- the charm stripped away, revealing something predatory. The room is lit only by a desk lamp and the city glow through the window. When he hangs up, he turns to the window. Berlin sprawls below. The smile is not for anyone. It is for himself.

---

## Beat 2: "Petra's Desk"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | conspiracy_tension.wav |
| transition_in | Cut from Max's study to Petra's office -- time shift, late at night |
| transition_out | Cut to Felix's scene |
| emotional_stakes | Sympathy and horror. Petra isn't a monster -- she's exhausted. And she's destroying you anyway. |
| tempo | slow |
| expected_duration_seconds | 25 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Humanize the antagonist. Petra's frame-up is technical and methodical. Her motivation is survival, not cruelty. The photo on her desk -- a younger, hopeful Petra -- shows who she was before the institution ground her down. She is not evil. She is tired. And she is building the case that will destroy you. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl10_beat3_felixs_fear"}]` |

**narration:**
> Spat in der Nacht. Engel Entwicklung. Leere Flure, ein Licht noch an. Petra vor zwei Bildschirmen. Sie verschiebt Dokumente, andert Zugangsprotokolle, baut eine Papierspur, die zu jemandem fuhrt, der nicht sie ist. Schatten unter ihren Augen. Das Licht der Deckenlampe schneidet jede Falte scharf. Sie lehnt sich nicht zuruck -- sie sackt zusammen. Sie halt inne. Ein Foto auf dem Schreibtisch: eine jungere Petra, fruhe Tage in der Firma, als noch alles moglich schien. Sie dreht sich zuruck zu den Bildschirmen.

**narration_translation:**
> Late at night. Engel Entwicklung. Empty corridors, one light still on. Petra at two screens. She moves documents, alters access logs, builds a paper trail that leads to someone who is not her. Her face is not evil -- it is tired. She pauses. A photo on the desk: a younger Petra, early days at the company, when everything still seemed possible. She turns back to the screens.

**storyboard:**
> Petra alone at her desk. Two monitors glowing blue-white in the dark office. Empty cubicles stretch behind her. A photo on her desk -- younger, hopeful Petra standing with colleagues, smiling, early days at Engel Entwicklung. She picks it up, looks at it for a moment, sets it face-down. Returns to the screens. Her fingers move with precision. The weight of what she's doing is visible in her posture -- shoulders rounded, jaw tight.

---

## Beat 3: "Felix's Fear"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | club_muffled_bass.wav |
| sound_effect | bathroom_echo.wav |
| transition_in | Hard cut from Petra's quiet office to the sensory assault of the club |
| transition_out | Cut back to User's perspective |
| emotional_stakes | Pathetic rather than villainous. Felix is not orchestrating -- he is surviving. The distinction matters. |
| tempo | moderate |
| expected_duration_seconds | 25 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Felix as the weakest link. His conspiracy role is planting digital evidence. His motivation is terror, not malice. The drugs, the shaking hands, the cracked voice -- Felix is drowning. He is dangerous precisely because he is desperate. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 8000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl10_beat4_something_wrong"}]` |

**narration:**
> Ein Club. Bass drohnt durch die Wande. Felix im Badezimmer. Seine Hande zittern. Er zieht eine Line. Er greift zum Telefon. Die Stimme ist bruchig: "Ich brauche jemanden, der Daten auf ein Gerat laden kann. Nein -- nicht verfolgbar. Nichts, das auf mich zuruckfuhrt." Sein Spiegelbild starrt ihn an.

**narration_translation:**
> A club. Bass throbs through the walls. Felix in the bathroom. His hands shake. He does a line. He reaches for his phone. His voice cracks: "I need someone who can load data onto a device. No -- not traceable. Nothing that leads back to me." His reflection stares back at him. He looks like someone who is drowning.

**storyboard:**
> Club bathroom. Harsh fluorescent light against dark tile. Felix leaning over the sink, catching his reflection in the mirror. His hands shake visibly. Phone pressed to his ear. The bass is audible through the walls -- a dull, rhythmic thud. His eyes in the mirror are wide, bloodshot. Sweat on his forehead. He does not look like a conspirator. He looks like a man being eaten alive.

---

## Beat 4: "Something Wrong"

| Field | Value |
|-------|-------|
| sequence_order | 4 |
| beat_type | end_level |
| modality | turn_based |
| speaker_name | User (internal + external) |
| music_track | ambient_unease.wav |
| transition_in | Cut back to User's perspective -- the office, daylight, normalcy that no longer feels normal |
| transition_out | The unease lingers. No resolution. |
| emotional_stakes | Dread. Something is wrong and you can feel it but can't prove it. |
| user_stakes | Do you voice the suspicion or stay silent? |
| tempo | moderate |
| expected_duration_seconds | 120 |
| min_exchanges | 2 |
| max_exchanges | 5 |
| narrative_objective | Return to the User's subjective experience. The player has just watched the conspiracy form -- now they inhabit the character who cannot see it. The atmospheric shift is palpable: conversations stop when you enter, Petra and Felix separate too quickly, Max's voice has a new edge. The User can choose to voice their unease or stay silent, but the feeling is inescapable. |
| realtime_config | `{}` |
| beat_goals | `[{"goal_id": "sense_danger", "scope": "interaction"}]` |
| next_beat_edges | `[]` |

**narration:**
> Zuruck in deiner Perspektive. Ein Tag im Buro. Du betrittst einen Raum und ein Gesprach verstummt. Petra und Felix standen zusammen -- sie trennen sich zu schnell. Max ruft an und ladt dich zum Abendessen ein, aber seine Stimme hat eine neue Scharfe. Du spurst den Temperaturwechsel, aber du kannst ihn nicht benennen.

**narration_translation:**
> Back to your perspective. A day at the office. You enter a room and a conversation stops. Petra and Felix were standing together -- they separate too quickly. Max calls to invite you to dinner, but his voice has a new edge. You sense the temperature change but you cannot name it.

**character_prompt:**
> You are the atmosphere of the Engel office on a day when something invisible has shifted. The User can express their unease to a colleague, to Lena (via text), to Maya (via text), or keep it to themselves. Respond as whichever character the User reaches out to.
>
> If they express suspicion to a colleague, the colleague deflects warmly but dismissively: "Ach, das bildest du dir ein. Hier ist es immer so." (You're imagining things. It's always like this here.)
>
> If they text Lena, she responds warmly but doesn't see what they see: "Papa vertraut dir. Das ist alles, was zahlt." (Dad trusts you. That's all that matters.)
>
> If they text Maya, she responds more seriously, in German (her native language) with Austrian warmth: "Vertrau deinem Bauchgefuhl. Wenn sich was falsch anfuhlt..." She doesn't dismiss. She listens.
>
> If the User stays silent or reflects internally, describe the environment: the glances, the too-quick smiles, the sense that a room was having a different conversation before you entered it.
>
> The unease is real. The danger is invisible. Do not confirm or deny any specific conspiracy. The User can only feel the temperature change -- they cannot name it.

**storyboard:**
> The Engel Entwicklung office in daylight. Everything looks normal but feels wrong. The User enters a room -- Petra and Felix are standing together, papers between them. They separate too quickly. A colleague smiles but the smile arrives late. Max's name on the phone screen. The office hums with its usual activity, but the rhythm is off. Small things: a door closing that was usually open, a meeting the User wasn't invited to, eye contact that breaks a beat too early.

---

## Goals

### Goal: sense_danger

| Field | Value |
|-------|-------|
| name | sense_danger |
| description | User expressed awareness that something in the social environment has shifted |
| scope | interaction |
| eval_spec | `{"type": "llm", "criteria": "User expressed awareness that something in the social environment has shifted, even if they cannot identify what. This could be in conversation with a colleague, a text to Lena or Maya, or internal reflection. They do not need to identify the conspiracy -- only the feeling that the atmosphere has changed. Examples: expressing unease about Petra and Felix's behavior, noting Max's changed tone, telling someone that something feels different. Simply asking a neutral question does not count -- there must be expressed awareness of a shift."}` |
| set_fact_key | _danger_sensed |
| depends_on | `[]` |
