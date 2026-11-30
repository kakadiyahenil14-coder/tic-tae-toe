# Tic Tac Toe Game

A browser-based **Tic Tac Toe** game built with **HTML**, **CSS**, and **JavaScript** featuring two-player (`O` vs `X`) gameplay, win/draw detection, and instant resets[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span).

## Features

- **Two-Player Mode:** Alternates turns between **Player O** and **Player X**[span_3](start_span)[span_3](end_span)
- **Win & Draw Detection:** Checks all **8** winning combinations and detects draws after **9** moves[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)
- **Result Banner:** Shows the winner or draw message with a **New Game** button[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)
- **Instant Reset:** Restart anytime using the **Reset Game** button[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)
- **Responsive Layout:** Uses `vmin` and `vh` sizing for different screen sizes[span_11](start_span)[span_11](end_span)

## Tech Stack

- **HTML5:** Game grid, buttons, and message container (`index.html`)[span_12](start_span)[span_12](end_span)
- **CSS3:** Flexbox layout, `vmin` sizing, shadows, and colors (`style.css`)[span_13](start_span)[span_13](end_span)
- **JavaScript:** Turn state, event listeners, and winner/draw logic (`app.js`)[span_14](start_span)[span_14](end_span)

## Project Structure

```text
tic-tac-toe/
├── index.html
├── style.css
└── app.js
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/kakadiyahet14-coder/tic-tac-toe.git
```

2. Open the project folder:

```bash
cd tic-tac-toe
```

3. Open `index.html` in your browser[span_15](start_span)[span_15](end_span).

## How to Play

- **Player O** starts first on any empty box[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)
- **Player X** plays next on an empty box[span_18](start_span)[span_18](end_span)
- Get **3** matching marks in a row, column, or diagonal to win[span_19](start_span)[span_19](end_span)
- Fill all **9** boxes with no winner to get a **Draw**[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span)
- Click **New Game** or **Reset Game** to play again[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span)
