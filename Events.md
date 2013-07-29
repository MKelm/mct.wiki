This page is about events.

The event handler function will use a fixed interval for each time unit and make the randomness by using the activation types / queue.

## Preconditions

Examples:
- time
- location
- point value(s)
- other object.value conditions
- another event / event result

## Activation

Functions:
- fixed, in relation to preconditions
- randomly
  - from a large list of events without preconditions
- semi-randomly
  - randomly from a large list of events, with a fixed precondition, e.g. a year/quarter
  - or one event with a random precondition value, like a random year/quarter in the year 10-50

All activation functions can be combined with a probabilty function.

Note: The selected list of events for a random selection is a precondition which is a condition for a semi-random function, because the selection does not use all events randomly. But the game should seperate different event types in lists. The article ignores the little inaccuracy, to distinguish between random / semi-random events.

### Activation count and limit

All events have an activation count and you can define a limit for activation.
E.g. a one time event has a limit=1.

Event preconditions can be added for one or more activation counts. If a precondition definition for a certain count value is missing, the last set of preconditions in relation to the current activation count will be used.

### Activation time

If an event contains a time precondition it will be used as activation time. Otherwise the current time will be used to log the activation time of the event.

If the event has a activation limit greater than 1 a optional timeToIgnore value can be used to calculate the new activation time. If the event has a time precondition the timeToIgnore will be used as minimum time here, if possible.

## Probability

A probability function can use one or more dices like the [20d](http://en.wikipedia.org/wiki/Twenty-sided_polyhedral_die#Non-cubic) to dice the probability.
[Here](http://upload.wikimedia.org/wikipedia/commons/6/6a/Wahrscheinlichkeit_W6.png) is the diagram of the probability for one to five 6d dices.
You can define one or more fixed target values or a range of target values a probability function.

## Queue

All events need a specified queue table. That is e.g. useful for one semi-random event which will be calculated for the year 25 in the year 10 (range year 10-50). The event will get the activation time for year 25. All activated, logged events can be used in display functions for "event log views".

Additionally the activation count needs to be stored in the queue. If the event has a limit of 1 and has an activation count of 1 and is done, it will be ignored in event functions.

Otherwise if the limit is higher than 1 in this case, an activation time reset will be performed, to put it back to the top position of the queue.

## Story elements

Story elements should be combined with an event, to make them available in game.
All aspects of an event are well designed to use them with a story element.

### Example: Semi-random story element event with probability
"The President of the Hubakas made a holiday trip with you and you got some nice impressions of the Bakalands."

This story element can be one of 500 (list) elements for the planet Urks. The fixed precondition is planet=urks. And the selection method was randomly. 

Aditionally a probability function will be used (20d, 1 dice, 1 roll) with the target values 8,10,12.
You can try to get the target values by yourself [here](http://www.roll-dice-online.com) :)

### Example: Semi-random story element event with effect

"A big hardware / telephone software on planet Urks made a deal with the President of the Hubakas to make research in this field more attractive.  
Effect: - 20% Research costs"

This story element can be one of 500 (list) elements for the planet Urks. The preconditions is planet=urks. And the selection method was randomly.

Addtionally the event has an effect on the research costs for hardware / telephone.

## Effects

All types of events can have effects on different game elements, like:
- research costs
- production costs
- stability values
- though control related values

You can combine more than one event effect to a mix of effects.  
Additionally all effects can have a maximal effect time / run time.

### Actions

Effects can be realized by using:
- action definitions (using an action dispatcher)

Note: It works like, you can define files for custom actions and give them a handle in a special definition file and a special handle for each action (function), after that you can set an event effect definition with the action set handle and the action handle and further parameters.

## Decisions

Events can be combined with decisions. Each decision can have another effect or a mix of effects.

## Objectives

All types of events can be linked to one or more objectives. If you know the term "quest", it's the same.
Additionally one or more objectives can be linked to a single event decision.

Objectives can have a time limit.

## Results

An event can be a precondition for other events. If the event contains decisions and/or objectives the event will create a result value. The result value can be an additional precondition for one or more next events and for one effect or a mix of effects.

### Example: Event with objectives and decisions

An event has 4 objectives: 2 main objectives and 1 sub objective related to each decision option.  
The result value of each objective can be combined with a logical bit operator, to get result values for each combination of succeeded objectives.

Result value preconditions for next events:
- 1 & 2 & 4 = result value for objective 1, 2 (event) and 4 (2nd decision) -> next event A / effect mix A
- 1 & 2 & 3 = result value for objective 1, 2 (event) and 3 (1st decision) -> next event B / effect mix B

## Lists

Event lists should be located in JSON definition files. They can have a global activation / precondition definition if they should be semi-randomly activated. A pool without a global precondition definition contains random events.

Alternatively all events in a list can have custom activation / precondition definitions, to make them more unique. Of course a mix of a global activation / precondition definition and is possible, but if both definition locations have one or more same types of definition statements, the event related statements will overwrite the global statements.

Lists allows to use a general event list in scenario / sandbox mode and to extend it by using different references to further event list definition files. Global preconditions for sub-event lists are useful e.g. to extend the general event list with an event list for a specific planet, if it gets available in game.