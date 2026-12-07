# DEAD ZONE — Complete Existing Story Bible

**Scope:** Read-only narrative extraction from the current project files. This report describes authored data and reachable wiring separately; data presence is not proof of successful runtime execution. Godot runtime testing was unavailable during this inspection. No game files were changed to prepare this report.

**Source map:** 11 map definitions are in `scripts/world/map_data.gd`; dialogue nodes in `resources/data/dialogues.json`; quest text in `resources/data/quests.json`; readable document text in `resources/data/lore.json`; progression/runtime logic in `scripts/ui/dialogue_ui.gd`, `scripts/systems/game_state.gd`, `scripts/world/world.gd`, `scripts/world/trigger.gd`, `scripts/world/radio.gd`, and `scripts/world/exit_zone.gd`; new-game routing in `scripts/main/main_menu.gd`. Citations below give the file and IDs/map keys to locate evidence.

---

## 1. Story summary

The authored opening follows an unnamed protagonist who wakes in Harlow Memorial Hospital’s Ward B amid rain, with a copper taste, altered sense of self, and no name or memory. The chapter intro calls out writing on a mirror. The mirror carries a warning: “IF YOU’RE AWAKE, THEY’RE ALREADY LOOKING FOR YOU,” followed by “Don’t trust the voice on the radio. - M.” A chart at the bed identifies the protagonist as Patient 7-14, admitted eleven days earlier without a name and transferred under Miracorp authority with badge designation KESTREL. Its note says the patient asked someone to tell his sister he did not volunteer. A recovered memory supplies a woman’s voice pleading, “You don’t have to do this. Please.” (`resources/data/dialogues.json`: `intro_monologue`, `mirror_warning`, `patient_record`; `resources/data/lore.json`: `mirror_warning`, `patient_714`; `scripts/world/map_data.gd`: `ward_b_interior`).

The radio in Ward B is deliberately silent until the mirror has been read. Once used, a woman on the county emergency band says Harlow is gone, the roads are gone, warns against the reservoir, and directs anyone in Ward B to the stairwell at the north end of the corridor. She says she has been calling the room for eleven days and instructs the protagonist to reach the lobby and follow the ambulances. The broadcast ends with a wet human sound answering from the corridor. The player’s objective data then moves from waking and investigating Ward B toward escape; a first corridor encounter describes a still-badged person whose head turns unnaturally fast. (`dialogues.json`: `radio_first`, `first_zombie_scare`, `corridor_clear`; `quests.json`: `wake`, `corridor`; Ward B and Corridor map records.)

The intended hospital route is Ward B → East Corridor → Hospital Lobby → Ash Row. The Corridor has a nurse’s shift note: staff were told it was a flu ward, but nobody had a fever; food stopped, and the stairwell key was under the nurses’ station. In the Lobby, the protagonist recognizes the ambulance direction from the broadcast. A later horde beat has Mira order the group through the east doors. The Ash Row arrival frames the neighborhood as a place where the protagonist might once have lived. A child’s drawing and the message “WE ARE NOT COMING BACK” deepen the evacuation/desolation theme. (`lore.json`: `nurse_note`; `dialogues.json`: `nurse_note`, `lobby_arrival`, `lobby_horde`, `ashrow_arrival`, `house_warning`; maps `corridor`, `hospital_lobby`, `street_ashrow`.)

The next major relationship is with Mira Voss, a former paramedic. In the Pharmacy she holds a shotgun and radio, recognizes the protagonist as someone who came out of Ward B, and offers a bargain: help discover what happened in Ward B, and she will help recover his identity. She says her sister was rotating through Ward B when it was sealed. Acceptance, including a warmer acceptance branch, grants a pistol and ammunition and records trust; the refusal branch still ends with the protagonist agreeing to come, but gives less ammunition and records a refusal flag. Mira’s later hub conversation says the town’s water went bad on a Tuesday; by Friday, the hospital was full of people who would not stay dead. Miracorp had an underground lab beneath the industrial district and locked its doors from inside. Mira says Kestrel was a company badge number associated with signing orders and that she pulled a man from Ward B with that number in his mouth. (`dialogues.json`: `mira_meeting`, `mira_hub`; Pharmacy map NPC and trigger records.)

Doc Sable, a surgeon of 31 years, argues that the protagonist’s memory loss is caused by a drug used to silence people, rather than the infection. He cannot restore the memories, but says the body remembers and that the protagonist should return to places he has been. He points to a lab below the industrial district. If asked about Kestrel, Sable says Kestrel ran Ward B, signed transfer orders (including his), and retreated to a bunker. The Kestrel file excerpt complicates the allegation: Miracorp Biodefense’s Kestrel project concerned an airborne vector and communal water; reanimation was confirmed in 91% of subjects; containment failed on day three; the order to seal Ward B came from the top floor; and “the patients were never the experiment. The building was.” (`dialogues.json`: `sable_meeting`; `lore.json`: `kestrel_file`.)

The player can explore Ash Row’s side locations: the Police Annex, Pharmacy, forest, Ranger Checkpoint, and the church safehouse. The second radio broadcast says Harlow is under quarantine, forbids leaving the county, and asks survivors to report to the industrial checkpoint for “processing.” Mira distrusts that word. Ranger Hale will not open the industrial road until given two fuel cans; the two placed in the Checkpoint satisfy the authored trade, while other map loot can provide additional fuel. At the church, Hale, Sable, and Weasel appear among six survivors. A quest-like side favor asks for insulin from the Pharmacy for Weasel’s unnamed sister, who is sheltering in the church. Weasel also claims a real, locked door exists beneath the industrial district and offers to get the protagonist inside in return for the medicine. The current authored payoff only confirms the insulin reaches his sister and that she should survive the night; it does not explicitly show Weasel opening the underground door. (`dialogues.json`: `radio_second`, `hale_meeting`, `weasel_meeting`, `settlement_arrival`, `settlement_talk`; `quests.json`: `checkpoint_trade`, `weasel_favor`; Pharmacy, Checkpoint, Settlement and Industrial maps.)

Industrial District contains the Kestrel file excerpt and a security alarm that opens a door which had been shut for weeks. A Kestrel keycard may be found in the Police Annex or the Industrial office. The Industrial exit to the underground Miracorp Facility requires the `has_keycard` flag; the game state code synchronizes that flag from possession of `keycard_kestrel`. The Facility’s arrival scene says the protagonist recognizes Sublevel 2. The Laboratory 2 tape says in the protagonist’s own voice that the Ward B subject was not infected but immune, had survived the reservoir, and had asked them to stop. A memory recalls a needle, a countdown, and “kind hands” holding him down. The protagonist recognizes himself as the subject. (`dialogues.json`: `industrial_alarm`, `facility_arrival`, `lab_tape_one`; `lore.json`: `lab_log_1`; Industrial and Facility maps; `scripts/systems/game_state.gd` keycard compatibility.)

After the tape, a Facility trigger starts `facility_finale`: the lights go red, all doors unlock, and Mira warns that “they’re all coming down the stairs.” A separate dialogue resource, `ending_choice`, contains a much later reveal and three endings: the protagonist’s recorded voice ordered Ward B sealed after the reservoir was compromised; he admits responsibility; then chooses between public confession (“The Record”), sharing safe routes without confessing (“The Road”), or destroying the transmitter (“The Quiet”). Those ending nodes set ending flags and `game_ending` if played. **However, `ending_choice` has no reference from the current map/trigger data or other scripts found in the project.** The present playable map sequence therefore reaches the Facility finale beat, but the data does not demonstrate that it proceeds to the revelation or any of the three authored ending choices. (`dialogues.json`: `facility_finale`, `ending_choice`; `scripts/ui/dialogue_ui.gd`; Facility map.)

