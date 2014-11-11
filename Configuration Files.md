The behaviour of `reek`'s code smell detectors can be configured by placing YAML files among your source files. See the relevant wiki page for details of the configuration options for each of the detected [[Code Smells]].

Before examining each source file, `reek` initializes its smell detectors using the default settings. A list of these settings can be found in the file `config/defaults.reek` as installed by the `reek` gem. Reek then overlays this initial configuration by loading up all files called `*.reek` found anywhere on the source file's full path. Configuration files are overlaid in the order of "furthest away" first. 

When a configuration file is overlaid unto another, it overrides values present in both configuration files. If this value is expressed as an array of values, the configuration value takes the form of the new array. This allows to override default values to better customize the behaviour of Reek.

<u>As an example, let's look at one particular smell:</u>

By default configuration FeatureEnvy is enabled.
Now suppose I'd like to disable this smell for whatever reasons I could just add a file called `settings.reek` at the top level with the following content:

```yaml
---
FeatureEnvy:
  enabled: false
```

The filename can be anything as long as it ends in `.reek`, so you could go with `config.reek` or whatever suits you.

(TODO: Make it clearer how configuration files overlay each other by giving understandable examples.)

