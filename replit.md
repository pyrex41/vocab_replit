# Playcademy Vocab Gauntlet - Godot Implementation

## Project Overview
A vocabulary learning application built with Godot 4.3 for elementary students (grades 3-5). The game implements spaced repetition learning through engaging mini-games with a mocked backend.

## Project Status
**Last Updated:** November 5, 2025

### Completed Features
- ✅ Main menu with grade selection (3, 4, 5)
- ✅ Mock backend with 15 vocabulary words across all grades
- ✅ Session management system
- ✅ 5 distinct activity types:
  - Flashcard introduction
  - Multiple choice (meaning selection)
  - Spelling practice
  - Fill-in-the-blank
  - Synonym/antonym selection
- ✅ Progress tracking and scoring
- ✅ Results screen with performance feedback
- ✅ Web export configuration
- ✅ HTTP server setup

## Architecture

### Project Structure
```
vocab_game/
├── scenes/
│   ├── activities/          # Individual activity scenes
│   │   ├── flashcard_activity.tscn
│   │   ├── multiple_choice_activity.tscn
│   │   ├── spelling_activity.tscn
│   │   ├── fill_blank_activity.tscn
│   │   └── synonym_antonym_activity.tscn
│   ├── activity_controller.tscn  # Main activity manager
│   ├── main_menu.tscn            # Grade selection menu
│   └── results_screen.tscn       # Session results
├── scripts/
│   ├── activities/          # Activity-specific logic
│   ├── mock_backend.gd      # Mocked API backend
│   ├── session_manager.gd   # Session flow control
│   ├── activity_controller.gd
│   ├── main_menu.gd
│   └── results_screen.gd
├── export/                  # Web export output
└── project.godot           # Godot project configuration
```

### Technical Stack
- **Engine:** Godot 4.3 (GL Compatibility renderer)
- **Language:** GDScript
- **Export Target:** HTML5/WebAssembly (binary .scn format)
- **Server:** Python 3.11 HTTP server

### Technical Implementation Notes

**Scene Export Format:**
- Godot 4 compiles .tscn scenes to binary .scn format during export
- Binary scenes stored in `.godot/exported/<hash>/export-*.scn` paths
- `.tscn.remap` files map original paths to binary versions
- All scenes correctly packed into `index.pck` for web deployment

**Results Data Persistence:**
- `SessionManager.last_session_results` caches session data before scene transitions
- `ResultsScreen` reads from this cache during `_ready()`
- Ensures score/progress data survives scene changes
- Critical for correct end-of-session display

### Mock Backend
The mock backend (`scripts/mock_backend.gd`) provides:
- 15 vocabulary words (5 per grade level)
- Each word includes: word, definition, example sentence, synonyms, antonyms
- Session generation with randomized activities
- Progress tracking and scoring
- Simulated API endpoints matching the real backend spec

### Game Flow
1. **Main Menu** → Select grade level (3, 4, or 5)
2. **Session Start** → Backend generates 10 random words with 2 activities each (20 total)
3. **Activity Loop** → Complete activities sequentially with instant feedback
4. **Results Screen** → View score and performance summary

### Activity Types
1. **Flashcard** - Introduction to word with definition and example
2. **Multiple Choice** - Select correct definition from 4 options
3. **Spelling** - Type the word given its definition
4. **Fill-in-the-Blank** - Complete sentence with missing word
5. **Synonym/Antonym** - Choose correct synonym or antonym

## Running the Project

### Local Development
```bash
# Start the web server
python server.py

# Game will be available at http://0.0.0.0:5000/
```

### Workflow
The project uses a configured workflow called "Vocab Game Server" that automatically:
- Starts Python HTTP server on port 5000
- Serves the exported Godot game
- Provides webview preview

### Re-exporting the Game
If you make changes to the Godot project:
```bash
cd vocab_game
../godot --headless --export-release "Web" export/index.html
```

## WebGL2 Compatibility Note
The game requires WebGL2 support. Browser console logs confirm successful initialization:
```
OpenGL API OpenGL ES 3.0 (WebGL 2.0 (OpenGL ES 3.0 Chromium)) - Compatibility
```

Some embedded browser environments may show a WebGL2 error on initial load, but the game loads correctly in modern browsers and the Replit preview after caching clears.

## Future Enhancements
- Add audio pronunciation for words
- Implement real backend API integration
- Add more vocabulary words
- Create sentence generation activity
- Add persistent user progress tracking
- Improve UI animations and visual polish
- Add difficulty progression

## Development Notes
- All game logic is in GDScript
- Backend is fully mocked for standalone operation
- Export uses GL Compatibility renderer for maximum browser support
- Threading disabled for web export compatibility
- Server includes CORS headers for proper isolation

## User Preferences
- Backend should remain mocked for now
- Focus on educational value and age-appropriate design
- Simple, colorful UI suitable for elementary students