### Current knowledge state

By the last explicitly wired scene, the player can learn they are an unnamed, memory-impaired Ward B patient, likely male according to the self-description/ending script; was sedated; survived the reservoir; is immune; was held in an underground Miracorp lab; and is connected to “Kestrel Four.” The later ending text says he issued the sealing order, but because it is not wired into the current map progression, that is authored but not established as player knowledge in an ordinary run. The identity/name of the protagonist, what “Kestrel” precisely denotes (project, badge/personnel designation, or both), the identity of the sister, what the facility was doing beyond the supplied records, and how the protagonist became a patient after issuing an order remain unresolved. (`lore.json`: `patient_714`, `kestrel_file`, `lab_log_1`; `dialogues.json`: `patient_record`, `facility_arrival`, `lab_tape_one`, `ending_choice`.)

---

## 2. Chapter breakdown

Chapter labels below follow the explicit `chapter` values in `map_data.gd` and `quests.json`; they are not inferred from map order. A location’s presence in a chapter is not proof every player must visit it.

### Chapter I — hospital escape
- **Starting location:** Harlow Memorial — Ward B Interior; New Game routes here at the `bed` spawn. (`scripts/main/main_menu.gd`: `WORLD_START`, `_on_new_game`; `map_data.gd`: `ward_b_interior`.)
- **Main events:** wake without a name; inspect mirror and patient chart; listen to the broadcast; confront the first reanimated hospital patient; escape along the East Corridor through the lobby and ambulance bay. (`dialogues.json`: `intro_monologue`, `mirror_warning`, `patient_record`, `radio_first`, `first_zombie_scare`, `corridor_clear`, `lobby_arrival`, `lobby_horde`; `quests.json`: `wake`, `corridor`, `lobby`.)
- **Discoveries:** Ward B is not an ordinary flu ward; the protagonist was transferred under Miracorp/Kestrel authority; the radio voice has called Ward B for eleven days; the corridor leads toward a stairwell; the outbreak has overwhelmed Harlow Memorial. (`lore.json`: `patient_714`, `nurse_note`; dialogue IDs above.)
- **Characters:** protagonist and unidentified radio broadcaster; Mira joins by the Lobby horde beat if the trust prerequisite is set. There are no Ward B NPC records. (`map_data.gd`: Ward B, Lobby; `dialogues.json`: `radio_first`, `lobby_horde`.)
- **Quests:** `wake`, `corridor`, `lobby`, each explicitly labelled Chapter I. Their listed rewards are empty. (`quests.json`.)
- **Ending/transition:** no explicit Chapter I ending dialogue. The route transitions from Lobby to Ash Row, the first map labelled Chapter II. (`map_data.gd`: `hospital_lobby`, `street_ashrow`.)

### Chapter II — survivors, records, and routes
- **Locations labelled Chapter II:** Ash Row, Voss Pharmacy, Blackpine Wood, Ranger Checkpoint, Harlow Police Annex, The Church — Survivor Settlement. (`map_data.gd`.)
- **Main events:** meet Mira and Sable in the Pharmacy; pursue Ward B/Kestrel evidence; hear the quarantine/“processing” broadcast; bargain with Hale for the south road; obtain insulin for Weasel’s sister; explore Ash Row and surrounding sites. (`dialogues.json`: `mira_meeting`, `mira_hub`, `sable_meeting`, `radio_second`, `hale_meeting`, `weasel_meeting`; corresponding map records.)
- **Discoveries:** Miracorp’s facility lies under the industrial district; the town’s water was compromised; records point to a cover-up and Kestrel’s authority; the broader world includes an underground threat according to Hale’s map note. (`lore.json`: `kestrel_file`, `hale_map`; `mira_hub`, `sable_meeting`.)
- **Characters:** Mira Voss, Doc Sable, Ranger Hale, Weasel, Weasel’s unnamed sister, and unnamed safehouse residents. (`map_data.gd`: Pharmacy, Checkpoint, Settlement; `dialogues.json`: relevant IDs.)
- **Quests:** `meet_mira`, `trail`, `checkpoint_trade`, and `weasel_favor` are explicitly labelled Chapter II; `trail` seeks the Kestrel file in the Police Annex and a return to Mira. (`quests.json`.)
- **Ending/transition:** no Chapter II ending dialogue. Industrial District is labelled Chapter III and is reachable via the Checkpoint road after `checkpoint_open`; its Facility entrance then requires the keycard flag. (`map_data.gd`: `checkpoint`, `street_ashrow`, `industrial`.)

### Chapter III — Kestrel’s underground facility
- **Locations labelled Chapter III:** Industrial District and Miracorp Facility — Sublevel 2. (`map_data.gd`.)
- **Main events:** access the industrial district, encounter the alarm/door, acquire a keycard, enter Sublevel 2, hear the subject tape, trigger the red-alert finale. (`dialogues.json`: `industrial_alarm`, `facility_arrival`, `lab_tape_one`, `facility_finale`; Industrial and Facility map data.)
- **Discoveries:** protagonist is the immune Ward B subject who survived the reservoir; memories were medically suppressed; Miracorp personnel continued despite his request to stop. (`lab_log_1`; `lab_tape_one`.)
- **Characters:** Mira is heard during the finale; no NPC records are set in either Chapter III map. (`map_data.gd`: Industrial and Facility; `dialogues.json`: `facility_finale`.)
- **Quest:** `truth`, labelled Chapter III, instructs the player to enter the Facility, find Lab 2 tapes, and “Choose what to do with the last broadcast.” (`quests.json`.)
- **Ending/transition:** the Facility map has an exit lift back to Industrial and a finale trigger, but no map reference to `ending_choice` was found. The game’s ending exists as dialogue data (three outcomes) but appears **unwired from the current map data**. (`map_data.gd`: `facility`; `dialogues.json`: `ending_choice`; see Story Status.)

---

## 3. Complete character directory

“First appearance” refers to authored appearances in the current game content, not a claim about chronological life history. Unknowns remain unknown where the files do not answer them.

