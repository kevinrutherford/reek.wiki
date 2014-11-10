h2. Introduction

Boolean Parameter is a special case of [[Control Couple]], where a method parameter is defaulted
to true or false. A Boolean parameter effectively permits a method's caller
to decide which execution path to take.

h2. Example

```Ruby
class Dummy
  def hit_the_switch(switch = true)
    if switch
      puts 'Hitting the switch'
    else
      puts 'Not hitting the switch'
    end
  end
end
```

results in:

```Bash
test.rb -- 3 warnings:
  [1]:Dummy#hit_the_switch has boolean parameter 'switch' (BooleanParameter)
  [2]:Dummy#hit_the_switch is controlled by argument switch (ControlParameter)
```

Note that both smells are reported, BooleanParameter and ControlParameter

h2. Current support in Reek

Currently Reek can only detect a Boolean parameter when it has a
default initializer like in the example above.

h2. Configuration

<i>BooleanParameter</i> supports only the [[Basic Smell Options]].