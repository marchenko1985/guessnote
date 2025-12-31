# Note Memorization Game

A simple browser-based game to help memorize note positions on the grand staff (treble and bass clefs).

## ⚠️ Important Note

**When making significant changes to this project, please update this CLAUDE.md file to reflect the new structure and functionality.**

## What is this?

This is a minimalist note reading practice game where players identify random notes displayed on a musical grand staff. The game includes customizable settings to practice specific clefs and adjustable difficulty.

## Color Palette

The game uses colors extracted from the "Guess the Note" branding image (image.png):

### Primary Colors

| Color Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| **Blue (Accent)** | `#2196F3` | `rgb(33, 150, 243)` | Primary accent color, buttons, interactive elements |
| **Red (Error)** | `#F44336` | `rgb(244, 67, 54)` | Incorrect answers, error states |
| **Green (Success)** | `#4CAF50` | `rgb(76, 175, 80)` | Correct answers, success states (similar lightness to red) |
| **Gold/Yellow** | `#FFC107` | `rgb(255, 193, 7)` | Highlights, secondary accent |

### Neutral Colors

| Color Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| **Black (Text)** | `#1A1A1A` | `rgb(26, 26, 26)` | Primary text color, musical notation |
| **Dark Navy** | `#1A237E` | `rgb(26, 35, 126)` | Dark accents, headings |
| **Light Cream** | `#FFFBF0` | `rgb(255, 251, 240)` | Primary background color, staff paper effect |
| **Soft White** | `#FFFFFF` | `rgb(255, 255, 255)` | Secondary background, card backgrounds |

### Usage Guidelines

- **Accent Blue**: Use for call-to-action buttons, links, and interactive elements
- **Success Green**: Use for correct answer feedback, matching the vibrancy of the error red
- **Error Red**: Use for incorrect answer feedback and error states
- **Gold**: Use sparingly for highlights and special elements
- **Black**: Primary text color for readability
- **Light Cream**: Main background to create a warm, paper-like feel
- **White**: Use for cards, dialogs, and overlays

### Current Implementation Status

The game now uses the full color palette:
- ✅ Background: `#FFFBF0` (Light Cream) - warm paper-like feel
- ✅ Text: `#1A1A1A` (Black) - primary content
- ✅ Headings: `#1A237E` (Dark Navy) - section headers
- ✅ Accent buttons: `#2196F3` (Blue) - call-to-action elements
- ✅ Success feedback: `#4CAF50` (Green) - correct answers
- ✅ Error feedback: `#F44336` (Red) - incorrect answers
- ✅ Card backgrounds: `#FFFFFF` (White) - staff container, forms, dialogs
- ✅ Borders: `#1A237E` (Dark Navy) - consistent framing

## Project Structure

The game consists of two HTML files:

### 1. `index.html` - Settings Page
- Hero section with branded image (image.png)
- Call-to-action title and subtitle
- Game description box explaining what the game is and how it works
- Practice mode selector (Treble, Bass, or Both clefs)
- Rounds input (customizable number of rounds per game)
- Cheat sheet learning tips (yellow highlight box with memorization techniques)
- Quick reference cheat sheet with 6 compact labeled grand staff examples
- Form submits to game.html via GET method
- Fully responsive design for mobile devices

### 2. `game.html` - Game Page
- Reads settings from URL query parameters
- Renders the game with selected options
- Displays grand staff and answer buttons
- Shows results dialog after completion
- Fully responsive design with button wrapping on mobile devices

## How to Run

### Development
1. Start local web server on `localhost:3000`
2. Open `http://localhost:3000/index.html` in any modern web browser
3. Select your practice mode and click "Start Game"

### Production
Simply open `index.html` directly in any modern web browser.

## Development Setup

During development:
- A local web server runs on `localhost:3000`
- Use the Chrome DevTools MCP server to verify runtime errors and console logs
- Both HTML files are self-contained with inlined JavaScript and CSS
- No build process required

## Game Rules

### Settings Configuration
1. **Practice Mode Selection**:
   - **Treble Clef Only**: Practice notes C4-B5
   - **Bass Clef Only**: Practice notes C2-C4
   - **Both Clefs**: Practice full range C2-B5 (default)

2. **Rounds**: Choose how many notes to practice (1-100, default: 10)

### Gameplay
1. **Random notes**: Generated based on selected practice mode (consecutive notes are always different)
2. **No accidentals**: Only natural notes (C, D, E, F, G, A, B) - no sharps or flats
3. **Guess the note**: Click one of the 7 buttons (C-B) or press keyboard keys (C-G) on desktop
4. **Instant feedback**:
   - Correct: The note highlights green
   - Incorrect: Two notes appear - the correct note in black and your guess in red