| Character | Role / first appearance | Confirmed background and motivations | Relationships / status | References |
|---|---|---|---|---|
| **Unnamed protagonist** | Player character; wakes in Ward B. | No remembered name; chart says Patient 7-14, admitted 11 days ago, transferred under Miracorp authority/Kestrel, sedated, and said he did not volunteer. Lab tape says he is immune and survived the reservoir. `ending_choice` says his recorded voice ordered Ward B sealed and he was later placed in a bed there. | Mira wants to learn what happened in Ward B and help restore his identity. Sable identifies drug-induced memory suppression. Exact identity, prior job/title, and how he became a patient after the sealing order are unknown outside the ending text. | `intro_monologue`, `patient_record`, `mira_meeting`, `sable_meeting`, `lab_tape_one`, `ending_choice`; lore `patient_714`, `lab_log_1`. |
| **Mira Voss / Mira** | A recorded radio voice in `radio_first`; face-to-face named appearance in Pharmacy `mira_meeting`; appears later in Lobby/Safehouse and as finale voice. | Former paramedic; says she pulled a man from Ward B eleven days ago and lied on radio that she was alone so nobody would look for him. She has a sister who was rotating through Ward B when it was sealed; her sister’s fate is not confirmed. She has a safehouse with water and generator. Her stated goal is to learn Ward B’s truth and help the protagonist learn who he was. | Protagonist’s ally; dialogue flag `mira_trusts_you` affects the Lobby horde trigger and provides a warmer Pharmacy follow-up. Her identity as the radio caller is strongly implied by later lines, but the initial broadcast does not name her. Current status after finale unknown. | `radio_first`, `mira_meeting`, `mira_hub`, `lobby_horde`, `settlement_arrival`, `facility_finale`; `mira_letter`; Pharmacy/Settlement map records. |
| **Doc Sable** | Pharmacy NPC, first encountered in `sable_meeting`. | An old man and surgeon for 31 years. Now treats survivors, argues with a generator. Believes protagonist’s memory loss was caused by drugs, not infection. Says he was also subject to Kestrel transfer orders after complaining. | Ally/medical contact at safehouse; his sister/other family unknown. `ask_kestrel` says he was mistreated, but no other explicit relationship. | `sable_meeting`; Pharmacy/Settlement maps; `kestrel_file`. |
| **Ranger Hale** | Checkpoint NPC `hale_meeting`; later at settlement. | Ranger, guarded by a wire checkpoint; says generators keep the wire lit. Demands two fuel cans to open road to Industrial District. No confirmed account of his family or the settlement’s leadership. | Trades access for fuel; later tells protagonist to rest, then investigate the lab and return to tell town the truth. | `hale_meeting`, `settlement_talk`, `settlement_arrival`; Checkpoint/Settlement map; `hale_map`. |
| **Weasel** | First named in Ash Row NPC data and `weasel_meeting`; child, maybe fourteen. | Knows the town’s drainage pipes and saw protagonist leave hospital. Claims a real locked door is beneath Industrial District and he can get protagonist in if given insulin for his sister. | Sister is in the church settlement and nearly out of insulin; delivery dialogue says she should make it through tonight. Whether he actually opens the underground door is not confirmed by the text. Later settlement NPC reuses `settlement_talk`, which is Hale dialogue; identity mismatch is discussed under gaps. | `weasel_meeting`, `settlement_talk`; Ash Row/Settlement maps; `weasel_favor`. |
| **Weasel’s sister (unnamed)** | Mentioned in `weasel_meeting`; never given a direct dialogue or NPC record. | Lives at the church with others; needs insulin and is nearly out. Delivery text says she will survive the night. Age, name, diagnosis beyond insulin need, and later status unknown. | Sister of Weasel. | `weasel_meeting` nodes `ask_what`, `insulin_delivery`; `weasel_favor`; Pharmacy/Settlement data. |
| **Mira’s sister (unnamed)** | Mentioned in Mira’s `probe` branch. | Was rotating through Ward B when it was sealed. Fate is unknown; not the same person as Weasel’s sister unless future content says so. | Sister of Mira; no direct appearance. | `mira_meeting` node `probe`. |
| **Radio broadcaster / radio operator (unnamed)** | Voice in `radio_first`; a second county broadcast in Pharmacy. | First broadcaster says Harlow is gone, roads are gone, and gives Ward B directions. The second broadcast is a county emergency-band voice repeating quarantine and Miracorp processing instructions. The resource does not prove whether it is the same speaker. `ending_choice` separately mentions an east radio operator who records a public confession. | Identity, location, loyalties, and whether the first voice is Mira remain unknown/only implied. | `radio_first`, `radio_second`, `ending_choice`; radio logs referenced by dialogue engine. |
| **Ward B nurse / note writer (unnamed)** | Documents and internal voice in `nurse_note`. | Nurse/staff member told Ward B was a flu ward; notes no fevers and a collapse in food deliveries; says the stairwell key is under the nurses’ station. Fate unknown. | No named ties. | Dialogue `nurse_note`; lore `nurse_note`; Corridor map. |
| **Recorded Kestrel Four / protagonist’s past self** | Recording in `ending_choice`; later tape is protagonist’s voice in `lab_tape_one`. | The ending recording claims Kestrel Four declared reservoir containment impossible and ordered Ward B sealed despite understanding the cost. The tape identifies the Ward B subject as immune, not infected. The link between the protagonist and “Kestrel Four” is explicit in the ending dialogue, but the title/organization hierarchy is not explained. | Same person as protagonist according to `ending_choice`. | `ending_choice`, `lab_tape_one`; `patient_714`, `lab_log_1`. |
| **The dead / infected / reanimated people** | First described in Ward B/corridor and environmental notes. | Reanimation follows exposure; file says 91% of subjects reanimated, with airborne and communal-water vectors. “They come OUT of the ground” is written on Hale’s map, but no cause/source is established. | Antagonistic threat; individual identities are generally unknown. One corridor victim wears a badge and is described as a former person/nurse. | `first_zombie_scare`, `corridor_clear`; `kestrel_file`, `hale_map`; maps’ zombie spawn arrays. |
| **Six settlement residents / child / family in drawing** | Seen in `settlement_arrival` and Ash Row house environment. | Six people sit around canned food; a child raises a hand. A child’s drawing shows family, house, sun, with “WE ARE NOT COMING BACK” beneath. Names, relationship, and survival are unknown. | Residents of the church safehouse; no named characterization. | `settlement_arrival`, `house_warning`; Settlement/Ash Row maps. |
| **Miracorp** | Organization, not an individual character. | Biodefense company with a lab under Industrial District; receives authority over Patient 7-14 and Kestrel transfer orders. Kestrel file alleges the outbreak was made there and that containment failed, while also saying the building—not patients—was the experiment. | Exact command chain, intent, culpability of individual employees, and present status unknown. | `patient_714`, `mira_hub`, `kestrel_file`, `radio_second`; Industrial/Facility maps. |
| **Kestrel** | Badge/project label; various characters use it differently. | Mira calls it a company badge number; Sable says Kestrel ran Ward B and signed orders; file is titled Project Kestrel / Miracorp Biodefense; ending recording calls speaker “Kestrel Four.” | Whether Kestrel is an individual codename, unit, project, credential, or overlapping labels is not fully reconciled by current content. | `mira_hub`, `sable_meeting`, `ending_choice`; `patient_714`, `kestrel_file`. |

**Character data caveat:** NPC placement and assigned dialogue are in `map_data.gd`; most environmental roles are dialogue-only and do not have NPC records. Current Settlement NPC data assigns Hale, Sable, and Weasel all to `settlement_talk`, whose speaker is Hale, so those scene interactions are not individually written conversations for those three. This is a data-level observation, not runtime testing.

---

## 4. Complete map-by-map story

Map keys, display names, chapter tags, spawns, objects, dialogue wiring, flags and transitions are from `scripts/world/map_data.gd`. Each exit target is compared against the target map’s spawn list. This validates data references, not actual travel in a running game.

### 4.1 `ward_b_interior` — Harlow Memorial - Ward B (Chapter I)
New Game starts here at spawn `bed` `(4,7)`. The room contains the patient chart, mirror warning, radio, medical furniture, searchable containers, and a pipe, flashlight and water pickup. The radio requires `read_mirror`; its completion sets `heard_radio` and starts the Corridor quest. A spawn trigger after the radio produces a walker and `first_zombie_scare`. The only configured exit is `wardb_out` at `(18,12)` to Corridor spawn `south`, gated by `heard_radio`. The map has no separate door scene. The internal wall doorway at `(10,11)` is not a transition; another `+` at `(11,4)` likewise has no exit. Sources: map `ward_b_interior`; dialogue `intro_monologue`, `mirror_warning`, `patient_record`, `radio_first`, `first_zombie_scare`; lore `patient_714`, `mirror_warning`; quest `wake`.

