Tic Tac Toe Game
​A clean, responsive, browser-based Tic Tac Toe game built using vanilla HTML, CSS, and JavaScript. Designed with a classic two-player local mode (O vs X), real-time win and draw detection, and instant game resets.
​Features
​Two-Player Gameplay: Alternates turns seamlessly between Player O and Player X.
​Automatic Win & Draw Detection: Evaluates all 8 standard winning combinations after every move and detects draws when all 9 cells are filled without a winner.
​Full-Screen Result Overlay: Displays a dedicated banner announcing the winner or a draw, complete with a New Game trigger.
​Instant Reset: Clear the board and restart at any point mid-match using the Reset Game button.
​Responsive Viewport Scaling: Uses vmin and vh units so the 3 \times 3 grid scales cleanly across desktop and mobile screens.
​Tech Stack
​HTML5: Semantic structure for the 3 \times 3 button grid and result overlay.
​CSS3: Flexbox layout, responsive vmin sizing, soft shadows, and a custom color palette (#548687 slate teal background, #ffffc7 cream game tiles, and #b0413e crimson symbols).
​JavaScript (ES6+): DOM manipulation, turn state tracking, move counter, and win-pattern validation.
​Project Structure