5. **Auto-advance**: After 1 second, the next round begins automatically
6. **Final results**: After all rounds, a dialog shows your score and accuracy
7. **Restart**: Click "Play One More Time" to return to settings page

## Quick Reference Cheat Sheet

The settings page includes 6 comprehensive visual references (all using grand staff):

### 1. Anchor Notes to Remember
- **Treble clef**: G4 (second line)
- **Bass clef**: F3 (fourth line)

### 2. Notes on Spaces
- **Treble clef**: F4 (first space), E5 (last space)
- **Bass clef**: A2 (first space), G3 (last space)

### 3. Notes on Lines
- **Treble clef**: E4 (first line), F5 (last line)
- **Bass clef**: G2 (first line), A3 (last line)

### 4. A Notes Across Octaves
- **Treble clef**: A4, A5
- **Bass clef**: A2, A3

### 5. Middle C (C4) on Both Clefs
- **Treble clef**: C4 (ledger line below staff)
- **Bass clef**: C4 (ledger line above staff)

### 6. C Notes Across Octaves
- **Treble clef**: C5, C6
- **Bass clef**: C2, C3

All examples use the same compact grand staff size (300x280) with minimal spacing for easy reference.

## Query Parameters

The game uses URL query parameters to pass settings from index.html to game.html:

### Format
```
game.html?clef=treble&rounds=15
game.html?clef=bass&rounds=20
game.html?clef=both&rounds=10
```

### Parameters
- `clef`: Practice mode (`treble`, `bass`, or `both`)
- `rounds`: Number of rounds (positive integer)

### Default Values
If parameters are missing, the game defaults to:
- `clef=both` (full range C2-C6)
- `rounds=10`

## Technologies

- **VexFlow 4.2.2**: Music notation rendering library (loaded from CDN)
- **Vanilla JavaScript**: Simple procedural code, no frameworks
- **Native HTML5**: Uses `<dialog>` element for game-over screen, `<form>` with GET method for settings

## Code Structure

### Settings Page (`index.html`)
```javascript
// VexFlow cheat sheet rendering functions (all use compact 300x280 grand staff)
function renderAnchorNotes() { /* G4 and F3 */ }
function renderSpacesExample() { /* F4, E5 (treble); A2, G3 (bass) */ }
function renderLinesExample() { /* E4, F5 (treble); G2, A3 (bass) */ }
function renderANotesExample() { /* A4, A5 (treble); A2, A3 (bass) */ }
function renderC4Example() { /* C4 (treble and bass) */ }
function renderCNotesExample() { /* C5, C6 (treble); C2, C3 (bass) */ }
window.onload = /* Render all 6 cheat sheets */
```

### Game Page (`game.html`)

**Query Parameter Parsing:**
```javascript
function getSettings() {
  const params = new URLSearchParams(window.location.search);
  return {
    clef: params.get('clef') || 'both',
    rounds: parseInt(params.get('rounds')) || 10
  };
}
```

**Game State:**
```javascript
const game = {
  currentRound: 0,
  totalRounds: settings.rounds,  // From query param
  correctCount: 0,
  incorrectCount: 0,
  currentNote: null,
  previousNote: null,  // Tracks last note for duplicate prevention
  clefMode: settings.clef  // 'treble', 'bass', or 'both'
};
```

**Main Functions:**
- `getSettings()` - Parse URL query parameters
- `initGame()` - Initialize game state and start first round
- `startNewRound()` - Generate random note, track previous note, and render staff
- `getRandomNote()` - Generate random note (different from previous) based on clef mode
- `renderStaff(noteData, highlightColor)` - Render grand staff with single note (VexFlow)
- `renderStaffWithTwoNotes(correctNote, guessedNoteName)` - Render grand staff with two notes for wrong answers
- `handleGuess(noteName)` - Process user's guess, show feedback, advance game
- `handleKeyboardInput(event)` - Process keyboard input (C-G keys) on desktop
- `enableButtons(enabled)` - Enable or disable answer buttons

### Note Representation
```javascript
{
  name: 'C',           // Note letter (C, D, E, F, G, A, B)
  vexflow: 'c/4',      // VexFlow notation (note/octave)
  octave: 4            // Octave number (2-6)
}
```

### Clef Mode Logic

| Mode    | Note Range | Octaves     | Clef Used                           |
|---------|------------|-------------|-------------------------------------|
| treble  | C4-B5      | [4, 5]      | Treble only                         |
| bass    | C2-C4      | [2, 3, 4]   | Bass only                           |
| both    | C2-B5      | [2, 3, 4, 5] | Auto (C4+ = treble, <C4 = bass) |

