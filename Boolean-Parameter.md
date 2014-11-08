Boolean Parameter is a special case of [[Control Couple]], where a method parameter is defaulted
to true or false. A Boolean parameter effectively permits a method's caller
to decide which execution path to take.

## Current support in Reek

Currently Reek can only detect a Boolean parameter when it has a
default initializer.

## Configuration

Reek's Boolean Parameter detector currently offers the [[Basic Smell Options]].