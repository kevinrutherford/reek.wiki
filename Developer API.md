## Introduction

Reek provides a simple API to help you integrate it into other tools. The main classes used for this will be _Reek::Examiner_ and _Reek::SmellWarning_ (you can use any of Reek's other classes, but their definitions may not always be supported as Reek evolves).

For full details see the API documentation at [rdoc.info](http://www.rubydoc.info/github/troessner/reek)

## Example

Assuming you have a project with a file called test.rb in your lib folder like this:

```Bash
 cat lib/test.rb 
```

```Ruby
class Dummy
  @@class_variable = :whatever
end
```

here's a quick _pry_ session that finds all [[Class Variable]] smells in a project and prints their names:

```Ruby
require 'reek'

dir = Dir['lib/**/*.rb']
warnings = Reek::Examiner.new(dir).all_active_smells

cvs = warnings.select {|warning| warning.smell['class'] == 'ClassVariable'}
cvs.each {|warning| puts warning.smell['variable'] }
```

This would give you the following output:

```
=> [
    [0] #<Reek::SmellWarning:0x00000005f0afc8 @smell={"class"=>"ClassVariable", "subclass"=>"ClassVariable", "message"=>"declares the class variable @@class_variable", "variable"=>"@@class_variable"}, @status={"is_active"=>true}, @location={"context"=>"Dummy", "lines"=>[2], "source"=>"lib/test.rb"}>
]
```
