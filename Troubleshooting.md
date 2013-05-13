# Troubleshooting

## [Debugging your rvm load path](https://github.com/troessner/reek/issues/152)

Here are some thoughts on how to debug this problem.
This is tested on OS X Mountain Lion, but is all pretty generic stuff.

After running `gem install reek` you should be able to call `which reek` and get the location of the reek executable.  e.g.

    $HOME/.rvm/gems/ruby-2.0.0-p0@global/bin/reek

The reek executable (above) must be in your load path.
If `which reek` doesn't return anything, then your load path isn't set up properly.
(For the curious, the file it returns essentially runs
`require 'rubygems'; version = '>= 0'; gem 'reek', version; load Gem.bin_path('reek', 'reek', version)`)

You can check your Gem home and paths by running `env | grep GEM` which will return something like

    GEM_HOME=$HOME/.rvm/gems/ruby-2.0.0-p0@exampleapp
    GEM_PATH=$HOME/.rvm/gems/ruby-2.0.0-p0@exampleapp:$HOME/.rvm/gems/ruby-2.0.0-p0@global

Since you are using rvm, it is possible you are installing reek in one gemset and it is not available in another.
(It can be a good practice to install gems you want to use globally in the `global` gemset.)

Some more environmental variables you can check,

    env | grep RUBY
    MY_RUBY_HOME=$HOME/.rvm/rubies/ruby-2.0.0-p0

    env | grep PATH
    PATH=$HOME/.rvm/gems/ruby-2.0.0-p0@exampleapp/bin:$HOME/.rvm/gems/ruby-2.0.0-p0@global/bin:$HOME/.rvm/rubies/ruby-2.0.0-p0/bin:$HOME/.rvm/bin:$HOME/.rvm/bin:/usr/bin:/usr/local/bin:/usr/local/sbin:$HOME/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/opt/X11/bin:

In your $HOME/.bash_profile you should have something like

    export PATH=/usr/bin:/usr/local/bin:/usr/local/sbin:$HOME/bin:$PATH
    [[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm"  # This loads RVM into a shell session.

In your app folder, you may have a `.rvmrc` that contains the line like `environment_id="ruby-2.0.0-p0@exampleapp"`
such that when you cd into it, it changes me to that gemset and all your expected gems are there. This can also be accomplished
with a `.ruby-version` file containing ruby-2.0.0-p0 and a `.ruby-gemset` file containing exampleapp

You may also have settings in $HOME/.rvmrc that you should take a look at, as they are global configurations. e.g.

    export rvm_path="$HOME/.rvm"
    rvm_gemset_create_on_use_flag=1