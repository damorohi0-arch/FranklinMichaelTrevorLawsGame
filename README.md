# The Principia Drift

A short, choice-based story game about Newton's three laws of motion.

You are **Connor**, a junior engineer on the salvage tug *Principia*. The engines are dead, an asteroid is getting closer, and your crewmates are **Nomad Princeton** (a very calm, very old navigator) and **Monty** (a ship AI who has decided he is "at rest"). Use Newton's laws to save the ship, and Nomad.

## How to play

Open `index.html` in any web browser and click through the choices. Nothing to install.

There are two endings, plus a recap of the three laws at the end.

## Play it online with GitHub Pages

1. In this repository, go to **Settings → Pages**.
2. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
3. After a minute or two, GitHub shows your game's link at the top of that page.

## Edit the story

Everything is in `index.html`. Each scene is an entry in the `P` object inside the `<script>`, with its text and its choices. Copy an existing one to add a new scene.

## The physics

- **First law (inertia):** things keep doing what they're doing unless a force acts.
- **Second law (F = ma):** the same push moves a lighter thing more.
- **Third law (action/reaction):** push on something and it pushes back, so throwing something one way sends you the other.
