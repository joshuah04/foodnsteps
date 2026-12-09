# food'n'steps

A game about how people eat: each player eats a meal one action at a time, and their sequence is compared with everyone else's.

## Meals

**Meal**:
A dish the player is served, defined by its ingredients and the actions allowed on them. Ramen is the only one so far.
_Avoid_: Dish, level

**Ingredient**:
One edible or usable part of a meal, with a starting amount, for example noodles, broth or chili oil.
_Avoid_: Item, topping (a topping is just a kind of food ingredient)

**Food**:
An ingredient that gets eaten or drunk, so its amount counts toward finishing the meal.

**Side**:
An ingredient that is added to the bowl rather than eaten, such as salt or chili oil. It has uses rather than portions.
_Avoid_: Condiment, seasoning (seasoning is what you *do* with a side)

**Action**:
Something the player can do to an ingredient or the whole bowl, as offered in the action menu, for example "Slurp noodles".
_Avoid_: Move, step (a step is an action that was *taken*)

## Plays

**Play**:
One player's run through a meal, from being served until they press Finish or the bowl is empty. A play keeps its steps whether or not the meal was finished.
_Avoid_: Session, playthrough, game

**Step**:
One action as taken during a play, in order, with what it removed.
_Avoid_: Move, event

**Completed**:
Says whether a play ended with every food ingredient at zero. An uncompleted play is still a play, and it is compared alongside completed ones.
_Avoid_: Abandoned, partial

**Opening**:
The first step of a play.
_Avoid_: First move

**Style**:
The single label a play earns from how it was eaten, such as "Noodle Rusher" or "Bowl Drainer". Every play gets exactly one.
_Avoid_: Profile, personality, type
