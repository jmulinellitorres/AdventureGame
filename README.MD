# Adventure Game

## Project Overview

Adventure Game is a text-based dungeon exploration game developed in C# as the COMP 2400 Object-Oriented Programming capstone project.

The player explores interconnected rooms, collects and uses items, interacts with objects, encounters creatures, and attempts to recover the Treasure. The game ends when the player obtains the Treasure, is defeated, or voluntarily quits.

The project was developed incrementally through Lessons 01–10 according to the Adventure Game Game Design Document (GDD) v1.7.0.

## Requirements

- .NET 10 SDK
- Git
- A command-line terminal
- Visual Studio Code or another C# development environment (optional)

Verify that the required tools are installed:

```cmd
dotnet --version
git --version
```

## Clone the Repository

```cmd
git clone https://github.com/jmulinellitorres/AdventureGame.git
cd AdventureGame
```

## Restore Dependencies

```cmd
dotnet restore
```

## Build the Solution

```cmd
dotnet build
```

## Run Automated Tests

```cmd
dotnet test
```

The completed Lesson 10 test suite contains 99 automated tests.

## Run the Game

```cmd
dotnet run --project src/AdventureGame
```

## Deployment

Publish the application in Release configuration:

```cmd
dotnet publish src/AdventureGame/AdventureGame.csproj -c Release -o publish
```

Run the published application:

```cmd
dotnet publish/AdventureGame.dll
```

The framework-dependent published application requires the .NET 10 runtime.

## Gameplay Commands

| Command              | Description                                  |
| -------------------- | -------------------------------------------- |
| GO direction         | Move through an available exit.              |
| LOOK                 | Inspect the current room when illuminated.   |
| TAKE object          | Collect an available item.                   |
| DROP object          | Place a carried item in the current room.    |
| USE object           | Use a carried item.                          |
| USE object ON target | Use a carried item on a specified target.    |
| OPEN object          | Attempt to open an accessible Door or Chest. |
| INTERACT object      | Interact with a supported local object.      |
| INVENTORY            | Display carried items.                       |
| QUIT                 | End the game voluntarily.                    |

Commands are case-insensitive. Supported movement directions are NORTH, SOUTH, EAST, and WEST.

## Demonstration Paths

### Successful Adventure

Start a fresh game and enter the following commands:

```text
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
TAKE WEAPON
INTERACT LEVER
GO NORTH
GO EAST
OPEN WOODEN DOOR
GO EAST
TAKE POTION
USE POTION
USE WEAPON ON GOBLIN
GO EAST
OPEN TREASURE CHEST
TAKE TREASURE
TAKE CHEST KEY
OPEN TREASURE CHEST
LOOK
TAKE TREASURE
```

The session ends in Victory after the designated Treasure is collected.

### Grue Defeat

Start a fresh game:

```text
GO EAST
GO NORTH
LOOK
```

The Grue defeats the player before the normal LOOK operation executes.

### Goblin Defeat

Start a fresh game:

```text
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
INTERACT LEVER
GO NORTH
OPEN WOODEN DOOR
GO EAST
GO EAST
```

The first guarded movement wounds the player. The second defeats the player and terminates the game.

### Safe Dark-Room Retreat

Start a fresh game:

```text
GO EAST
GO NORTH
GO SOUTH
QUIT
```

### Voluntary Termination

Start a fresh game:

```text
QUIT
```

The game terminates normally.

## Repository Structure

```text
AdventureGame/
├── src/
│   └── AdventureGame/
│       ├── AdventureGame.csproj
│       └── C# source files
├── tests/
│   └── AdventureGame.Tests/
│       ├── AdventureGame.Tests.csproj
│       └── Automated test files
├── .gitignore
├── AdventureGame.slnx
├── README.MD
└── RTM.MD
```

## Incremental Development

| Lesson | Implementation                   |
| ------ | -------------------------------- |
| 01     | Dungeon and Player               |
| 02     | Items, Take, Drop, and Inventory |
| 03     | Darkness and Grue                |
| 04     | Command Refactoring              |
| 05     | Lamp                             |
| 06     | Doors, Keys, and Locks           |
| 07     | Levers and World-State           |
| 08     | Goblins                          |
| 09     | Potions and Weapons              |
| 10     | Treasure Chests and Victory      |

The Git commit history preserves the incremental development and verification of each lesson.

## Verification and Traceability

Automated tests are implemented using xUnit. Manual gameplay verification and debugger inspections supplement the automated test suite.

The [Requirement Traceability Matrix](RTM.MD) documents the 36 GDD requirement identifiers, their implementation evidence, verification results, and status.