### 4.2 `corridor` — Harlow Memorial - East Corridor (Chapter I)
A long hospital wing linking Ward B at spawn `south` and Hospital Lobby at spawn `west` (the target is Lobby’s `west`; Corridor’s outgoing label is Lobby). In the map data the west exit `corr_back` returns to Ward B spawn `corridor`; its east exit `corr_lobby` leads to Lobby spawn `west`. Nurse’s note is readable here. A corridor trigger can replay `first_zombie_scare` only after `first_zombie_seen`; the Ward B spawn trigger already authored that flag through the first scare dialogue. Another trigger sets `reached_lobby`. The `corridor_clear` dialogue exists but no map trigger/reference to it was found. Sources: map `corridor`; `nurse_note`, `first_zombie_scare`, `corridor_clear`; quest `corridor`; lore `nurse_note`.

### 4.3 `hospital_lobby` — Harlow Memorial - Lobby (Chapter I)
Entry at `west`; exits back to Corridor `north` and east through `lobby_out` to Ash Row spawn `hospital`. `lobby_intro` presents the ruined field hospital, ambulances and the protagonist’s inference that the broadcast’s east route is accurate. A second trigger spawns two walkers and calls `lobby_horde`, but it requires `mira_trusts_you`. The map has a notice board containing Hale’s map, and searchable reception/vending/waiting-area objects. No NPC record exists here; Mira appears in the horde dialogue. The `lobby` quest asks the player to cross to the ambulance bay, find the broadcast source, and meet the transmitter; these are quest text and not all are independently confirmed by a visible quest-completion event. Sources: map `hospital_lobby`; dialogues `lobby_arrival`, `lobby_horde`; lore `hale_map`; quest `lobby`.

### 4.4 `street_ashrow` — Ash Row - Residential (Chapter II)
Urban connector. Hospital route enters at `hospital`; Pharmacy is east, Forest north, Industrial south (gated by `checkpoint_open`), and side exits lead to Police Annex and church. `ashrow_arrival` describes twelve houses and broken windows; the protagonist wonders if he lived there. A house trigger calls `house_warning` and advances `trail`; a note carries Mira’s unsent letter. NPC Weasel is placed in the street and assigned `weasel_meeting`. Fuel, survivors’ belongings and searchable wreckage populate the map. Sources: map `street_ashrow`; dialogues `ashrow_arrival`, `house_warning`, `weasel_meeting`; lore `mira_letter`, `nurse_note`; quests `trail`, `weasel_favor`.

### 4.5 `pharmacy` — Voss Pharmacy (Chapter II)
Ash Row interior with `door` spawn and exit back to Ash Row spawn `pharmacy`. Mira Voss and Doc Sable are NPCs; a trigger can also invoke `mira_meeting`. Mira uses `mira_hub` after `mira_trusts_you`; otherwise initial meeting is assigned. The pharmacy radio requires Mira’s trust and plays `radio_second`; the map has insulin pickup `ph_insulin`, ammunition, medkit and shelves. Mira’s letter is also present. Sources: map `pharmacy`; dialogues `mira_meeting`, `mira_hub`, `sable_meeting`, `radio_second`; lore `mira_letter`; quests `meet_mira`, `trail`, `weasel_favor`.

### 4.6 `forest` — Blackpine Wood (Chapter II)
Connector between Ash Row north and Ranger Checkpoint. Contains the ranger’s map (lore `hale_map`), a camp and a one-shot runner ambush called `forest_howl`. Map contains rifle and water pickups. The map text establishes a dangerous forest passage, but no character explains who/what the runners are or the underground claim on Hale’s map. Sources: map `forest`; dialogue `forest_howl`; lore `hale_map`.

### 4.7 `checkpoint` — Ranger Checkpoint (Chapter II)
Connects Forest south to Industrial north, but the north exit requires `checkpoint_open`. Ranger Hale has a meeting trigger and NPC assignment; he asks for two fuel cans. The map provides two fuel-can pickups and supply loot. The dialogue’s `deliver` node consumes two fuel cans, sets `checkpoint_open`/`hale_paid`, and advances the trade quest. Sources: map `checkpoint`; dialogue `hale_meeting`; quest `checkpoint_trade`.

### 4.8 `industrial` — Industrial District (Chapter III)
Accessible from the south side of the Checkpoint; exit south returns to Checkpoint. East exit to the Facility requires `has_keycard`; its message says a level-4-clearance steel door needs a keycard. The map contains the Industrial manifest/Kestrel file, an alarm trigger with a walker/runner wave, and `industrial_alarm`. A keycard is included in a searchable office desk; game state code syncs inventory `keycard_kestrel` to `has_keycard`. A fuel can and other supplies also appear. Sources: map `industrial`; dialogue `industrial_alarm`; lore `kestrel_file`; `scripts/systems/game_state.gd` keycard compatibility; quest `truth`.

### 4.9 `facility` — Miracorp Facility - Sublevel 2 (Chapter III)
Reached through Industrial’s keycard-gated `ind_facility`; exit `fac_lift` returns to Industrial spawn `lift`. An entry trigger calls `facility_arrival`. Readables include a Kestrel file and a tape that calls `lab_tape_one` and unlocks `lab_log_1`; a separate tape-area trigger sets the same `facility_tape_played` flag. After that flag, `fac_finale` calls `facility_finale`. The map data has no NPC entries and no exit to another story map beyond the service lift. No trigger points to `ending_choice`. Sources: map `facility`; dialogues `facility_arrival`, `lab_tape_one`, `facility_finale`, `ending_choice`; lore `lab_log_1`, `kestrel_file`; quest `truth`.

### 4.10 `police_station` — Harlow Police Annex (Chapter II)
Side location from Ash Row; exit returns to Ash Row `hospital` spawn. Arrival dialogue notes old coffee, newer blood and duty rosters. A desk contains `keycard_kestrel`; a readable contains the Kestrel file. This location can provide the Facility keycard independently of the Industrial office desk. No NPC record appears. Sources: map `police_station`; dialogue `police_arrival`; lore `kestrel_file`; quest `trail`.

### 4.11 `settlement` — The Church - Survivor Settlement (Chapter II)
Side location from Ash Row; return exit targets Ash Row spawn `church`. A checkpoint trigger presents `settlement_arrival`, sets `reached_safehouse` and advances `trail`. Six unnamed residents and a child are described. NPCs Hale, Sable and Weasel are placed here, but all three are assigned `settlement_talk` (Hale’s text). The map has fuel and supply containers. Sources: map `settlement`; dialogues `settlement_arrival`, `settlement_talk`; quest `trail`.

**Network summary:** authored transitions connect all 11 map definitions. The main intended chain is Ward B → Corridor → Hospital Lobby → Ash Row → (Forest → Checkpoint → Industrial → Facility), with Pharmacy, Police Annex and Settlement as additional branches. Ward B’s sole exit is gated by the first radio broadcast; Ash Row’s southern route and Checkpoint’s north gate use `checkpoint_open`; Industrial’s Facility entry uses `has_keycard`. Each configured target map and named target spawn exists in the map data. These conclusions are static-only; actual run-time passage, trigger timing and collision are not asserted.

---

## 5. All quests

Quest text is defined in `resources/data/quests.json`. The dialogue engine starts/advances quests only where `on_enter` contains `quest`, `start_quest`, or `advance`; those effects are implemented in `scripts/ui/dialogue_ui.gd` and `scripts/systems/game_state.gd`. Empty `reward` strings and map items do not imply additional scripted rewards. All quest `reward` fields are empty except `checkpoint_trade`, which names `checkpoint_open`.

