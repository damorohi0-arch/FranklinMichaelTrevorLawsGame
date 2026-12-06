[README (1).md](https://github.com/user-attachments/files/35930829/README.1.md)
# Newton's Workshop: A Forces and Motion Game

An interactive educational video game that demonstrates **Newton's Three Laws of Motion** through road safety, sports, transportation and everyday situations.

**Play it:** open `index.html` in any browser, or use the GitHub Pages link (Settings → Pages → Deploy from `main`).

## The team and the story

Three lab partners guide the player through three missions. Their names are colored in the game.

| Character | Colour | Role in the story | Mission |
|---|---|---|---|
| **Franklin** | green | Safety tester | 1. The Crash Lab (1st Law) |
| **Michael** | blue | Physicist | 2. The Cart Race (2nd Law) |
| **Trevor** | orange | Builder | 3. The Balloon Rocket (3rd Law) |

## What the product includes (outputs)

1. **A playable prototype.** Three interactive labs, each with tasks, live data, a real-life quiz and a star rating.
2. **A demonstration.** The `Watch the demo` button runs a guided tour: two experiments per law, each with an explanation.
3. **A short explanation of the science.** The `Science notes` screen, and the summary below.

## Scientific principles applied

**1st Law: Inertia.** An object keeps its state of rest or constant velocity unless an unbalanced force acts on it.
*Game:* in the crash test, the car is stopped by a barrier in 0.2 s, but the unbelted dummy keeps moving forward at the car's old speed until the dashboard stops it. The seatbelt supplies the unbalanced force that slows the dummy with the car.

**2nd Law: F = m × a.** Acceleration = net force ÷ mass, in the direction of the net force.
*Game:* two shopping carts get the same push; the cart with three times the mass has one third of the acceleration. Friction (6 N) is subtracted, so a push of 6 N or less gives zero net force. To match accelerations, the player must raise the force in proportion to the mass (F = m × a + friction).

**3rd Law: Action and reaction.** Forces come in equal and opposite pairs acting on different objects.
*Game:* a balloon pushes air backward (action) and the air pushes the car forward (reaction). Both arrows are drawn the same size. More cargo means more mass, so the same push gives less acceleration.

All numbers are calculated from `a = F ÷ m` and constant-acceleration motion, so every result can be checked by hand.

## How the game meets the success criteria

| Criteria | How it is addressed |
|---|---|
| Scientific accuracy | The motion is calculated from the laws, not faked. Results match hand calculations (e.g. 30 N on 10 kg and 30 kg gives 2.4 and 0.8 m/s²). |
| Creativity and innovation | Original characters, animated labs, a "predict and test" mission structure, and a balloon-car parking challenge. |
| Functionality | Runs from one HTML file with no installation. Tested end to end in a browser: every task, quiz and demo step works. |
| Real-life application | Road safety (seatbelts), sports (soccer, skateboarding, swimming), transportation (buses, trucks, rockets) and everyday life (shopping carts, tablecloths). |
| Educational value | Every mission has tasks, live data, hints, a 3-question real-life check with feedback, and a plain-language summary. |

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript in one file)
- `README.md`: this file

## Team roles (fill in your names)

| Role | Name | Contribution |
|---|---|---|
| Toy and game designer | | Missions, tasks, story |
| Engineer | | Lab mechanics, forces and friction values |
| Programmer | | Code |
| Artist | | Animated scenes, colors, characters |
| Tester | | Played every mission, checked results |
| Physicist | | Checked the science and the explanations |
