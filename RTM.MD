# Traceability Matrix

GDD v1.7.0 §10, updated for Lesson 01 v2.0.1.

The standard `dotnet restore`, `dotnet build`, and `dotnet test` commands succeeded outside the Codex sandbox. The build reported 0 warnings and 0 errors. All 21 tests passed, with 0 failed and 0 skipped. All required manual scenarios passed, including both prescribed EOF scenarios. Each EOF run printed “You leave the dungeon.” once and exited with code 0.

| Requirement ID | Status | Evidence (Component, Artifact, Source File) | Notes |
|---|---|---|---|
| AGB-FR-001 | VERIFIED | Room.cs: Room and Connect. RoomTests (5/5) and RoomConnectionTests (5/5) passed. The manual round trip displayed Entrance, Gallery, Archive, Gallery, Entrance. | Three-room dungeon. |
| AGB-FR-002 | PARTIAL | Program.cs: ShowRoom. Startup, movement, and LOOK displayed the expected descriptions and exits. | Visible-room descriptions and exits verified. Item and object display and darkness are later lessons. |
| AGB-FR-003 | PARTIAL | Player.cs: TryMove. PlayerTests (6/6) passed. Manual GO EAST, GO NORTH, GO SOUTH, GO WEST followed both reciprocal links. | Ordinary exits verified. Closed-door blocking is pending. |
| AGB-FR-004 | PARTIAL | PlayerTests rejection cases passed. Manual GO NORTH and GO UP each reported the reason and that the player remained in Entrance. LOOK confirmed Entrance. | Absent exits and unsupported directions verified. Doors, other blockers, and darkness are pending. |
| AGB-FR-005 |  |  |  |
| AGB-FR-006 |  |  |  |
| AGB-FR-007 |  |  |  |
| AGB-FR-008 |  |  |  |
| AGB-FR-009 |  |  |  |
| AGB-FR-010 |  |  |  |
| AGB-FR-011 |  |  |  |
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
| AGB-FR-024 |  |  |  |
| AGB-FR-025 | VERIFIED | Program.cs: QUIT branch. Manual QUIT printed “You leave the dungeon.” once and exited with code 0. | Voluntary termination as specified in GDD §6.6. |
| AGB-RULE-001 |  |  |  |
| AGB-RULE-002 |  |  |  |
| AGB-RULE-003 | PARTIAL | RoomTests and PlayerTests identity and inspection cases passed. Manual round trip and LOOK after rejection confirmed persistent location and connections. | Lesson 01 location and links verified. Later world-state changes are pending. |
| AGB-RULE-004 |  |  |  |
| AGB-RULE-005 |  |  |  |
| AGB-NFR-001 | PARTIAL | Program.cs console session manually exercised GO, LOOK, and QUIT. | Text interface verified for the Lesson 01 command set. |
| AGB-NFR-002 | PARTIAL | Manual scenarios showed movement, rejection, usage, inspection, and exit feedback. | Feedback verified for the Lesson 01 command set. |
| AGB-NFR-003 | PARTIAL | InputTests (5/5) passed. Manual blank input, malformed commands, JUMP, GO UP, case and whitespace, and both Command Prompt EOF scenarios behaved as expected. | Robust input verified for the Lesson 01 command set. |
| AGB-NFR-004 |  |  |  |
| AGB-NFR-005 |  |  |  |
| AGB-NFR-006 |  |  |  |
