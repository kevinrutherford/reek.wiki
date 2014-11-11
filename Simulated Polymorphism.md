## Introduction

Simulated Polymorphism occurs when

* code uses a case statement (especially on a type field);
* or code has several if statements in a row (especially if they're comparing against the same value);
* or code uses instance_of?, kind_of?, is_a?, or === to decide what type it's working with;
* or multiple conditionals in different places test the same value.

Conditional code is hard to read and understand, because the reader must hold more state in his head. When the same value is tested in multiple places throughout an application, any change to the set of possible values will require many methods and classes to change. Tests for the type of an object may indicate that the abstraction represented by that type is not completely defined (or understood).

## Example

Given

```Ruby
class RepeatedConditionals
  attr_accessor :switch

  def repeat_1
    puts "Repeat 1!" if switch
  end

  def repeat_2
    puts "Repeat 2!" if switch
  end

  def repeat_3
    puts "Repeat 3!" if switch
  end
end
```

`reek` would emit the following warning:

```
test.rb -- 4 warnings:
  [5, 9, 13]:RepeatedConditionals tests switch at least 3 times (RepeatedConditional)
```

## Current Support in reek

In the current implementation, Reek checks for multiple conditionals testing the same value throughout a single class and for [[Nil Check]].

## Configuration

`reek`'s `Simulated Polymorphism` detector currently offers the [[Basic Smell Options]], plus:

| Option         | Value       | Effect  |
| ---------------|-------------|---------|
| `max_ifs` |  integer | The maximum number of identical conditional tests permitted before Reek raises a warning. Defaults to 2. |
