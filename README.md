# Cluedo Cue Card - Nyomozói Jegyzetfüzet

A mobile-friendly Hungarian Cluedo detective notepad app for tracking suspects, weapons, and rooms during gameplay.

## Features

- **Player Setup**: Support for 2-6 players with customizable names
- **Three Tracking Categories** (Hungarian):
  - **Ki?** (Who?) - Green, Mustard, Peacock, Plum, Scarlett, White
  - **Mivel?** (With what?) - Gyertyatartó, Tőr, Ólmosbot, Revolver, Kötél, Csavarkulcs
  - **Hol?** (Where?) - Bálterem, Billiárdszoba, Télkert, Ebédlő, Hall, Konyha, Könyvtár, Társalgó, Dolgozószoba

- **Smart Marking System**:
  - ✓ (green) - Player has the card (auto-marks ✗ for all other players)
  - ? (yellow) - Player might have the card
  - ✗ (red) - Player doesn't have the card
  - When removing a checkmark, auto-X marks are automatically cleared

- **Visual Feedback**: Eliminated rows are dimmed with strikethrough
- **Responsive Design**: Works on mobile, tablet, and desktop
- **Classic Theme**: Elegant burgundy and gold Cluedo-inspired design

## Tech Stack

- **Svelte 5** - Modern reactive UI framework with runes
- **Vite** - Fast development and build tool
- **CSS3** - Custom styling with CSS variables

## Development

\`\`\`bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
\`\`\`

## Deployment

This project is configured for deployment on Netlify. Simply connect your GitHub repository to Netlify for automatic deployments.

## Usage

1. Enter player names (minimum 2, maximum 6)
2. Select which player you are using the 👤 button
3. Click "Nyomozás Indítása" to start
4. Tap any cell to open the marking menu
5. Select the appropriate mark based on your deductions
6. When a player has a card (✓), others are automatically marked with ✗

## License

MIT
