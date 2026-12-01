# Field Notes
I made a small webpage with three creature cards. Each creature has a name, a mood, and its own greeting. Visitors can press a button to hear its greeting.
- I put the Character class in its own JavaScript module.
- I imported that class into the CreatureCard module.
- The class is a reusable plan; Moss, Pebble, and Sunny are separate instances.
- The custom `<creature-card>` element creates the card's HTML.
- Each card keeps its own hello count, so clicking one card does not change the others.
The cards use real HTML buttons, so they can be reached with Tab and activated with Enter or Space. The response paragraph uses `aria-live="polite"` so assistive technology can announce the new greeting.

## Link
[link](https://et2882-stack.github.io/front-end-web/week_12/index.html)

# Final Presentation
[Presentation](https://www.figma.com/deck/gqji2ST23cAm1rjGFVZ9Es)