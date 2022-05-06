**Reflex** is a TypeScript framework for creating reactive behaviors for interactive environments and autonomous agents in virtual worlds. It is inspired by a number of popular packages in the React ecosystem: [React hooks](https://reactjs.org/docs/hooks-intro.html), [MobX](https://mobx.js.org/README.html), [Zustand](https://www.npmjs.com/package/zustand), [Recoil](https://recoiljs.org/), [React-Query](https://react-query.tanstack.com/), [Solid.js](https://www.solidjs.com/) and others.

Unlike these other packages, however, Reflex isn't intended to be used for generating HTML web pages. Instead, its purpose is to drive behavior of interactive elements within an interactive 3D virtual world, particularly the kind of world used in VR applications and games. Reflex isn't responsible for rendering or visualization - rather, it manages the "game logic": the state of the game world and how that state evolves over time. Reflex is particularly useful for implementing story-driven experiences, that is, experiences where the sequence of events is driven by one or more story arcs; however, it can also be used for other kinds of interactive experiences as well.

**BIG SCARY WARNING: This is still very much a work in progress.**

## Reactive formulas

Although the Reflex framework contains many different features and subsystems, it is organized around a single core idea: using "reactive programming" techniques (popularized in frameworks such as React.js) to manage the changing state of the virtual world.

A typical game engine uses an "event-based" model of behavior: a game designer or programmer writes code, often in a scripting language, which subscribes to various event sources within the game engine, and then unsubscribes to those events when the code goes out of scope. While this approach may seem fairly simple at first, it has a number of disadvantages that get worse as the scale and complexity of the game increases. For one thing, combining the results of multiple event sources requires keeping a lot of state variables around. Also, having to ensure that every subscription to an event source is paired with a corresponding unsubscription means opportunities for bugs and memory leaks.

By contrast, Reflex is based around the idea of *formulas*, which function much like the formulas in a spreadsheet. Imagine a spreadsheet in which cell `A1` has a formula that references the value of cells `A2` and `A3`. There's no need to manually "subscribe" to those cells - the spreadsheet engine simply knows that when the value of cells `A2` or `A3` changes, then cell `A1` needs to be recalculated. In fact, the spreadsheet engine can automatically determine the minimal amount of work needed to keep the whole spreadsheet up to date.

Of course, data sources in a game world are not arranged in rows and columns like a spreadsheet; rather, they form a directed graph of dependencies. A hypothetical AI-controlled enemy may decide to attack the player based on a number of inputs: the physical distance between the two characters, the current health level, relative combat power, whether there are any allies nearby, or any number of other factors depending on the needs of the game. Formulas within the Reflex framework can depend on a diverse and flexible selection of possible data sources, including user input, actor state, combat, stories and quests, traps and puzzles, and so on.

```ts
// An example of a chest that opens when the player comes within 4 meters.
// Because this formula references object positions, it will be re-evaluated
// when those positions change.
const actions: ISceneryModule = {
  exampleChest: {
    // Override the 'open' attribute of the chest with a reactive formula.
    open: () => {
      const self = withSelf();
      const player = withPlayer();

      // "self.position" and "player.position" are reactive variables.
      return self.position.distanceTo(player.position) <= 4;
    },
  },
};
```

One way to visualize this is to think of the entire game world, and everything in it, as a kind of mathematical equation. This equation is made up of constants (the data provided by the game author), variables (the inputs from the user and the mutable state of the world), operators, and functions: all of which are arranged according to the designer's intent. The output of this equation is a set of parameters which drive the animation and state of the 3D objects presented to the player.

This approach matches closely with our intuitive notions of cause and effect logic - that is, for most things we naturally tend to think in terms of *states* rather than *events*:

* *Am I hungry?*
* *Does this faction hate me?*
* *How much gold do I have?*

In electronic engineering, this is referred to as "level-triggered" logic, which means that the output of a circuit depends on the level of input - whether the voltage at the input terminal is high or low. The alternative is "edge-triggered" logic, meaning that the circuit is sensitive to *changes* in the input, a transition from low to high or vice versa.

For most kinds of game logic, it's more natural to think about states ("levels") than it is to think about state *transitions* ("edges").

## Reactivity and Time

The concept of *time* in a game world is hard to deal with in an imperative language. The rate at which the story unfolds, and the order in which those events occur, are far removed from the execution order of statements within a function or source file. It does no good if your sweeping epic plays out in 12 microseconds.

There are really two different time scales involved: there's the time scale of machine instructions and CPU clock cycles, and the time scale of events as perceived by the player. Bridging the gap between these two realms means the game author has to do extra work to ensure that modifications to the game state happen on the right schedule.

There is also added complexity around the fact that any sequence of events has to be interruptible - if you kill the quest giver before completing the quest, the game needs to recover gracefully. So merely having an `async` function with `awaits` is not good enough.

There’s complexity around integrating the output of multiple event sources, where the events can occur in any order - you need state to keep track of which events have already occurred.

Similarly, imperative code only has effect when it’s actually executing, but you don’t want to have every script running constantly, checking to see what's changed. In order to maintain the high frame rates expected of modern games, game logic has to be careful to limit what calculations are performed each animation update cycle. Requiring the game developer to do this "execution triage" means even more work.

The alternative is to use a *declarative* approach - rather than coding a set of instructions that execute in a predetermined order, we simply tell the framework what we want to have happen, and let it figure out how to do it. We can specify dependency relationships that say that some things have to happen before other things, but like a mathematical equation (or spreadsheet formula) those relationships are *timeless* - they hold true even when they are not being evaluated.

This is exactly what reactive programming is about.

## Backtracking

Often a story requires certain steps to be carried out in a particular order. Say a character is in a tavern and wants a drink - so they formulate a plan to:

* (a) get up from the table they are sitting in;
* (b) go over to the bartender and buy a drink;
* (c) go back to their table, drink in hand, and sit down, and
* (d) enjoy their delicious beverage.

All is well and good if everything goes according to plan. But what if a churlish villager bumps into our character and knocks the drink out of their hand? Now step (d) can no longer proceed since the character no longer has a drink - the plan has failed. Instead, we must regress back to step (a) to get another drink (assuming we don't pick a fight with the moron who spilled our drink!).

With reactive programming and declarative goals, we can build goals that are capable of *regression* - that is, backtracking to earlier states and re-evaluating those goals in light of the new situation. These goal hierarchies can be constructed out of standard building blocks (subgoals) or you can invent new building blocks of your own.

## World-Splitting

Reflex is also designed to work with large virtual worlds, where only a portion of the world is loaded into memory at any given time. This "world splitting" is similar in concept to the "code splitting" functionality of bundlers like [Webpack](https://webpack.js.org/) and [Vite](https://vitejs.dev/). As the player moves about the landscape, different 3D models and resources are loaded into the game. This includes the data that defines the game logic for those elements.

Objects which are far from the current view position can be put into a "suspended" state, whereby the formulae associated with that object stop reacting to state changes. Later when the object comes into view, reactivity is "resumed" and those formulae will be re-evaluated with the most recent state.

This also means that formulas can include references to resources which are loaded asynchronously and then cached. A formula knows when the resource is ready to use, and also knows when it has been evicted from the cache.

## Reflection and Integration

Reflex includes a reflection system that allows JavaScript classes to become interactively editable. Often a game or VR application will have many internal data structures that control behavior. It is convenient to be able to edit these structures in a property sheet UI. This requires adding runtime type information to the classes and other data types so that the editor UI can know how to render the appropriate widgets for modifying the properties of that type. Reflex provides the framework for adding these annotations at the class level, as well as facilities for serializing and deserializing this data into JSON.

There is a separate package which provides a set of React UI widgets for interactively editing objects which have been annotated with property types.

Here's an example of what an interactive property editor could look like:

<img width="333" alt="reflex-edit" src="https://user-images.githubusercontent.com/1166135/163053407-72b3714b-dd86-4f76-b6d7-445266d2d1da.png">

## What Reflex is not

* Reflex is not a game engine; rather it is one component that makes up a game engine.
* Reflex is not a single unified solution, but rather a toolbox of different approaches for managing state.
* Reflex does not define any specific behavior or appearance for 3D objects, since behaviors will be different for different types of games and apps. Instead those behaviors are implemented as components or plugins, authored on top of the Reflex framework.
* Reflex is not a machine learning system, although it does resemble an expert system in some respects. There is no "learning from examples" or training data; creating behavioral content within the framework is meant to be a creative, artistic experience.
* Reflex is not finished; it is still very much a work in progress, although it is being used in the development of a game.

## Release Status

Reflex will eventually be open source, however it has not yet been released to the public. The main reason is because it is still under development. I (Talin) am developing reflex in conjunction with a game engine which has also not yet ready for release. In fact, the code in this repo is actually a snapshot of the work in progress, which is currently in another repo; in the unlikely event that someone else wants to contribute code to Reflex, I'll go ahead and do the work needed to make this repo the source of truth.

Reflex currently "works" in the sense that it's a very useful tool for what I am working on, but it is not yet at the point where it would be useful to someone else other than me. One missing piece is some kind of small demo game that could demonstrate the utility of Reflex without being too complex to understand.

Example showing a spear trap driven by a pressure plate: 

[![Example Video](https://img.youtube.com/vi/C-_TpDRSh2w/0.jpg)](https://www.youtube.com/watch?v=C-_TpDRSh2w "Example Video")

## Prior Work

I (Talin) am the author of a number of scripting languages for early games - particularly **SAGA** and **SAGA 2**, which are currently supported by the SCUMM VM. I also worked with a number of other custom game languages (**Edibles** at PostLinear entertainment, and **Edith** at Maxis, which was used in *The Sims*) during my time at those companies.

In a non-professional capacity, I've programmed other embedded languages in games, particularly Lua, Python and C#. I've studied, but not used, Papyrus (used in the Bethesda Creation Kit) and GODOT Script.

Over the years, I've developed a hunch that what games need to increase author productivity is not better syntax or clever languages, but rather rethinking the semantics of execution. Reflex is my attempt to validate this hunch.

## Future Work

One idea that is not currently part of Reflex, but could be explored in the future, is the idea of using JSX syntax to describe character goals in a hierarchy:

```tsx
export const GuardPatrol: RC = () => {
  const self = withSelf<Actor>();
  const player = withPlayer();

  return (
    // Goals enabled in order of priority.
    <Prioritized>
      // Fight whenever there are enemies nearby
      <Fight enabled={self.threat.highest} />

      // Make a random remark when within 10 meters of the player
      <Remark enabled={proximity(self, player, 10)} />

      // Otherwise, do our standard patrol route.
      <Sequence loop={true}>
        <Travel waypoint={[10, 0, 10]} />
        <Travel waypoint={[20, 0, 10]} />
        <Travel waypoint={[20, 0, 20]} />
        <Travel waypoint={[10, 0, 20]} />
      </Sequence>
    </Prioritized>
  );
}
```

In this (hypothetical) example, the variables `self`, `player` are reactive variables; similarly, `proximity()` and `self.threat.highest` are reactive expressions. This means that the goal tree will be re-evaluated whenever the value of any of those variables change, causing the character to react to changing circumstances.

However, actually implementing this would require a custom JSX compiler, similar to what Solid.js uses. That's a fair amount of work.

## About the name

The name "Reflex" has a three-fold meaning:

* Reflex is a reactive framework, and a "reflex" is a kind of involuntary reaction.
* The name "reflex" also sounds like "reflects", which is appropriate since Reflex also contains a reflection framework.
* There's a naming pattern whereby large frameworks in the React ecosystem begin with the letters "re" - React, Redux, Recoil, Relay, Remix, etc.

Next: [[High-level Architecture]]
