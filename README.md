# Neon Pac

A classic Pac-Man inspired browser game with a modern neon arcade aesthetic.

## How to Play

- **Arrow Keys** or **WASD** to move Pac-Man
- **P** to pause/resume
- **Enter** to start or restart
- **Mobile**: Swipe or use on-screen D-pad

**Objective:** Collect all dots in the maze to advance to the next level. Avoid the ghosts or you lose a life!

## Features

### Gameplay
- Classic Pac-Man maze with tunnels (wrap-around on left/right sides)
- Collect dots (10 pts) and power pellets (50 pts)
- 4 ghosts with different AI behaviors:
  - **2 Random ghosts** - move unpredictably
  - **2 Chase ghosts** - follow the player
- 3 lives per game
- Progressive difficulty (ghosts speed up each level)
- Bonus fruit spawns occasionally

### Visual Style
- Neon purple/magenta theme
- Glowing maze walls with CSS effects
- Animated Pac-Man with opening/closing mouth
- Floating ghost animations
- Pulsing power pellets
- Responsive design for all screen sizes

### Audio
- Synthesized sound effects using Web Audio API
- Sounds for: dot collection, power pellets, death, win, start

### Technical
- High score saved to localStorage
- Smooth 60fps animation
- Touch controls for mobile devices
- No external dependencies

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Language** | HTML5, CSS3, JavaScript (ES6+) |
| **Rendering** | HTML5 Canvas |
| **Audio** | Web Audio API |
| **Storage** | localStorage |
| **Deployment** | Vercel |
| **Hosting** | GitHub Pages |

## File Structure

```
Pacman/
├── pacman.html      # Complete game (HTML + CSS + JS)
├── vercel.json      # Vercel deployment config
└── README.md        # This file
```

## Controls

| Input | Action |
|-------|--------|
| ↑ / W | Move Up |
| ↓ / S | Move Down |
| ← / A | Move Left |
| → / D | Move Right |
| P | Pause/Resume |
| Enter | Start/Restart |

## Scoring

- Regular Dot: **10 points**
- Power Pellet: **50 points**
- Fruit Bonus: **100-500 points** (based on level)
- Level Complete Bonus: **based on remaining lives**

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## License

MIT License