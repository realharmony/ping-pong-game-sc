# ping-pong-game-sc
A classic arcade-style Ping Pong game built in Scratch using motion blocks, collision detection, and score variables—packaged as a playable web app on GitHub Pages.

# Ping Pong Game SC

An interactive arcade Ping Pong game built in **Scratch** and deployed as a playable web app using **TurboWarp Packager** and **GitHub Pages**.

🎮 **Play Live:** `https://YOUR-USERNAME.github.io/ping-pong-game-sc/`

---

## About the Game
Inspired by the classic Scratch Pong tutorial, this project puts your reflexes to the test. Keep the ball in play by bouncing it off your paddle—every successful hit earns a point, while letting the ball touch the red floor ends the game.

## How to Play
1. Click the **Green Flag** on the stage to start the game.
2. Move your **mouse cursor** left and right across the stage to control the paddle.
3. Bounce the ball off the paddle to rack up points—don't let it hit the bottom edge!

## Scratch Concepts Used
* **Motion & Move Blocks (`move 10 steps`, `turn`, `if on edge, bounce`):** Controls the ball's continuous movement, bounce angles, and screen-edge deflections.
* **Control & Loops (`forever`, `if...then`):** Keeps the game loop running smoothly and checks for paddle collisions or game-over conditions in real time.
* **Sensing (`touching paddle?`, `mouse x`):** Links paddle position to horizontal mouse movement and detects contact between the ball and the paddle or floor line.
* **Variables (`Score`):** Tracks and resets the player's score dynamically during each round.

## Project Structure
* `index.html` — The standalone HTML5 web build generated via TurboWarp Packager for GitHub Pages.
* `ping-pong-game-sc.sb3` *(optional)* — Original Scratch 3.0 source file for remixing in the Scratch editor.
