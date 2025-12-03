# One-Punch-Arena
One Punch Arena 3D 👊

A fast-paced top-down survival shooter built entirely in a single file using HTML5 Canvas. You play as the strongest hero, fighting off endless waves of "Hero Hunters" in a closed arena. The game features intelligent AI that actively strafes to dodge attacks and a difficulty system that scales enemy speed based on your kill count.

## Features

- **Single-file implementation**: Everything is contained in `index.html` - no external dependencies
- **Top-down 3D-style gameplay**: Pseudo-3D visual effects with grid-based arena
- **Intelligent AI**: Enemies actively dodge incoming bullets by strafing
- **Progressive difficulty**: Enemy speed increases with your kill count
- **Wave-based gameplay**: Survive increasingly difficult waves of enemies
- **Responsive controls**: WASD for movement, mouse for aiming and shooting

## How to Play

1. Open `index.html` in a modern web browser
2. Click "START GAME"
3. Use **WASD** keys to move your character
4. Use your **mouse** to aim
5. **Click** to shoot (or hold to auto-fire)
6. Survive as long as you can!

## Game Mechanics

- **Health**: You have 100 health points. Enemies deal 5 damage on contact (with a cooldown)
- **Invulnerability**: After taking damage, you flash white and are briefly invulnerable
- **Waves**: Each wave spawns more enemies with a staggered spawn system
- **Difficulty scaling**: Enemy speed increases by 2% per kill
- **Enemy AI**: Enemies detect nearby bullets and strafe perpendicular to dodge them

## Technical Details

- Built with vanilla JavaScript and HTML5 Canvas
- No external libraries or frameworks required
- Runs entirely client-side
- Fixed 800x600 canvas for consistent gameplay

## Browser Compatibility

Works in all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript

Enjoy the game! 👊