### Rendering Specifications
- **Staff width**: 200px (compact size)
- **Note positioning**:
  - Single note (correct guess): Centered using formatter width of 120px
  - Two notes (wrong guess): Formatter width of 150px for spacing
- **Renderer size**: 300x280px
- **Grand staff**: Always rendered with both treble and bass clefs connected
- **Feedback colors**:
  - Correct guess: Single green note
  - Wrong guess: Correct note in black, guessed note in red

### Keyboard Support
- **Desktop only**: Automatically enabled for devices with physical keyboards
- **Detection**: Checks for `ontouchstart` and `maxTouchPoints` to exclude mobile devices
- **Keys**: C, D, E, F, G, A, B (both uppercase and lowercase)
- **Behavior**: Same as clicking buttons - calls `handleGuess()` with the note name
- **Disabled during feedback**: Keys ignored when buttons are disabled (during 1-second feedback period)

## How to Modify

### Change Default Practice Mode
Edit the radio button `checked` attribute in `index.html`:
```html
<input type="radio" name="clef" value="treble" checked>
```

### Change Default Rounds
Edit the number input value in `index.html`:
```html
<input type="number" name="rounds" value="20" min="1" max="100">
```

### Modify Note Range for Clef Modes
Edit the octaves array in `getRandomNote()` in `game.html`:
```javascript
switch (game.clefMode) {
  case 'treble':
    octaves = [5];  // Changed from [4, 5] - only octave 5
    break;
  case 'bass':
    octaves = [2, 3];  // Changed from [2, 3, 4] - lower notes only
    break;
  default: // 'both'
    octaves = [2, 3, 4, 5];  // Full range
}
```

### Change Staff Size
Edit the dimensions in `renderStaff()` in `game.html`:
```javascript
const renderer = new Renderer(container, Renderer.Backends.SVG);
renderer.resize(400, 280);  // Increased from 300

const trebleStave = new Stave(10, 40, 300);  // Increased from 200
const bassStave = new Stave(10, 120, 300);   // Increased from 200
```

### Adjust Note Centering
Edit the formatter width in `renderStaff()` in `game.html`:
```javascript
new Formatter().joinVoices([voice]).format([voice], 180);  // Changed from 120
```

### Modify Cheat Sheet
Edit any of the 5 rendering functions in `index.html`:
```javascript
// Example: Add more notes to the A notes example
function renderANotesExample() {
  // ... existing code
  const trebleNotes = [
    new StaveNote({ keys: ['a/4'], duration: 'q', clef: 'treble' }),
    new StaveNote({ keys: ['a/5'], duration: 'q', clef: 'treble' }),
    new StaveNote({ keys: ['a/6'], duration: 'q', clef: 'treble' }), // Added A6
  ];
  // ... rest of function
}
```

### Change Feedback Timing
Edit the `setTimeout` delay in `handleGuess()` in `game.html`:
```javascript
setTimeout(() => {
  // ...
}, 2000);  // Changed from 1000ms to 2000ms (2 seconds)
```

### Change Feedback Colors
Edit the highlight colors in `handleGuess()` and `renderStaffWithTwoNotes()` in `game.html`:
```javascript
// For correct guesses
if (isCorrect) {
  renderStaff(game.currentNote, "blue");  // Changed from "green"
} else {
  // For wrong guesses, edit renderStaffWithTwoNotes() function
  // Change fillStyle and strokeStyle to different color
  guessedStaveNote.setStyle({
    fillStyle: "orange",  // Changed from "red"
    strokeStyle: "orange"
  });
}
```

### Change Clef Boundary (Both Mode)
Edit the octave comparison in `renderStaff()` in `game.html`:
```javascript
const clef = octave >= 5 ? 'treble' : 'bass';  // Changed from >= 4
```

