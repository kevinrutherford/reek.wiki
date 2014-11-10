## Introduction

In general, a Data Clump occurs when the same two or three items frequently appear together in classes and parameter lists, or when a group of instance variable names start or end with similar substrings.

The recurrence of the items often means there is duplicate code spread around to handle them. There may be an abstraction missing from the code, making the system harder to understand.

## Current Support in Reek

Currently Reek looks for a group of two or more parameters with the same names that are expected by three or more methods of a class.

## Example

```Ruby
class Dummy
  def x(y1,y2); end
  def y(y1,y2); end
  def z(y1,y2); end
end
```

This would give the following reek warning:

```
test.rb -- 1 warning:
  [2, 3, 4]:Dummy takes parameters [y1, y2] to 3 methods (DataClump)
```

Fixing this depends on your exact requirements and is out of the scope of this document. (TODO: At least link to a helpful article).

## Configuration

Reek's Data Clump detector currently offers the [[Basic Smell Options]], plus:

| Option         | Value       | Effect  |
| ---------------|-------------|---------|
| max_copies     | integer | The maximum number of methods that are permitted to take the same group of parameters. Defaults to 2 |
| min_clump_size | integer | The smallest number of parameters that can be reported as a clump. Defaults to 2 |

