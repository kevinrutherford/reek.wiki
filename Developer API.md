## Introduction

Reek provides a simple API to help you integrate it into other tools. The main classes used for this will be @Reek::Examiner@ and @Reek::SmellWarning@ (you can use any of Reek's other classes, but their definitions may not always be supported as Reek evolves).

For full details see the API documentation at "rdoc.info":http://www.rubydoc.info/github/troessner/reek.

## Example

Here's a quick _pry_ session that finds all [[Class Variable]] smells in a project and prints their names:

```Ruby
require 'reek'

dir = Dir['lib/**/*.rb']
warnings = Reek::Examiner.new(dir).all_active_smells

cvs = warnings.select {|warning| warning.smell['class'] == 'ClassVariable'}
cvs.each {|warning| puts warning.smell['variable'] }
```
