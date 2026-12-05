# Splash

A one-button basketball shooting game. Hold to aim, release to shoot, and score through a rim whose height changes every shot.

**Play it:** https://splash.kevinlewis.net/
**Project write-up:** https://kevinlewis.net/projects/splash/

## How to play

- **Hold** the mouse button (or touch) to start aiming. An arrow shows the shot angle.
- **Release** to take the shot.
- A ball that drops through the rim off the backboard is worth 1 point. A clean shot through the gold rim, without touching the backboard, is worth 3 points and sets off fireworks.

## How it works

- **Shot mechanic:** the shot angle follows the aim arrow at the moment of release, so the game stays one-button while the player still controls direction and timing.
- **Basket variation:** the hoop height is randomized within a set range for each attempt, so no two shots are identical.
- **Animation:** the player sprite dribbles up before each shot and runs off screen after it, using timed sprite swaps driven by a few state flags.
- **Feedback:** separate sounds and a firework effect for 1-point and 3-point shots.

## Built with

- [crisp-game-lib](https://github.com/abagames/crisp-game-lib), a small JavaScript framework for one-button arcade games
- Plain JavaScript; the game code is in [`splash/main.js`](splash/main.js)

## Run it locally

The game is static files. Serve the repo folder with any static server and open `game.html`:

```
npx serve .
```

`index.html` is the site page that wraps the game; `game.html` runs the game on its own. If WebGL is unavailable, the game falls back to canvas.

## Background

Made solo for a CMPM 170 one-button game prompt (2021). I designed and coded the whole game: the shooting mechanic, scoring, animations, sound and game loop.
