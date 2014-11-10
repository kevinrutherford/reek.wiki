## Introduction

A class that publishes a getter or setter for an instance variable invites client classes to become too intimate with its inner workings, and in particular with its representation of state.

An example would be:

```Ruby
class Klass
  attr_accessor :dummy
end
```

This would result in the following output when scanned:

```Bash
reek test.rb

test.rb -- 1 warning:
  [2]:Klass declares the attribute dummy (Attribute)
```

## Support in Reek

Right now this smell is disabled by default since it is highly subjective.

When this detector is enabled it raises a warning for every @attr@, @attr_reader@, @attr_writer@ and @attr_accessor@ -- including those that are private.

If you want to enable it you can do so by placing

```yaml
Attribute:
  enabled: true
```

in your reek configuration file.

## Configuration

_Attribute_ supports only the [[Basic Smell Options]].
