# Episode 1, Level 1: "The Cold Open"

## Level Spec

| Field | Value |
|-------|-------|
| title | The Cold Open |
| index | 1 |
| interior_exterior | INT |
| location | User's Berlin apartment |
| time | Morning (flash-forward) |
| description | A flash-forward to the arrest. German commands shouted too fast to parse. Violence without context. The player experiences the devastating ending before knowing how they got here. Three cinematic beats, no interaction. Pure sensory assault. |
| conflict | Disorientation. German shouted too fast. Violence without context. The user is overwhelmed by a situation they cannot understand or control. |
| character_development | The user is established as vulnerable, powerless, and deeply out of their depth. The incomprehension of rapid German IS the character experience. |
| plot_function | Cold open hook. Show the devastating ending first. Make the player need to know how this happened. Plant Maya's name via the phone screen. Establish the emotional and narrative stakes for the entire episode. |

---

## Beat 1: "Aufmachen!"

| Field | Value |
|-------|-------|
| sequence_order | 1 |
| beat_type | start_level |
| modality | cinematic |
| speaker_name | Police Officers |
| music_track | cold_open_dread.wav |
| sound_effect | door_breach.wav |
| transition_in | Hard cut from black |
| transition_out | Smash cut |
| emotional_stakes | Pure disorientation. The world collapses inward without warning or explanation. |
| tempo | fast |
| expected_duration_seconds | 20 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Establish chaos and dread. The German commands are deliberately too fast to parse -- the incomprehension IS the experience. This is not a language exercise; it is sensory immersion in helplessness. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 5000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat2_face_on_floor"}]` |

**narration:**
> BANG. BANG. BANG. Die Tur zittert in den Angeln. "POLIZEI! AUFMACHEN! SOFORT!" Stiefel im Treppenhaus. Stimmen, die sich uberschlagen. Der Riegel splittert. Licht flutet herein -- grell, weiss, erbarmungslos.

**narration_translation:**
> BANG. BANG. BANG. The door shudders on its hinges. "POLICE! OPEN UP! NOW!" Boots in the stairwell. Voices overlapping. The latch splinters. Light floods in -- harsh, white, merciless.

**storyboard:**
> Pre-dawn apartment. Door bursting open. Police in tactical gear silhouetted against hallway light. Camera positioned from inside the apartment at bed-level -- the player's POV, waking into violence. Harsh overhead light from the hallway cuts a rectangle across the floor.

---

## Beat 2: "Face on the Floor"

| Field | Value |
|-------|-------|
| sequence_order | 2 |
| beat_type | level |
| modality | cinematic |
| speaker_name | Police Officers |
| sound_effect | phone_buzz.wav |
| transition_in | Smash cut from door breach |
| transition_out | Smash cut to black. Silence. |
| emotional_stakes | Maximum vulnerability. Agency stripped completely. The phone -- connection to a person we don't yet know -- taken away. The user is reduced to a body on the floor. |
| tempo | fast |
| expected_duration_seconds | 20 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Plant Maya's name. The phone taken = last connection severed. When this scene replays in Level 12, the player will know who Maya is and the emotional weight will be completely different. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 5000}` |
| beat_goals | `[]` |
| next_beat_edges | `[{"to_beat_id": "ep1_lvl1_beat3_one_week_earlier"}]` |

**narration:**
> "Hande hinter den Kopf! HANDE HINTER DEN KOPF!" Dein Gesicht wird auf den Boden gedruckt. Kalte Fliesen. Der Geschmack von Staub. Irgendwo auf dem Tisch summt ein Telefon. Der Bildschirm leuchtet auf. Ein Name: Maya. Eine Hand greift danach. Dann: nichts.

**narration_translation:**
> "Hands behind your head! HANDS BEHIND YOUR HEAD!" Your face is pressed against the floor. Cold tiles. The taste of dust. Somewhere on the table, a phone buzzes. The screen lights up. A name: Maya. A hand reaches for it. Then: nothing.

**storyboard:**
> Floor-level perspective. Cheek on cold tiles. Blurred police boots in the foreground. In the mid-ground, a phone on a table glowing with "Maya" notification -- the only warm light in the frame. A gloved hand reaches for the phone. Cut to black on contact.

---

## Beat 3: "One Week Earlier"

| Field | Value |
|-------|-------|
| sequence_order | 3 |
| beat_type | end_level |
| modality | cinematic |
| speaker_name | Narrator |
| music_track | quiet_transition.wav |
| transition_in | Black screen. 3 seconds of silence. |
| transition_out | Dissolve to airplane interior |
| emotional_stakes | The silence after the violence is its own form of dread. The player now needs to know how this happened. |
| tempo | slow |
| expected_duration_seconds | 8 |
| min_exchanges | 0 |
| max_exchanges | 0 |
| narrative_objective | Timeline reset. Hook the player: how did we get from wherever we're going to THAT? This is the structural pivot that makes the entire episode a mystery. |
| realtime_config | `{"auto_advance": true, "advance_delay_ms": 6000}` |
| beat_goals | `[]` |
| next_beat_edges | `[]` |

**narration:**
> Eine Woche zuvor.

**narration_translation:**
> One week earlier.

**storyboard:**
> Black screen. White text fades in center-frame: "Eine Woche zuvor." Hold 3 seconds. The text dissolves. The black holds for one more breath. Then: dissolve to the warm amber light of an airplane cabin interior.

---

## Goals

_Level 1 has no goals. It is a non-interactive cold open. The player watches, absorbs, and is hooked._