| Quest ID / title | Start / giver | Objectives and listed requirements | Completion/reward/impact in data | Evidence and caveats |
|---|---|---|---|---|
| `wake` — **Ashes and Rain** (Chapter I) | Starts in `intro_monologue` end node; no NPC giver. | Get up; listen to radio; search Ward B for defense; find a way out. The radio requires reading mirror first; items in Ward B include pipe. | `radio_first` advances to step 2; chart advances to step 3. Steps array length is 4. No non-empty reward. There is no explicit wake quest completion node found. | `quests.json`; `intro_monologue`, `patient_record`, `radio_first`; Ward B map. |
| `corridor` — **The Long Hall** (Chapter I) | Started by `radio_first` end node. | Deal with former nurse/thing blocking corridor; reach stairwell north. | `first_zombie_scare` advances to stage 0; `corridor_clear` advances stage 1; quest has 2 steps. No reward. `corridor_clear` has no map reference found, so data alone does not prove the objective can advance in current run. | `quests.json`; `radio_first`, `first_zombie_scare`, `corridor_clear`; Corridor map. |
| `lobby` — **Ground Floor** (Chapter I) | Started by `lobby_arrival` trigger in Lobby. | Cross Lobby to ambulance bay; find source of emergency broadcast; meet transmitter. | `lobby_arrival` sets stage 0; `lobby_horde` sets stage 2. Three listed steps. No reward. No explicit completion event appears in found map wiring. | `quests.json`; `lobby_arrival`, `lobby_horde`; Lobby map. |
| `meet_mira` — **The Signal** (Chapter II) | Definition exists; no occurrence of `start_quest: meet_mira` found in dialogue/map search. | Talk to Mira at Pharmacy; decide how much truth to tell; survive horde. | No reward. Not demonstrated as started by current content. Similar events are covered in `mira_meeting` and the `trail` quest. | `quests.json`; Pharmacy map; absence of start reference in scanned data. |
| `trail` — **Paper Trail** (Chapter II) | Started by all outcome nodes of `mira_meeting` (accept, accept_kind, refuse). | Search Police Annex for Kestrel file; return to Mira. | `house_warning`, Sable’s `ask_cure`, and `police_arrival` advance stages; `settlement_arrival` sets stage 1. Two steps; no reward. Stage references are not a single linear order and no explicit quest completion event was found. | `quests.json`; `mira_meeting`, `house_warning`, `sable_meeting`, `police_arrival`, `settlement_arrival`; relevant maps. |
| `truth` — **Ward B** (Chapter III) | Started by Facility `facility_arrival` trigger. | Enter underground facility; find log tapes in Laboratory 2; choose what to do with last broadcast. | Facility tape/finale are authored; no `ending_choice` map or script reference was found, so last objective’s transition is not demonstrated. No reward. | `quests.json`; `facility_arrival`, `lab_tape_one`, `facility_finale`, `ending_choice`; Facility map. |
| `checkpoint_trade` — **Two Cans of Fuel** (Chapter II) | `hale_meeting` start node advances to stage 0. Hale is the giver. | Find two fuel cans; bring them to Hale; pass gate. | `deliver` requires and consumes two `fuel_can`, sets `checkpoint_open`, `hale_paid`, stage 2. Reward string is `checkpoint_open`. The north checkpoint exit requires this flag. | `quests.json`; `hale_meeting`; Checkpoint/Ash Row/Industrial maps; dialogue trade logic. |
| `weasel_favor` — **Insulin Run** (Chapter II) | Started only if player asks “What do you want from the pharmacy?” at Weasel branch `ask_what`. | Search Pharmacy for insulin; bring it back to Weasel. | `insulin_delivery` trade requires one insulin and sets `weasel_favor_done`, stage 2. No reward string. The sister’s condition improves in dialogue, but no map state/door unlock effect is assigned there. | `quests.json`; `weasel_meeting`; Pharmacy/Ash Row/Settlement maps; item `ph_insulin`. |

**Quest engine caution:** `advance_quest` marks done when stage reaches/exceeds the number of steps. A stage assignment such as `step: 2` in a 2-step quest completes it (stage is zero-based in the content but compared to array length in code). Whether every authored step label corresponds neatly to the events is a data/design concern; this report does not claim all objectives can be completed in play.

---

## 6. Complete dialogue story — every ID and node

The following is a node-by-node content index for all 26 dialogue IDs in `resources/data/dialogues.json`. It summarizes each node’s actual text/branch/effects rather than reproducing the full dialogue script. “Effects” are the node’s `on_enter` fields; runtime interpretation is in `scripts/ui/dialogue_ui.gd`. Empty node destinations end the conversation. Nodes with no map references are still authored data, not necessarily playable scenes.

### Chapter I dialogue IDs

#### `intro_monologue` — n0 → n1 → n2
- **n0:** rain, copper taste, strange hands, no remembered name.
- **n1:** protagonist asks where he is and infers Hospital from bleach/cold metal.
- **n2:** something is written on the mirror. Effects: start quest `wake`; set `intro_done`.

#### `mirror_warning` — n0
- Lipstick warning: they are already looking; do not trust the radio voice; signed “M.” Protagonist asks who “they” are.
- Effects: unlock lore `mirror_warning`; set `read_mirror`; advance `wake` to stage 1.

#### `radio_first` — n0 → n1 → n2
- **n0:** unnamed female-sounding voice says Harlow and roads are gone, warns away from reservoir, directs Ward B survivors to north stairwell.
- **n1:** broadcaster says she has called the room for eleven days; protagonist repeats “Eleven days”; broadcaster tells him to reach Lobby/follow ambulances, then breaks off.
- **n2:** static and answering wet human sound.
- Effects: set `heard_radio`; advance `wake` stage 2; log `emergency_broadcast_1`; start `corridor`.

#### `first_zombie_scare` — n0
- Protagonist sees a person still wearing a badge; it turns its head with impossible speed/direction.
- Effects: set `first_zombie_seen`; advance `corridor` stage 0.

#### `corridor_clear` — n0
- Protagonist reflects that the stopped, already-dead thing should not have helped.
- Effects: advance `corridor` stage 1; set `corridor_cleared`. No map/script call reference found in current wiring.

#### `nurse_note` — n0
- Finds nurse station and shift note; staff were told “flu ward” despite no fever; protagonist asks what Ward B contained.
- Effects: unlock lore `nurse_note`; give two bandages; set `read_nurse_note`.

#### `patient_record` — n0
- Finds Patient 7-14 chart at bed; admitted eleven days ago, unnamed, Miracorp transfer with KESTREL badge; protagonist recognizes bed; patient did not volunteer.
- Effects: unlock `patient_714`; give `patient_record`; set `found_record`; advance `wake` stage 3; add memory of a woman pleading “You don’t have to do this. Please.”

#### `lobby_arrival` — n0
- Describes Lobby as failed field hospital; protagonist sees ambulances and trusts the eastward radio instruction.
- Effects: set `reached_lobby`; advance `lobby` stage 0; start `lobby`.

#### `lobby_horde` — n0
- Glass breaks; many feet; Mira orders “East doors” and tells group not to stop.
- Effects: set `lobby_horde`; advance `lobby` stage 2; set `checkpoint_open` false. Its Lobby trigger requires `mira_trusts_you`, which is normally set by Pharmacy meeting outcome.

### Mira, Sable and survivor conversations

