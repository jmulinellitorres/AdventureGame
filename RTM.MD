# Traceability Matrix

GDD v1.7.0 §10, updated through Lesson 03 v4.4.2.

Lesson 01. The standard `dotnet restore`, `dotnet build`, and `dotnet test` commands succeeded outside the Codex sandbox. The build reported 0 warnings and 0 errors. All 21 tests passed, with 0 failed and 0 skipped. All required manual scenarios passed, including both prescribed EOF scenarios. Each EOF run printed “You leave the dungeon.” once and exited with code 0.

Lesson 02. Standard `dotnet restore`, `dotnet build`, and `dotnet test` succeeded outside the Codex sandbox. Both intermediate builds and the final build reported 0 warnings and 0 errors. All 32 tests passed, with 0 failed and 0 skipped. Both checkpoints, all five manual scenarios, the cumulative inventory model check, the Feature Preview, and both Command Prompt EOF regressions passed. Each EOF run printed “You leave the dungeon.” once and exited with code 0.

Lesson 03. Standard `dotnet restore`, `dotnet build`, and `dotnet test` succeeded outside the Codex sandbox. All 35 tests passed, with 0 failed and 0 skipped. The build reported 0 warnings and 0 errors. Both intermediate checkpoints, all six prescribed manual scenario categories, the Feature Preview, and debugger inspections passed. Explicit QUIT and actual EOF in Archive each printed “You leave the dungeon.” once and exited with code 0. After correcting the DROP narration, the build, all 35 tests, both DROP scenarios, and the carried-item debugger inspection passed again.

