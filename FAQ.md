What units are defined?
------------------------
All initial units are defined in [turo files](https://github.com/jhugman/turo-docs/blob/master/base-lib).

You can make your own, too. The [example files](https://github.com/jhugman/turo-docs/blob/master/examples) and [language primer](https://github.com/jhugman/turo-docs/wiki/Language%20introduction) will help here.

The `include` keyword is fairly limited at the moment: you can only include initial units.

Why the name turo?
------------------
Naming things is hard. So hard, in fact, it is the second hardest problem in Computer Science.

Turo is named after the great man Alan Turing.

It is also a reminder to me that there is a balance between the approachability and power of a language: if the turo language ever becomes Turing complete, it's probably too complicated.

But this is just like X! How dare you!
--------------------------------------
The project started as a want for a language that supported unit calculations, because it was interesting.

The first interfaces was a command-line and flat-file execution. REPL support gave way to context aware keyboards. Building out the mobile app meant building a mini IDE for a small subset of the language.

Unbeknownst to us, Soulver was already showing users a glimpse of what we think is the Future of Calculators.

Turo and Soulver both have the same Calculator Language and simplified IDE model.

If we appear to imitate Soulver, then Soulver should take that as a big compliment.

However, below the initial interface, the languages that Turo and Soulver implement are very different, and the two apps have different features.


Why didn't you use Y Math engine?
---------------------------------
Three reasons:

 * nothing did what we wanted when we started. Units is something that's tacked on to the end of a lot of things, and not very well fleshed out. Defining units in the language is something very powerful.
 * building a language from scratch gives you exquisite control over analysis tools and UI integration opportunities. Iterating the language, IDE support and context aware keyboards were all explicit design goals.
 * building a language is fun. Building IDE support is fun. 