#### `mira_meeting` — n0 → n1 → n2, then branch
- **n0:** Mira appears armed, identifies protagonist as first thing to leave Ward B, hears his amnesia.
- **n1:** she reacts to “No name.”
- **n2:** offers safehouse and a bargain: he helps investigate Ward B, she helps discover who he was.
- **accept:** grants pistol + 12 pistol rounds; sets `mira_trusts_you`; starts `trail`.
- **probe:** reveals her sister rotated through Ward B when sealed; asks for a deal; sets `knows_about_sister` and a memory of a nurse’s laugh/name badge.
- **accept_kind:** grants pistol + 12 rounds; sets `mira_trusts_you`, `mira_warm`; starts `trail`.
- **refuse:** protagonist says he’ll go alone, Mira argues he lacks bullets/route, protagonist relents; grants pistol + 6 rounds; sets `refused_mira`; starts `trail` but not `mira_trusts_you`.

#### `mira_hub` — n0, town → n0, kestrel → n0
- **n0:** Mira invites questions: town, Kestrel, or leave.
- **town:** water went bad Tuesday; by Friday, hospital dead would not stay dead; Miracorp lab under Industrial locked itself inside; she thinks it was made there.
- **kestrel:** Kestrel was company badge / order signer; she pulled a Ward B man out with that number in his mouth. Effects: set `mira_said_kestrel`; add badge/reflection memory.

#### `sable_meeting` — n0 → n1, branches `ask_cure`, `ask_kestrel`
- **n0:** old surgeon boiling instruments identifies protagonist as the Ward B amnesiac Mira discusses.
- **n1:** Sable says he was surgeon 31 years; amnesia is likely a silencing drug, not infection. Effects: set `met_sable`; give three bandages.
- **ask_cure:** body may remember; return to places touched; lab under Industrial may hold file. Effects: `knows_about_lab`; advance `trail` stage 0.
- **ask_kestrel:** Kestrel ran Ward B, signed transfer orders including Sable’s; Sable calls badge-holder responsible for town and says they retreated to bunker. Effects: unlock `kestrel_file`; set `sable_hostile_kestrel`.

#### `hale_meeting` — n0 → n1, branches `distrust`, `threat`, `deliver`
- **n0:** Hale at a wire checkpoint says protagonist is unbitten.
- **n1:** denies passage but offers road access for two fuel cans; generators keep wire lit. Effects: advance `checkpoint_trade` stage 0.
- **distrust:** Hale says trust cannot be guaranteed; he is still there and wire remains lit. Empty effects.
- **threat:** Hale says he has shot since before protagonist was a company clipboard; demands fuel. Effects: `hale_wary`.
- **deliver:** confirms receipt and says road is open. Effects: trade two `fuel_can`, flag `checkpoint_open` via trade, set `hale_paid`, advance trade quest stage 2.
- **deliver_no_fuel**, **deliver_already_paid:** text-only failure/repeat responses are present. No choice in listed Hale node explicitly points to these node IDs; dialogue engine’s trade failure/repeat fallback requires node-level `trade_failure_next`/`trade_repeat_next`, which are not included in this JSON excerpt, so those responses’ actual invocation is unclear.

#### `weasel_meeting` — n0 → n1, branches `ask_what`, `brush_off`, `insulin_delivery`
- **n0:** ~14-year-old Weasel drops from drain pipe, asks if protagonist is a cop; protagonist does not know.
- **n1:** identifies self, says he saw protagonist leave hospital; offers access to locked metal door under Industrial for Pharmacy item. Effect: `met_weasel`.
- **ask_what:** insulin for sister at church, nearly out. Effects: `weasel_favor_accepted`; start quest `weasel_favor`.
- **brush_off:** protagonist refuses; Weasel says everyone is busy dying and door remains locked.
- **insulin_delivery:** Weasel thanks protagonist; sister should survive tonight. Effects: trade one insulin; set `weasel_favor_done`; advance quest to stage 2.
- **insulin_missing**, **insulin_already_delivered**, **insulin_not_accepted:** text-only validation/repeat lines. As in Hale dialogue, no explicit `next` choices in the base node point to these names; actual contextual selection was not confirmed in this read-only audit.

#### `settlement_arrival` — n0
- Church is warm and improvised; Mira welcomes player; six residents and a child are present; protagonist feels relief.
- Effects: set `reached_safehouse`; advance `trail` stage 1.

#### `settlement_talk` — n0 → `now` or leave
- **n0:** Hale tells player to rest/eat; dead do not tire.
- **now:** go to lab, learn what badge did, return and tell town truth.
- No `on_enter` effects. All three Settlement NPCs currently point to this same ID.

### Ash Row, radio, facility and ending content

#### `ashrow_arrival` — n0
- Ash Row has twelve houses, broken windows; protagonist wonders whether it was where he lived. Effect: `entered_ashrow`.

#### `house_warning` — n0
- Open house; child’s drawing of family/home/sun; message “WE ARE NOT COMING BACK.” Effect: `saw_house`; advance `trail` stage 1.

#### `radio_second` — n0
- Pharmacy radio repeats Harlow quarantine and no-leaving warning; Miracorp asks survivors to report at Industrial checkpoint for “processing”; Mira questions that term.
- Effects: `heard_second_broadcast`; log `emergency_broadcast_2`; advance `trail` stage 0; start `trail`.

#### `forest_howl` — n0
- A scream in trees is explicitly not animal-like; protagonist notes the threat can run. Effect: `forest_ambush`.

#### `police_arrival` — n0
- Police Annex has old coffee/new blood and duty rosters; protagonist thinks staff worked until abruptly stopping. Effect: advance `trail` stage 0.

#### `industrial_alarm` — n0
- Klaxon starts; shut door opens; protagonist recognizes his own action. Effect: `industrial_alarm`.

#### `facility_arrival` — n0
- Sublevel 2 has cold filtered air and a working fan; protagonist recognizes corridor without knowing why. Effects: `entered_facility`; add badge/photo memory; start `truth`.

#### `lab_tape_one` — n0
- Tape 2, day 9, in protagonist’s own voice says Ward B subject is immune, survived reservoir, asked them to stop, and they did not. Protagonist recognizes himself as subject. Effects: `facility_tape_played`; unlock `lab_log_1`; add needle/countdown/holding memory.

#### `facility_finale` — n0
- Red lights, all sublevel doors unlock; Mira says people are coming down stairs and urges haste. Effect: `finale_started`. No outgoing transition is set in this node.

#### `ending_choice` — n0 → n1 → n2, then three endings
- **n0:** Tape 9, protagonist’s calm clinical voice: reservoir compromised, containment impossible; orders Ward B sealed, understands consequences.
- **n1:** protagonist admits he sealed ward and gave the order, then was given a bed there.
- **n2:** Mira says transmitter is live and asks what to tell county.
- **truth_end:** confess name, badge and deeds; east operator records it, a woman in grey coat chooses to live; title **THE RECORD**. Effects: `ending_truth`, `game_ending = truth`.
- **routes_end:** Mira broadcasts water/wire/church/checkpoint routes; protagonist stays watch; six people live by morning; title **THE ROAD**. Effects: `ending_routes`, `game_ending = routes`.
- **silence_end:** destroy transmitter; title **THE QUIET**; effects `ending_silence`, `game_ending = silence`.
- This dialogue contains an implemented three-way ending in data, but no current map/trigger/script reference to its ID was found. It should be treated as authored/unwired, not an ending confirmed reachable in normal play.

---

## 7. Mysteries and unanswered questions

