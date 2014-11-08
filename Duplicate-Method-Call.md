Duplicate Method Call is a special case of [[Duplication]].

## Current support in Reek

Reek's Duplicate Method Call detector checks for repeated identical method calls within any one method definition. This is intended to complement the checks performed by tools such as [Flay](http://ruby.sadi.st/Flay.html) and [Simian](http://www.redhillconsulting.com.au/products/simian/).

## Example

Here's a very much simplified and contrived example. The following method will report a warning:

<pre>
def double_thing()
  @other.thing + @other.thing
end
</pre>

One quick approach to silence Reek would be to refactor the code thus:

<pre>
def double_thing()
  thing = @other.thing
  thing + thing
end
</pre>

A slightly different approach would be to replace all calls of `double_thing` by calls to `@other.double_thing`:

<pre>
class Other
  def double_thing()
    thing + thing
  end
end
</pre>

The approach you take will depend on balancing other factors in your code.

## Configuration

Reek's Duplication detector currently offers the [[Basic Smell Options]], plus:

Option | Value | Effect
-------|-------|-------
`max_calls` |  integer | The maximum number of duplicate calls allowed within a method. Defaults to 1.
