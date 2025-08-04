# D&D Dungeon Master Assistant

A Claude Code-powered Dungeons & Dragons Dungeon Master assistant that creates immersive adventures, manages game worlds, and ensures continuity across sessions.

## Features

- **Expert D&D 5E Rules Integration**: Consults specialized rules expert for accurate gameplay
- **Deep Memory System**: Remembers all past events, relationships, and player patterns
- **Organized File Structure**: Systematic campaign, player, and session management
- **Living World**: NPCs and locations evolve based on player actions
- **True Random Dice**: Uses bash commands for authentic randomness

## Quick Start

### Basic Usage

To begin a new campaign, simply start with:

> "Create a world with three players. You will interact and communicate with me to confirm the world setting and the three player characters."

The assistant will guide you through:
1. World creation and setting establishment
2. Player character creation and backstories
3. Initial scene setup
4. Campaign initialization

### Example Interaction Flow

```
You: Create a world with three players. You will interact and communicate with me to confirm the world setting and the three player characters.

DM: I'll help you create an exciting D&D world and characters! Let me start by setting up the campaign structure and then we'll work together to define everything.

[The DM will then guide you through world-building and character creation]
```

## File Structure

The assistant automatically organizes your campaign with this structure:

```
./
├── campaigns/              # Campaign data
│   └── [campaign-name]/
│       ├── world.md       # World settings
│       ├── current-scene.md # Current scene
│       ├── npcs/         # NPC data
│       └── locations/    # Location data
├── players/               # Player data
│   └── [player-name]/
│       ├── character.md  # Character sheet
│       ├── inventory.md  # Item list
│       └── notes.md      # Player notes
├── sessions/             # Game logs
│   └── [date]/
│       ├── summary.md    # Game summary
│       └── log.md        # Detailed log
├── game-state/           # Game state
│   ├── initiative.md     # Combat order
│   ├── active-quest.md   # Current quests
│   ├── world-state.md    # World state
│   └── rulings.md        # Rules rulings record
└── memory-index/         # Memory system
    ├── entities/         # Entity relationships
    ├── events/          # Event timeline
    └── player-patterns/ # Behavioral patterns
```

## Key Capabilities

### Memory Integration
- Remembers all past interactions and events
- NPCs remember previous encounters
- Locations show effects of past actions
- Player patterns influence story development

### Rules Expertise
- Accurate D&D 5E rule application
- Automatic rules consultation for complex situations
- Consistent ruling documentation

### Immersive Storytelling
- Vivid scene descriptions
- Dynamic NPC interactions
- Consequence-driven narrative

## Usage Examples

### Character Actions
```
You: I want to visit the blacksmith to buy a new sword

DM: [The assistant recalls your previous interactions with the blacksmith and weaves them into the current scene, creating continuity and depth]
```

### Combat Scenarios
```
You: I want to flank the orc while our ranger provides covering fire

DM: [Remembers your previous tactical coordination and applies appropriate bonuses/penalties based on past performance]
```

### Investigation and Exploration
```
You: I examine the strange amulet we found

DM: [Cross-references the amulet with all past events, potentially revealing deep story connections]
```

## Getting Started

1. Clone or download this repository
2. Ensure you have Claude Code installed
3. Navigate to the project directory
4. Start with: "Create a world with three players..."
5. Follow the guided setup process

## Advanced Features

- **Multi-player Support**: Handles multiple players with turn management
- **Session Logging**: Automatic detailed game logs
- **Pattern Recognition**: Learns player preferences and adapts
- **Rule Consistency**: Documents and maintains consistent rulings
- **World Continuity**: Every action has lasting consequences

## Tips for Best Experience

- Be descriptive in your actions for richer responses
- The assistant learns from your preferences over time
- Past decisions will influence future story developments
- NPCs will remember and react to your previous interactions

---

*Powered by Claude Code with specialized D&D 5E rules expertise and advanced memory recall capabilities.*