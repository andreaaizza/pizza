# pizza-aizza-v1.0.0

aa · 2026-11-30 · v1.0 · PUBLIC

## Ingredients

Makes 4 tray pizzas from about 1.6 kg of dough; total time about 4 h 30 min (3 h + 1 h proofing).

| Ingredient | Amount | Notes |
| --- | --- | --- |
| Fresh brewer's yeast | 25 g (1 cube) | e.g. [25 g cubes](https://www.eurocateringshop.it/lieviti/1598-lievito-di-birra-cubetti-25gr.html) |
| Soft wheat flour type 00 | 1000 g | e.g. [Barilla type 00](https://www.barilla.com/it-it/prodotti/farine-e-cereali/farine/farina-di-grano-tenero-tipo-00); keep 1 tbsp aside for the container |
| Fine salt | 20 g (about 1 level tbsp) | 2 % of the flour |
| Water | 500 g in winter, 535 g in summer | lukewarm, about 30 °C |
| Extra virgin olive oil, dough | about 1.5 tbsp, about 20 g |  |
| Extra virgin olive oil, trays | 0.5 tbsp per pizza | plus a drizzle on the tomato |
| Tomato | to taste | good quality |
| Mozzarella | to taste | cut in 2-3 cm cubes |

## Preparation

Set up a warm, draught-free proofing place before touching the flour.

1. Preheat the oven to 75 °C only to warm it up fast, then switch the heating elements off and leave only the oven light on. Proofing happens at 30-35 °C: yeast slows above about 40 °C and dies at about 55-60 °C.
2. Warm the water to lukewarm, about 30 °C.
3. Get a proofing container large enough (more than 5 l) and dust its bottom with the 1 tbsp of flour set aside.

## Method

Six phases: mix, knead, oil, first proof (3 h), final proof (1 h), bake (10 min per tray).

### Phase 1: mix

1. Spread the flour on the work surface (marble or granite works well) and shape a mound with a well in the centre.
2. Add the salt and the yeast to the well. Crumble the yeast into small grains, about 2 mm radius, by rubbing it between your hands with a little flour.
3. Mix everything by hand.
4. Add the water a little at a time, 50-70 g per pour. After each pour, mix the dough evenly by hand: one hand at first, then both.
5. By the last pour use both hands and gather all the flour: the work surface must be left clean.

### Phase 2: knead until smooth

1. On the clean surface, knead hard with both hands: stretch the dough with the palm, then fold the stretched ends back together.
2. Repeat until the dough is uniform and no longer sticks to your hands.

### Phase 3: oil

1. Poke holes in the dough with your fingers and pour the olive oil (about 20 g) into the holes.
2. Knead again until the dough is smooth and uniform.

### Phase 4: first proof, 3 h

1. Put the dough in the floured proofing container and cover it with a damp cloth, so it does not stick.
2. Check the oven has cooled to 30-35 °C (leave the door ajar if it is warmer), then leave the dough in it (light on, heat off) for 3 h.

### Phase 5: final proof, 1 h

1. The dough should have grown to about 2-3 times its volume. Take it out and close the oven at once to keep the heat.
2. Use the tray it will bake in: at room temperature, or better warmed in the oven to the dough's temperature.
3. Divide the dough into 4 equal balls, a quarter each (about 390 g) and set them on baking paper in the 4 corners of the tray.
4. Cover with the same cloth and put back in the oven for 1 h.

### Phase 6: bake

1. Take the dough out of the oven and keep it warm, e.g. covered with the cloth.
2. Heat the oven to 220 °C (pizza mode or static).
3. Per tray: spread 0.5 tbsp of oil evenly with your fingers, then stretch one ball evenly over the whole tray. Two trays at a time are fine if the oven holds its temperature.
4. Add the tomato with a drizzle of oil on top.
5. Bake 5 min.
6. Add the mozzarella in 2-3 cm cubes.
7. Bake 5 min more. Done.

## Sequence diagram

```mermaid
sequenceDiagram
    participant C as Cook
    participant S as Work surface
    participant K as Container
    participant T as Tray
    participant O as Oven
    Note over C,O: Prep
    C->>O: preheat 75 °C, then heat off, light on
    C->>C: water to 30 °C
    C->>K: 1 tbsp flour on the bottom
    Note over C,O: 1 Mix
    C->>S: mound + well, salt, crumbled yeast
    loop 50-70 g of water per pour
        C->>S: pour water, mix, leave the surface clean
    end
    Note over C,O: 2 Knead
    C->>S: knead, stretch, fold until not sticky
    Note over C,O: 3 Oil
    C->>S: poke holes, add oil, knead until uniform
    Note over C,O: 4 Proof 3 h
    C->>K: dough in, damp cloth on top
    K->>+O: into the oven, cooled to 30-35 °C
    Note right of O: 3 h
    O-->>-C: dough out, about 2-3x the volume, close the oven
    Note over C,O: 5 Proof 1 h
    C->>T: 4 balls of a quarter each, baking paper, corners, same cloth
    T->>+O: back in
    Note right of O: 1 h
    O-->>-C: dough out, kept warm under the cloth
    Note over C,O: 6 Bake
    C->>O: heat to 220 °C, pizza mode or static
    loop each tray, 2 at once if the oven holds 220 °C
        C->>T: 0.5 tbsp oil, stretch 1 ball, tomato + oil on top
        T->>O: bake 5 min
        C->>O: add mozzarella in 2-3 cm cubes, bake 5 min
        O-->>C: pizza ready
    end
```

Solid arrows are actions by the cook, dashed arrows bring the dough back out of the oven; the oven activations are the 3 h and 1 h proofs.

## Notes

Quality matters: real extra virgin olive oil, good tomato, good mozzarella. No engine-grade oil.

## Glossary

- `tbsp`: tablespoon, 15 ml
