AI Game Maker — Technical Plan

1. Initial Platform

- Browser-based website.
- Supports desktop and mobile browsers.
- Responsive interface.

2. Frontend

Purpose:
Display the AI Game Maker interface.

Planned technology:

- HTML
- CSS
- JavaScript

3. Game Engine

Initial choice:

- Phaser

Purpose:

- Run 2D games.
- Handle player movement.
- Handle collisions.
- Manage enemies.
- Manage levels.
- Handle game controls.

4. AI Integration

Purpose:

- Understand game descriptions.
- Generate structured game plans.
- Create game configurations.
- Suggest changes to existing games.

Initial approach:
Use an existing AI model through a secure API.

5. Game Generator

Purpose:

- Convert AI game plans into playable games.
- Load characters and environments.
- Configure enemies and abilities.
- Create level layouts.

6. Game Testing

Before showing a generated game:

- Check that the game loads.
- Check that player controls work.
- Check that levels can be completed.
- Check that collisions work.
- Check that the game can restart.

7. Data Storage

Future planned features:

- User accounts.
- Saved games.
- Game project settings.
- Generated game data.

Possible technology:
Supabase.

8. Security

- Never expose private AI API keys in browser code.
- Validate generated game data.
- Run generated games in an isolated environment.
- Limit generation requests and usage.

9. Development Milestones

Milestone 1:
Create a basic playable 2D platformer.

Milestone 2:
Add characters, enemies and multiple levels.

Milestone 3:
Build a prompt-based game generator.

Milestone 4:
Connect an AI model.

Milestone 5:
Build AI-powered editing.

Milestone 6:
Add accounts, saving and sharing.

Milestone 7:
Research and develop 3D generation.

10. Main Development Goal

Build a reliable AI-powered game creation platform that generates playable games rather than just game descriptions or images.
