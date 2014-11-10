## Introduction

Control coupling occurs when a method or block checks the value of a parameter in order to decide which execution path to take. The offending parameter is often called a "Control Couple".

Control Coupling is a kind of duplication, because the calling method already knows which path should be taken.

Control Coupling reduces the code's flexibility by creating a dependency between the caller and callee: any change to the possible values of the controlling parameter must be reflected on both sides of the call. A Control Couple also reveals a loss of simplicity: the called method probably has more than one responsibility, because it includes at least two different code paths.

## Current Support in Reek

Currently Reek warns about control coupling when:
* ControlParameter - a method parameter or block parameter is the tested value in a conditional statement (as in the example below); or
* BooleanParameter - a method parameter is defaulted to @true@ or @false@.

## Example

A simple example would be the "quoted" parameter in the following method:

```Ruby
def write(quoted)
  if quoted
    write_quoted @value
  else
    write_unquoted @value
  end
end
```

Fixing those problems is out of the scope of this document but an easy solution could be to remove the "write" method alltogether and to move the calls to "write_quoted" / "write_unquoted" in the initial caller of "write".

To stop Reek reporting this smell, you might create a configuration file containing this:

```yaml
---
ControlCouple: 
  exclude:
  - write</code></pre>
```

## Configuration

Control Couple supports only the [[Basic Smell Options]].