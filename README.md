# Mercuria  
Mercuria is a chess bot you play against in your browser. The engine is written in Python. The website is plain HTML, CSS, and JavaScript.  
   
Made in three days for MACS-HACK 2026 by a team of two.

![Mercuria board and engine readout](docs/screenshot.png)

## Status

Working. Play it here: https://arkdios.github.io/Mercuria/frontend/

The engine runs on a free Render server that sleeps when idle, so the first move can take about
30 seconds.

## Tech stack  
  
| Part | Technology |  
| --- | --- |  
| Frontend | HTML, CSS, JavaScript |  
| Backend | Python, Flask |  
| Frontend hosting | GitHub Pages |  
| Backend hosting | Render |  

## How it works  
   
1. The player moves a piece on the board.  
2. The frontend sends the game state to the backend through its API.  
3. The backend searches for the best reply.  
4. The reply goes back to the browser and the board updates.  
   
### The engine

- Alpha-beta search with iterative deepening and a quiescence search
- Transposition table with Zobrist hashing
- Move ordering
- Switches on the page turn these off, so you can compare how deep the engine gets

## Project structure  
   
```
Mercuria/
├── backend/
│   ├── app.py
│   ├── board.py
│   ├── config.py
│   ├── engine.py
│   ├── evaluation.py
│   ├── move_ordering.py
│   ├── movegen.py
│   ├── search.py
│   ├── transposition_table.py
│   └── zobrist.py
├── frontend/
│   ├── api.js
│   ├── board.js
│   ├── index.html
│   ├── main.js
│   └── style.css
└── README.md
```  
  
## Credits  
   
Chess pieces, the board, and some UI elements are free assets from the web.  
Chess pieces' sprites used here originated from ChessCraft Creative Commons made by Stuart Spence.  
Source/URL: https://gitlab.com/zulban/chesscraft-creative-commons  
License: CC BY-SA 4.0  