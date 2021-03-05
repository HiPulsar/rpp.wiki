In this tutorial, you'll learn about the rules in r++. Since it is a big topic, it is split into few parts. This part is an introduction.

## About rules
Rules allow us to give the automapper a list of requirements, that the tile needs to meet, in order to be placed. Simply put, it's nothing more than a test. If the test passes, the tile is placed. If not, automapper moves on to the next rule.<br/>
<br/>
Automappers execute all of the rules in the same order they're written. There's no such thing such as skipping a rule or choosing one rule out of many. Everything will be executed no matter what.<br/>
It's really simple and does the job, but unfortunately there is a big drawback to this method, it may lead to many problems and unexpected results. In r++, these are easier to deal with and some are even solved for you. We will look at some examples of such traps in another part.

## Insert
