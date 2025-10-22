# Hunt the Ace Card Game

A web-based card game where players try to find the Ace of Spades among shuffled cards. Built with vanilla HTML, CSS, and JavaScript.

## Game Overview

Hunt the Ace is a classic card guessing game where players must identify the Ace of Spades after cards are shuffled. The game features 4 rounds with decreasing point values and includes smooth animations and local storage for game persistence.

## Features

- **4-Round Gameplay**: Each round offers different point values (100, 50, 25, 10)
- **Card Animations**: Smooth flip animations, shuffle effects, and fly-in transitions
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Game Persistence**: Automatically saves progress using localStorage
- **Interactive UI**: Real-time score tracking and status updates

## Game Rules

1. Click "Play Game" to start
2. Watch as 4 cards (King of Hearts, Jack of Clubs, Queen of Diamonds, Ace of Spades) are shuffled
3. Try to identify which card is the Ace of Spades
4. Earn points for correct guesses:
   - Round 1: 100 points
   - Round 2: 50 points  
   - Round 3: 25 points
   - Round 4: 10 points
5. Complete all 4 rounds to finish the game

## Technical Implementation

### File Structure
```
Hunt_the_ace_game-main/
├── index.html          # Main HTML structure
├── main.js            # Game logic and functionality
├── style.css          # Styling and animations
└── images/            # Card images and assets
    ├── AceSpades.png
    ├── card-AceSpades.png
    ├── card-back-Blue.png
    ├── card-JackClubs.png
    ├── card-KingHearts.png
    └── card-QueenDiamonds.png
```

### Key Technologies
- **HTML5**: Semantic structure with grid layout
- **CSS3**: Flexbox/Grid, 3D transforms, keyframe animations
- **JavaScript ES6**: DOM manipulation, event handling, localStorage API

### Core Features Implementation

**Card System**
- Dynamic card creation with flip animations
- CSS 3D transforms for realistic card flipping
- Grid-based positioning system

**Shuffle Algorithm**
- Randomized position swapping
- Visual shuffle animations with left/right movements
- 500-iteration shuffle cycle for fairness

**Game State Management**
- Round progression tracking
- Score calculation system
- Game persistence with localStorage
- Resume incomplete games functionality

**Responsive Design**
- CSS custom properties for scalable dimensions
- Media queries for mobile optimization
- Touch event support for mobile devices

## Installation & Setup

1. Clone or download the project files
2. Open `index.html` in a web browser
3. No additional dependencies required

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Game Controls

- **Mouse**: Click cards to select
- **Touch**: Tap cards on mobile devices
- **Keyboard**: Tab navigation support

## Local Storage

The game automatically saves:
- Current score
- Round number
- Game completion status

Players can resume interrupted games when returning to the page.

## Performance Optimizations

- Efficient DOM manipulation
- CSS transforms for smooth animations
- Minimal JavaScript footprint
- Optimized image assets

---

*Enjoy playing Hunt the Ace! Try to achieve the maximum score of 185 points by finding the Ace in every round.*