1. **Who is the protagonist?** Chart and lab tape supply patient number, role as immune subject, and Kestrel connection, but no personal name. The ending states he is Kestrel Four and ordered Ward B sealed, but it is not wired into current progression. (`patient_714`, `lab_log_1`; `patient_record`, `lab_tape_one`, `ending_choice`.)
2. **Why did he wake in Ward B?** The chart says he was admitted/transferred and sedated; ending claims he ordered the ward sealed and then received a bed there. The exact arrest/transfer process and why he survived are not fully explained. (`patient_714`; `ending_choice`.)
3. **What is the exact relationship among Kestrel, Kestrel Four, the Kestrel project and the badge?** Character statements treat it as badge/personnel, while a document calls it a Miracorp Biodefense project. Their overlap is not resolved. (`mira_hub`, `sable_meeting`, `ending_choice`; lore `kestrel_file`, `patient_714`.)
4. **What happened to Mira’s sister?** She worked Ward B during sealing; she is never named, appears nowhere, and has no confirmed fate. (`mira_meeting` `probe`.)
5. **Who is “M” on the mirror?** Mira is a plausible interpretation, especially given paramedic/ward links, but the story never confirms it. (`mirror_warning`; `mira_meeting`; lore `mirror_warning`.)
6. **Is the first radio voice Mira?** It is a woman calling for eleven days and Mira says she retrieved a man from Ward B eleven days ago, but no direct identification equates the voice to Mira. (`radio_first`, `mira_meeting`.)
7. **What exactly happened at the reservoir?** It was compromised; the protagonist survived it and is immune; outbreak document gives routes/vectors, but does not say who contaminated it or how. (`kestrel_file`, `lab_log_1`; `ending_choice`.)
8. **Why does the Kestrel file say the building was the experiment?** It asserts the patients were not the experiment while another tape says the protagonist was a subject and Kestrel conducted coercive procedures. The distinction may mean the building/environment was experimental, but that interpretation is not explained. (`kestrel_file`, `lab_log_1`.)
9. **What is beneath the ground?** Hale’s map says threats come out of ground, not town; origin, relation to facility/reservoir, and literalness are unknown. (`hale_map`; map `hospital_lobby`/`forest`.)
10. **What is behind Weasel’s underground door?** Weasel calls it real, metal and locked, offers to let protagonist in for insulin. The Facility is reached via keycard-controlled Industrial exit in current data; no explicit linkage says this is Weasel’s door or depicts Weasel opening it. (`weasel_meeting`, Industrial/Facility maps.)
11. **Who is Miracorp calling to “process” survivors, and what would processing mean?** Broadcast does not say. (`radio_second`.)
12. **Who is the woman in the grey coat and the east radio operator?** Mentioned only in `ending_choice` outcomes; identities unknown.
13. **What happens after the red-alert Facility finale?** `facility_finale` has no next node and no found transition into `ending_choice`; the quest promises a last-broadcast choice that is not currently wired. (`facility_finale`, `ending_choice`, `truth`; Facility map.)
14. **Is Harlow’s quarantine escapable?** Radio says not to leave county, but there is no authored beyond-county map/transition. (`radio_second`; all 11 map definitions.)

---

## 8. Story timeline

### Before playable control (confirmed or explicitly stated)
- **31 years before current events:** Sable began/served as a surgeon at Harlow; the exact start date is not given. (`sable_meeting`.)
- **At an unspecified earlier time:** a Miracorp Kestrel subject/speaker asked for the process to stop; the lab did not stop. Patient 7-14 said he did not volunteer. (`patient_714`, `lab_log_1`.)
- **Reservoir incident:** reservoir was compromised; protagonist survived and is immune. Exact date and perpetrator unknown. (`lab_log_1`, `ending_choice`.)
- **Day 3 after containment began/failed:** Kestrel file says containment failed on day 3; top floor ordered Ward B sealed. The exact calendar anchor is unknown. (`kestrel_file`.)
- **Eleven days before wake:** Patient 7-14 was admitted to Ward B; Mira says she pulled a man from Ward B eleven days ago; broadcaster says she has called the room for eleven days. These may reference linked events but their exact sequence is not reconciled. (`patient_714`, `mira_meeting`, `radio_first`.)
- **Before opening:** town water goes bad Tuesday; by Friday, hospital fills with reanimated people (Mira’s account). Hospital staff are told “flu ward”; food deliveries stop Thursday/Friday. Exact dates relative to day 3/day 9 unknown. (`mira_hub`, `nurse_note`.)
- **Tape 2, day 9:** protagonist’s recorded voice describes the subject as immune and says requests to stop were ignored. (`lab_log_1`, `lab_tape_one`.)
- **After Ward B sealing:** Kestrel Four recording says its speaker orders Ward B sealed; ending dialogue says speaker later gets a bed in Ward B. In narrative chronology this implies commander is later detained/treated, but only the ending data says this explicitly. (`ending_choice`.)

### During the game (intended sequence, wiring evidence varies)
1. New Game begins in Ward B at `bed`; intro plays. (`main_menu.gd`; Ward B map; `intro_monologue`.)
2. Protagonist reads mirror, then hears first broadcast; first scare is tied to `heard_radio`. (`Ward B map`; `mirror_warning`, `radio_first`, `first_zombie_scare`.)
3. He exits to Corridor, finds nurse note, heads to Lobby. (`ward_b_interior`, `corridor`; `nurse_note`.)
4. Lobby arrival and possibly Mira’s horde warning; exits east to Ash Row. (`hospital_lobby`; `lobby_arrival`, `lobby_horde`.)
5. Ash Row scene, Pharmacy meeting, Sable conversation, second broadcast, and side-location exploration. These are authored as Chapter II content; exact player order is not forced by map network. (`street_ashrow`, `pharmacy`, etc.)
6. Hale’s two-can trade opens Checkpoint road; keycard opens Facility. (`checkpoint`, `industrial`; `hale_meeting`; game state keycard compatibility.)
7. Facility tape identifies protagonist as immune subject; finale raises alarm. (`facility`; `lab_tape_one`, `facility_finale`.)
8. **Potential endings** are present in `ending_choice` but not demonstrably reached from step 7; therefore do not treat this as confirmed playable chronology.

### Implied but unconfirmed
- Mira may be the mirror’s “M” and first broadcaster.
- Mira’s sister may have died in Ward B, but no text confirms death.
- Weasel’s door may be another entrance to the same underground facility, but map data does not connect them.
- “They come out of the ground” could be tied to the Miracorp facility or reservoir, but no explanation exists.
- The protagonist could have been both Kestrel Four and a test subject in the same organization; ending text asserts the identity, while prior chapter dialogue does not yet.

---

## 9. Current ending status

**The project contains an authored three-choice ending but does not currently demonstrate a reachable ending through its map/story wiring.** `ending_choice` has three named endings and writes outcome flags plus `game_ending` (`ending_truth`, `ending_routes`, `ending_silence`; `game_ending` values `truth`, `routes`, `silence`). The last referenced Facility beat is `facility_finale`, whose only effect is `finale_started`; the data node has no next link. No map trigger or script call to `Dialogue.start("ending_choice")` was found in source searches. The Chapter III quest `truth` explicitly asks the player to choose what to do with the last broadcast, making the unwired ending particularly notable. (`resources/data/dialogues.json`: `facility_finale`, `ending_choice`; `resources/data/quests.json`: `truth`; `scripts/world/map_data.gd`: `facility`; `scripts/ui/dialogue_ui.gd`.)

Classification: **an unfinished/unwired cliffhanger in current playable map progression, alongside an authored ending resource**. It is not accurate to call the whole game “no ending content,” nor to call any of the three endings currently verified playable. Runtime verification was not performed.

---

## 10. Story gaps and contradictions

These are source-level observations, not recommendations to change content.

