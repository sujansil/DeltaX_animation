# DeltaX: from a single point

A scroll-driven animation I made for DeltaX. It starts with one point, moves through nine chaos and particle scenes, and forms the DeltaX title. The equation card changes with the scene.

Open `index.html` in a browser and scroll slowly. There is no build step, server, package manager or external API. `experience.js` contains the Canvas 2D renderer and the scene data; `index.html` contains the page and scroll layout.

I precompute the longer trajectories, then project a bounded number of particles while the page moves. That keeps the animation simpler than running the numerical models on every frame. Mobile screens use fewer particles, and reduced-motion settings stop the continuous movement. Some scenes are visual interpretations of the equations rather than exact scientific plots.

To change the displayed equations, edit `equationCards` in `experience.js`. `bounds` controls where each scene starts and ends along the scroll.
