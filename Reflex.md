# Reflex Overview

**Reflex** is a framework for creating reactive behaviors for interactive environments and autonomous agents in virtual worlds. It is inspired by a number of popular packages in the React ecosystem: React hooks, MobX, Zustand, Recoil, React-Query and others.

Unlike these other packages, however, Reflex isn't intended to be used for generating HTML web pages. Instead, its purpose is to drive behavior of interactive elements within an interactive 3D virtual world, particularly the kind of world used in VR applications and games. Reflex isn't responsible for rendering or visualization - rather, it manages the "game logic": the state of the game world and how that state evolves over time. Reflex is particularly useful for implementing story-driven experiences, that is, experiences where the sequence of events is driven by one or more story arcs; however, it can also be used for other kinds of interactive experiences as well.

A typical game engine uses an "event-based" model of behavior: a game designer or programmer writes code, often in a scripting language, which subscribes to various event sources within the game engine, and then unsubscribes to those events when the code goes out of scope. This approach is fairly simple at first, but has a number of disadvantages that get worse as the scale and complexity of the game increases. For one thing, combining the results of multiple event sources requires keeping a lot of state variables around. Also, having to ensure that every subscription to an event source is paired with a corresponding unsubscription means opportunities for bugs and memory leaks.

Reflex is based around the idea of *formulas*, which function much like the formulas in a spreadsheet. When a formula in, say, cell A1 references the cells A2 and A3, there's no need to manually subscribe to those cells - the spreadsheet engine simply knows that when the value of A2 or A3 changes, then A1 needs to be recalculated. In fact, the spreadsheet engine can automatically determine the minimal amount of work needed to keep the whole spreadsheet up to date.

Of course, data sources in a game world are not arranged in rows and columns like a spreadsheet, but rather form a graph of dependencies.  Formulas within the Reflex framework can depend on a broad selection of possible data sources, including user input, actor state, combat, stories and quests, and so on.

One way to visualize this is to think of the entire game world, and everything in it, as a kind of mathematical equation. This equation is made up of constants (the data provided by the game author), variables (the inputs from the user and the mutable state of the world) and are bound together by operators and functions, which are also part of the game design. The output of this equation is what drives the animation and state of 3D objects presented to the player.

This approach matches closely with our intuitive notions of cause and effect logic - that is, we tend to naturally think in terms of states rather than events:

* *Am I hungry?*
* *Does this faction hate me?*
* *How much gold do I have?*
