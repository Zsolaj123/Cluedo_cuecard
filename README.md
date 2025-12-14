# Cluedo Cue Card - Detective Notepad

A mobile-friendly bilingual (Hungarian/English) Clue/Cluedo detective notepad app for tracking suspects, weapons, and rooms during gameplay, replacing and improving on the notepad that comes with the game by default. 
Available on https://cluedoo.netlify.app

## Features

- **Bilingual Support**:
  - 🇭🇺 Hungarian (default) / 🇬🇧 English
  - Toggle with flag button in header
  - Language preference saved in browser

- **Player Setup**: Support for 2-6 players with customizable names

- **Three Tracking Categories**:
  | Hungarian | English | Items |
  |-----------|---------|-------|
  | **Ki?** | **Who?** | Green, Mustard, Peacock, Plum, Scarlett, White |
  | **Mivel?** | **With What?** | Candlestick, Knife, Lead Pipe, Revolver, Rope, Wrench |
  | **Hol?** | **Where?** | Ballroom, Billiard Room, Conservatory, Dining Room, Hall, Kitchen, Library, Lounge, Study |

- **Smart Marking System**:
  - ✓ (green) - Player has the card (auto-marks ✗ for all other players)
  - ? (yellow) - Player might have the card
  - ✗ (red) - Player doesn't have the card
  - When removing a checkmark, auto-X marks are automatically cleared

- **Solution Detection**:
  - 🎯 **MURDERER!/WEAPON!/LOCATION!** - When all players marked ✗ (definite answer)
  - ❓ **Possible** - When 1-2 players marked ? and rest ✗ (possible answer)

- **Game Management**:
  - 💾 **Auto-save** - Game state persists in browser (survives refresh)
  - 🔄 **New Game** - Start new game with same or different players

- **Game Rules** (📜):
  - Complete ruleset in both languages
  - Covers: objective, setup, movement, suggestion, accusation
  - Includes secret passages and note-taking tips

- **Visual Feedback**: Eliminated rows are dimmed with strikethrough
- **Responsive Design**: Works on mobile, tablet, and desktop
- **Classic Theme**: Elegant burgundy and gold Cluedo-inspired design

## Tech Stack

- **Svelte 5** - Modern reactive UI framework with runes
- **Vite** - Fast development and build tool
- **CSS3** - Custom styling with CSS variables

## Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Deployment

This project is configured for deployment on Netlify. Simply connect your GitHub repository to Netlify for automatic deployments.

## Usage

### English
1. Click the 🇭🇺 flag to switch to English (shows 🇬🇧)
2. Enter player names (minimum 2, maximum 6)
3. Select which player you are using the 👤 button
4. Read the rules by clicking "📜 Game Rules" if needed
5. Click "Start Investigation" to begin
6. Tap any cell to open the marking menu
7. Select the appropriate mark based on your deductions
8. When a player has a card (✓), others are automatically marked with ✗
9. Watch for solution indicators: 🎯 (definite) or ❓ (possible)
10. Use "New Game" to start over when finished

### Magyar (Hungarian)
1. Alapértelmezetten magyar nyelven indul
2. Add meg a játékosok neveit (min. 2, max. 6)
3. Válaszd ki melyik játékos vagy te a 👤 gombbal
4. Olvasd el a szabályokat a "📜 Játékszabályok" gombra kattintva
5. Kattints a "Nyomozás Indítása" gombra
6. Érintsd meg bármelyik cellát a jelölési menühöz
7. Válaszd ki a megfelelő jelölést
8. Ha egy játékosnál ✓ van, a többieknél automatikusan ✗ lesz
9. Figyeld a megoldás jelzőket: 🎯 (biztos) vagy ❓ (lehetséges)
10. Használd az "Új Játék" gombot új játék indításához

## License

MIT