1. **Ending handoff absent:** `facility_finale` triggers after tape; `ending_choice` is not referenced; quest `truth` promises a broadcast choice. Strongest apparent unfinished story connection. (IDs/maps cited above.)
2. **Corridor quest beat mismatch:** `corridor_clear` advances quest stage, but no current map trigger/dialogue caller references it. `first_zombie_scare` is authored in Ward B and a Corridor trigger requires that same flag. Current spawn/story path may therefore use scare dialogue without the intended clear beat. (Corridor map; IDs `first_zombie_scare`, `corridor_clear`.)
3. **Lobby quest steps and actual event wiring:** `lobby_horde` jumps to stage 2 of a 3-step quest, while no explicit meeting-the-transmitter completion appears in the Lobby map. Mira’s identity as broadcast source is inferable, not explicitly confirmed. (Quest `lobby`; `lobby_arrival`, `lobby_horde`; Lobby map.)
4. **`meet_mira` quest appears unstarted:** definition exists, but no start effect was found; `mira_meeting` starts `trail` instead. (Quest `meet_mira`; `mira_meeting`.)
5. **`trail` is not a clean sequence:** quest text says Police Annex then return to Mira; house warning, Sable, police arrival and settlement arrival set overlapping stages; no explicit completion dialogue found. (Quest `trail`; associated dialogues/maps.)
6. **Weasel promise not paid off:** the insulin trade text promises access to underground door, but flags only `weasel_favor_done`; no shown door reveal/unlock or transition uses it. Current Facility entry is a keycard at Industrial. (Quest `weasel_favor`; `weasel_meeting`; Industrial map.)
7. **Settlement dialogue reuse:** Hale, Sable and Weasel all point to `settlement_talk`, which speaks as Hale. This is likely placeholder/reuse, not individualized dialogue. (Settlement NPC array; `settlement_talk`.)
8. **Response nodes not obviously linked:** Hale’s `deliver_no_fuel`/`deliver_already_paid`, Weasel’s insulin validation/repeat nodes exist but are not named in visible choice links. They may be selected by contextual dialogue code elsewhere; no such binding was confirmed in this inspection. (Dialogue JSON; `dialogue_ui.gd` trade fallback behavior.)
9. **Hale’s map warning has no payoff:** map states “They come OUT of the ground” and circles checkpoint, treatment plant, unmapped road; the current 11-map data has no explicitly named treatment plant map or explanation. (Lore `hale_map`; map list.)
10. **Map chapter/quest chapter boundaries are uneven:** map `industrial`/`facility` are Chapter III, yet `checkpoint_trade` is Chapter II and directly gates Industrial; chapter label is clear in data but there is no explicit chapter-title scene or transition dialogue for II/III found in the story map data. (Map/quest chapter fields; main menu flag `chapter_title`.)
11. **Mira’s radio identity is only implied:** narrative parallels strongly, but no line says “I am the one you heard.” (IDs `radio_first`, `mira_meeting`.)
12. **The sister plot is unresolved in both cases:** Mira’s sister (Ward B) and Weasel’s sister (church) are unnamed; Weasel’s sister receives a short success line, Mira’s has no fate. No evidence they are the same person. (`mira_meeting`, `weasel_meeting`.)
13. **Kestrel terminology shifts:** project, badge, signatory/individual, and “Kestrel Four” are used without a clean definition. (`mira_hub`, `sable_meeting`, lore `kestrel_file`, `ending_choice`.)
14. **No beyond-county or outbreak resolution:** broadcasts say roads are gone/quarantine; maps end at Facility/lift and local connectors. No evacuation, cure, containment resolution or external map is present. (`radio_first`, `radio_second`; map definitions.)
15. **Start quest stage progression is uneven:** `wake` has four steps; dialogue sets stage 1, 2, 3 on specific discoveries and can complete when stage reaches length. Whether stage 0 is explicitly set on start and whether all progression ordering is intended are code/data questions, not a narrative contradiction by themselves. (`quests.json`; `game_state.gd`; dialogue effects.)
16. **No extra on-screen chapter intro/ending data found beyond a menu-set flag:** `main_menu.gd` sets `chapter_title = "Chapter I - Ashes and Rain"`; no matching chapter title dialogue appears in the listed map triggers. Absence of a script reference is not proof that UI never displays it, but no chapter-transition scene was found in the inspected story resources. (`main_menu.gd`, map data, dialogues.)

---

## 11. Final story status

### What the player currently knows (through wired content)
- They woke nameless in Ward B after eleven days, were sedated, and may have been transferred by Miracorp under a Kestrel designation. (`patient_record`, `patient_714`.)
- Someone marked the mirror with a warning about “them” and the radio; the signatory “M” is not identified. (`mirror_warning`.)
- Harlow is quarantined/overrun; the water and hospital are tied to the outbreak; the Facility lies beneath Industrial District. (`radio_first`, `radio_second`, `mira_hub`.)
- The Facility tape claims the protagonist is the immune Ward B subject who survived the reservoir and asked Miracorp staff to stop. (`lab_tape_one`, `lab_log_1`.)
- Mira, Sable, Hale and Weasel each offer local survival knowledge and objectives; the ending recording’s confession is not part of the verified reachable content. (Their dialogue IDs and map data.)

### What the player is supposed to discover
The quest and dialogue data point toward learning the protagonist’s identity and role in Ward B, finding the Kestrel records and Laboratory 2 tapes, understanding why Ward B was sealed, and choosing what to do with a final broadcast. (`quests.json`: `wake`, `trail`, `truth`; `ending_choice`.)

### What the game promises but does not yet demonstrably deliver
- A choice over the last broadcast and consequences (three endings are authored but unwired in the current source graph).
- An answer to Mira’s sister’s fate and the “M” warning.
- Payoff for Weasel’s claim that insulin buys access through a door beneath Industrial.
- A clear definition of Kestrel and the protagonists’ pre-Ward-B chain of events.
- Resolution of the “from underground” threat and quarantine.
- Several quest steps whose authored completion nodes are absent/unreferenced or whose state advances are uneven.

### Connected or fragmented?
The central mystery has a discernible spine: Ward B → Miracorp/Kestrel → immune patient → underground lab → responsibility for sealing Ward B. Mira’s investigation and the records support that spine. Side characters, survival trades and environmental details provide local texture. At the same time, the playable narrative currently appears to stop at the Facility alarm before reaching the confession/choice, while multiple quest/character threads remain dangling. **Assessment:** a connected central premise with an incomplete implementation and some fragmented side-thread wiring—not a fully delivered story arc yet.

---

## Appendix A — exact source inventory consulted

- **Maps and world logic:** `scripts/world/map_data.gd`, `scripts/world/world.gd`, `scripts/world/exit_zone.gd`, `scripts/world/trigger.gd`, `scripts/world/radio.gd`, `scripts/world/npc.gd`, `scripts/systems/scene_router.gd`, `scripts/main/main_menu.gd`.
- **Dialogue and progression:** `resources/data/dialogues.json`, `resources/data/quests.json`, `scripts/ui/dialogue_ui.gd`, `scripts/systems/game_state.gd`.
- **Documents and objects:** `resources/data/lore.json`, relevant map `readables`, `radios`, `items_world`, `loot`, `npcs`, `triggers`, `exits`, and `spawns` arrays.
- **Entrances and UI:** `scenes/main/main_menu.tscn`, the 11 `scenes/world/*.tscn` map wrapper scenes, `scenes/ui/document_viewer.tscn`.

## Appendix B — factuality and runtime caveat

Map/dialogue/quest/lore claims above are based on checked project data and references. Claims about quest completion, map traversability, collision, timing, dialogue presentation and actual player experience are intentionally not presented as runtime-verified. No Godot executable was available for this extraction. An unreferenced dialogue being present in JSON is treated as authored content, not automatically as playable content.
