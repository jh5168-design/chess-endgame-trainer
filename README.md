# Advanced Chess Endgame Decision Trainer

An interactive training project designed to help chess players improve endgame decision-making through focused positions, practical choices, and immediate feedback.

## Intended Audience

This prototype is designed for intermediate and advanced chess players who want to improve their strategic decision-making in endgame positions.

## Run the prototype

No installation or build step is required. Open `index.html` directly in a modern web browser.

Alternatively, serve the folder locally:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Prototype testing

The prototype was manually tested in a browser. The chessboard displayed correctly, all four options worked as expected, each score and explanation appeared correctly, and the strongest available option was shown correctly. No issues requiring revision were observed.

## AI Tool and Selected Prompts

AI Tool Used: Codex in the ChatGPT desktop app.

Selected prompts included:

- “Build the first prototype of an Advanced Chess Endgame Decision Trainer for intermediate and advanced chess players.”
- “Each option must have a different decision-quality score from 0–100. The system should NOT treat the problem as simply correct or incorrect.”
- “When the user selects an option, display the selected option’s Decision Quality score, a short explanation, the strongest available option, and why that option is stronger.”

## Reflection

AI helped me turn my initial idea into a working interactive prototype and generated the HTML, CSS, and JavaScript needed to build the interface and interactions. It was especially useful for quickly creating the chessboard, choice buttons, scoring feedback, and explanations.

However, I still had to make the main design and learning decisions myself. I decided that this should not be a traditional correct-or-incorrect chess quiz. Instead, each plausible decision receives a different score because in an endgame, several choices may be playable even though one gives better winning chances. I also decided to keep the first prototype focused on one chessboard and one main interaction rather than adding larger features such as accounts, levels, social features, or a chess engine.

I also tested the prototype myself to make sure the chessboard displayed correctly, all four options worked, the expected scores appeared, and the explanations and strongest-option comparison were displayed correctly.

This process showed me why coding knowledge still matters when working with AI. AI can generate code quickly, but I still need to understand what the program is supposed to do, describe the behavior precisely, test whether the output matches my intention, and identify what should be changed. Coding knowledge helps me evaluate and control what AI creates rather than simply accepting the generated result.