| Requirement ID | Status | Evidence (Component, Artifact, Source File) | Notes |
|---|---|---|---|
| AGB-FR-001 | VERIFIED | Room.cs: Room and Connect. RoomTests (5/5) and RoomConnectionTests (5/5) passed. The manual round trip displayed Entrance, Gallery, Archive, Gallery, Entrance. Lesson 02 reran RoomTests (5/5) and RoomConnectionTests (5/5). The manual route traversed both reciprocal links. | Three-room dungeon. |
| AGB-FR-002 | PARTIAL | Program.cs: ShowRoom. Startup, movement, and LOOK displayed the expected descriptions and exits. Lesson 02 ShowRoom displayed empty Entrance, both Gallery items, and Archive contents before and after TAKE and DROP. Lesson 03: Program.cs, ShowRoom. Manual dark entry concealed Archive's description, exits, and items. Safe retreat and LOOK displayed Gallery normally. Direct helper inspection confirmed the darkness guard precedes normal output. | Lit-room descriptions, exits, ordinary items, and unlit darkness concealment verified. Active illumination and later visible contents remain pending. |
| AGB-FR-003 | PARTIAL | Player.cs: TryMove. PlayerTests (6/6) passed. Manual GO EAST, GO NORTH, GO SOUTH, GO WEST followed both reciprocal links. Lesson 02 reran PlayerTests (6/6) and traversed both links in both directions while carrying items. Lesson 03: Player.cs, TryMove and ReturnDirection. DarknessStateTests passed successful EAST, NORTH, and SOUTH movement and return-direction tracking. Manual SOUTH safely returned from Archive to Gallery. | Ordinary movement and actual retreat verified. Closed doors and other blocking conditions remain pending. |
| AGB-FR-004 | PARTIAL | PlayerTests rejection cases passed. Manual GO NORTH and GO UP each reported the reason and that the player remained in Entrance. LOOK confirmed Entrance. Lesson 02 reran PlayerTests and reproduced absent-exit and unsupported-direction feedback followed by LOOK in Entrance. Lesson 03: DarknessStateTests confirmed rejected WEST and UP preserved CurrentRoom and ReturnDirection. Lit-room manual GO NORTH and GO UP produced ordinary failure feedback and preserved Entrance. | Absent exits and unsupported directions verified. Doors and later blocking conditions remain pending. |
| AGB-FR-005 | PARTIAL | Room.cs: IsLit and constructor overloads. Program.cs: guarded ShowRoom. DarknessStateTests passed. Manual entry concealed Archive's description, exits, and items. Debugger inspection confirmed Entrance and Gallery were lit, Archive was dark, and the original Brass Token remained in Archive. | Visibility without a Lamp is implemented and verified. Active illumination is deferred. |
| AGB-FR-006 | PARTIAL | Player.cs: ReturnDirection. Program.cs: syntax validation and centralized Grue hazard before normal execution. GrueCommandTests passed. Manual scenarios verified actual retreat, fatal wrong-way and unsupported movement, fatal item attempts, fatal LOOK and INVENTORY, and safe rejection of malformed input. Debugger inspections confirmed intercepted TAKE and DROP did not change original item membership. | No-Lamp hazard slice implemented and verified. Lamp exceptions and light-loss cases remain pending. |
| AGB-FR-007 |  |  |  |
| AGB-FR-008 | VERIFIED | Room.Items, PlaceItem, ShowRoom. ItemTests passed original-reference, duplicate-placement, and read-only-view checks. Manual LOOK showed zero, one, and multiple items. | Rooms can hold zero or more collectibles. |
| AGB-FR-009 | VERIFIED | Player.TryTake and TAKE. TakeTests passed current-room transfer, first matching reference, retained-view, and rejection cases. Manual TAKE removed Old Coin from Gallery and Brass Token from Archive. | The selected original item moves from the current room into inventory. |
| AGB-FR-010 | VERIFIED | Player.Inventory and ShowInventory. TakeTests confirmed two carried references in take order. Manual INVENTORY showed the empty state and listed both names and descriptions in order. | Multiple items can be carried and displayed. |
| AGB-FR-011 | VERIFIED | Player.TryDrop and DROP. TakeTests confirmed original-reference placement and rejection. Manual DROP placed Old Coin in Archive, followed by travel and retake. | The carried item moves into the current room. |
| AGB-FR-012 |  |  |  |
| AGB-FR-013 |  |  |  |
| AGB-FR-014 |  |  |  |
| AGB-FR-015 |  |  |  |
| AGB-FR-016 |  |  |  |
| AGB-FR-017 |  |  |  |
| AGB-FR-018 |  |  |  |
| AGB-FR-019 |  |  |  |
| AGB-FR-020 |  |  |  |
| AGB-FR-021 |  |  |  |
| AGB-FR-022 |  |  |  |
| AGB-FR-023 |  |  |  |
| AGB-FR-024 | PARTIAL | Program.cs: Grue defeat message and command-loop termination. GrueCommandTests passed fatal GO and TAKE sequences. Manual fatal encounters terminated before normal execution or voluntary farewell. | Grue defeat is implemented and verified. Other causes of defeat remain pending. |
| AGB-FR-025 | VERIFIED | Program.cs: QUIT branch. Manual QUIT printed “You leave the dungeon.” once and exited with code 0. Lesson 02 Feature Preview and QUIT regression again printed the farewell once and exited with code 0. Lesson 03: Program.cs, QUIT branch and NormalizeInput(null). Separate explicit QUIT and actual EOF sessions in Archive each printed “You leave the dungeon.” once, produced no Grue encounter, and exited with code 0. | Voluntary termination remains verified in lit and dark rooms. |
| AGB-RULE-001 | PARTIAL | Program places each sample item once. ItemTests rejected a duplicate reference within one room. TakeTests checked source and destination for original-reference transfers. | Unique placement is a dungeon-design invariant. Sample collectibles and supported transfers are verified. Placement of later physical objects is pending. |
| AGB-RULE-002 | VERIFIED | TakeTests (5/5) checked original references, removal from the source, destination membership, retained views, and rejected transfers. Manual TAKE and DROP confirmed both sides. | Taking and dropping transfer original objects between room and inventory. |
| AGB-RULE-003 | PARTIAL | RoomTests and PlayerTests identity and inspection cases passed. Manual round trip and LOOK after rejection confirmed persistent location and connections. TakeTests and the manual DROP, travel, and retake route confirmed that the coin stayed in Archive through travel and returned to the end of inventory. | Lesson 01 location and links verified. Later world-state changes are pending. |
| AGB-RULE-004 |  |  |  |
| AGB-RULE-005 |  |  |  |
| AGB-NFR-001 | VERIFIED | Program.cs console session manually exercised GO, LOOK, and QUIT. Lesson 02 manual sessions exercised all six commands through the text console. | All implemented gameplay is playable through the text interface. |
| AGB-NFR-002 | PARTIAL | Manual scenarios showed movement, rejection, usage, inspection, and exit feedback. Lesson 02 manual checks displayed transfer successes, missing-item feedback, grammar errors, and inventory state. | Feedback verified through Lesson 02. Later commands and hazard feedback are pending. |
| AGB-NFR-003 | PARTIAL | InputTests (5/5) passed. Manual blank input, malformed commands, JUMP, GO UP, case and whitespace, and both Command Prompt EOF scenarios behaved as expected. Lesson 02 reran InputTests (5/5), accepted case-insensitive multiword input, rejected malformed and unavailable requests, and passed both prescribed EOF runs. | Robust input verified through Lesson 02. Later commands and target types are pending. |
| AGB-NFR-004 |  |  |  |
| AGB-NFR-005 |  |  |  |
| AGB-NFR-006 | VERIFIED | Program.cs: DescribeGrueEncounter. Manual GO, DROP, and INVENTORY scenarios produced command-sensitive narration; LOOK exercised the fallback. After correcting the DROP narration, both missing-item and carried-item DROP scenarios passed. Debugger inspection confirmed Old Coin remained in inventory, Brass Token remained in Archive, and the narrative described an interrupted attempt without claiming a completed transfer. All 35 automated tests passed after the correction. | Representative context-sensitive narration verified for Lesson 03. Reassess when later gameplay interactions are introduced. |
