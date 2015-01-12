What units are defined?
------------------------
All the units are defined in [turo files](https://github.com/jhugman/turo/tree/master/includes).

The `include` keyword is fairly limited at the moment.

Why the name turo?
------------------
Naming things is hard. In fact, they say it is the second hardest problem in Computer Science.

Turo is named after the great man Alan Turing.

It is also a reminder to me that there is a balance between the approachability and power of a language: if the turo language ever becomes Turing complete, it's probably too complicated.

But this is just like X! How dare you!
--------------------------------------
The project started wanting a language that supported unit calculations, because it was interesting.

The first interfaces was a command-line and flat-file execution.

At the time of building mobile interfaces, we looked at a bunch of other products, and soulver stood out.

Soulver has showed us a glimpse of what we think is the future of calculators. 

We came to exactly the same conclusion coming from a completely different angle.

But quite honestly, we think we can do better. Below the initial interface, the languages that soulver and turo implement are completely different, and different features.

Why didn't you use Y library?
-----------------------------
Three reasons:

 * nothing did what we wanted when we started. Units is something that's tacked on to the end of a lot of things, and not very well fleshed out. Defining units in the language is something very powerful.
 * building a language from scratch gives you exquisite control over analysis tools and UI integration opportunities. Iterating the language, IDE support and context aware keyboards were all explicit design goals.
 * building a language is fun. 