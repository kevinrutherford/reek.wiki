The `reek` gem provides a Rake task that runs reek on a set of source files. For example, if you include the following in your Rakefile:

```Ruby
require 'reek/rake/task'

Reek::Rake::Task.new do |t|
  t.fail_on_error = false
end
```

This will create a task that can be run with commands such as:

```Ruby
rake reek                                # checks for smells in all files lib/**/*.rb
rake reek REEK_SRC=just_one_file.rb      # checks a single source file
rake reek REEK_OPTS=-s                   # sorts the report by smell
```

The Rake task can be configured by setting its attributes (see the [rdoc](http://rdoc.info/github/troessner/reek) for details).

See also: [[Reek-Driven-Development]]