### Add Accidentals (Sharps/Flats)
To add sharps and flats:
1. Expand the note names array in `getRandomNote()` to include variations
2. Expand button UI in both HTML files to show sharp/flat options
3. Update VexFlow notation (e.g., `'c#/4'` for C#4, `'bb/3'` for Bb3)
4. Update cheat sheet to show accidental examples

## Browser Requirements

Requires a modern browser with support for:
- **`<dialog>` element**: Chrome 37+, Firefox 98+, Safari 15.4+
- **`URLSearchParams` API**: For query parameter parsing
- **ES6 JavaScript**: Arrow functions, template literals, const/let, switch statements
- **SVG rendering**: For VexFlow music notation

## Game Flow

1. **Settings page loads** (`index.html`)
2. User selects practice mode and rounds
3. User clicks "Start Game"
4. Browser navigates to `game.html?clef=MODE&rounds=N`
5. Game reads query parameters
6. **Game page loads** with selected settings
7. Game generates random note and displays it on grand staff
8. Player clicks a button to guess the note name
9. Buttons disable to prevent double-clicking
10. Note highlights green (correct) or red (incorrect)
11. After 1 second, round increments
12. If more rounds remain: New note appears (repeat from step 7)
13. If all rounds complete: Dialog shows with results
14. Player clicks "Play One More Time" → Redirects to `index.html`

## Testing Checklist

### Settings Page
- [x] Form renders with radio buttons and rounds input
- [x] Default values: "Both" selected, 10 rounds
- [x] All 6 cheat sheet examples render correctly:
  - [x] Anchor notes (G4 and F3) on grand staff
  - [x] Notes on spaces (F4, E5 treble; A2, G3 bass)
  - [x] Notes on lines (E4, F5 treble; G2, A3 bass)
  - [x] A notes across octaves (A4, A5 treble; A2, A3 bass)
  - [x] Middle C (C4 on both treble and bass clefs)
  - [x] C notes across octaves (C5, C6 treble; C2, C3 bass)
- [x] All cheat sheets use compact grand staff (300x280, same as game)
- [x] Minimal spacing between examples for better layout
- [x] All notes are properly labeled
- [x] Start button navigates to game.html with correct query params

### Game Page - Basic Functionality
- [x] Treble mode: Only generates C4-B5 notes in treble clef
- [x] Bass mode: Only generates C2-C4 notes in bass clef
- [x] Both mode: Generates C2-B5 notes across both clefs
- [x] Custom rounds work (tested 10 rounds)
- [x] Staff is visually compact (200px width)
- [x] Note appears centered in staff
- [x] Dialog shows after correct number of rounds
- [x] "Play One More Time" returns to index.html
- [x] No console errors during gameplay

### Game Page - New Features
- [x] **Keyboard support**:
  - [x] Desktop browser: Pressing C-G keys triggers guesses
  - [x] Keyboard works same as button clicks
  - [x] Both uppercase and lowercase keys work
  - [x] Keyboard disabled during feedback period (buttons disabled)
- [x] **Enhanced error feedback**:
  - [x] Correct guess: Single green note displayed
  - [x] Wrong guess: Two notes displayed (black correct + red guessed)
  - [x] Both notes visible and clearly distinguished
- [x] **Duplicate prevention**:
  - [x] Consecutive notes are always different
  - [x] Works across all clef modes (treble, bass, both)
- [x] **Note range fix**:
  - [x] Treble mode: No notes beyond B5 (no C6, D6, etc.)
  - [x] Both mode: No notes beyond B5 in treble clef
  - [x] All notes readable without excessive ledger lines

## Notes for Developers

This project is intentionally kept simple for non-experienced developers:

### Simplicity Principles
- **No build system** - Just open the HTML files
- **No dependencies** - Only VexFlow from CDN
- **No frameworks** - Pure vanilla JavaScript
- **No classes** - Simple functions and objects
- **Clear naming** - Functions describe what they do
- **Inline handlers** - `onclick="functionName()"` for simplicity
- **Comments** - Explain each major section
- **Global state** - Easy to inspect and debug
- **Native forms** - HTML5 form with GET method (no JavaScript needed)

### File Organization
- `index.html`: 100 lines of HTML/CSS/JS
- `game.html`: 200+ lines of HTML/CSS/JS
- Both files are self-contained and can work offline (except for VexFlow CDN)

### Code Patterns
- **Settings to game**: URL query parameters
- **Game to settings**: Simple link/redirect
- **VexFlow rendering**: Same pattern in both files
- **State management**: Simple object with properties

The code prioritizes readability and modifiability over advanced patterns. Anyone familiar with basic HTML/JavaScript should be able to understand and modify this game.

## Troubleshooting

### Notes not generating in selected clef mode
- Check URL query parameters
- Verify `getSettings()` is parsing correctly
- Check octaves array in `getRandomNote()` switch statement

### Cheat sheet not rendering
- Check browser console for VexFlow errors
- Verify VexFlow CDN is accessible
- Check `window.onload` is calling render functions

### "Play One More Time" not working
- Verify button `onclick` is set to `location.href='index.html'`
- Check browser console for navigation errors

### Staff too small/large
- Adjust `renderer.resize()` dimensions
- Modify stave width parameters
- Update formatter width for note positioning
