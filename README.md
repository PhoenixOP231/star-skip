# Star Skip

[Play online](https://phoenixop231.github.io/star-skip/) · [Download ZIP](https://github.com/PhoenixOP231/star-skip/archive/refs/heads/main.zip)

Pilot a ship through two lanes of incoming asteroids. Each dodge earns one point and increases the speed until you reach cruising speed.

![Star Skip title screen](preview.png)

## Play offline

Choose **Code → Download ZIP** on GitHub. Extract the archive and open **index.html** in a modern browser. The game runs entirely offline.

Press **Space**, click the sky, or tap to start and switch lanes. The first asteroid always comes down the lower lane. Press **P** or **Escape** to pause or resume. After a crash, press **Space** to retry.

## How it works

One HTML file contains the game loop, pixel art, controls, and sounds. Canvas draws each frame, Web Audio generates tones, and local storage remembers the best score when available. No dependencies or build step.

To check scoring, collisions, and restart, open `index.html#test` in a fresh tab and check the browser console for assertion failures. The check finishes on the pause screen.
