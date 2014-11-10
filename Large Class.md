## Introduction

A _Large Class_ is a class or module that has a large number of instance variables, methods or lines of code _in any one piece of its specification_. (That is, this smell relates to pieces of the class's specification, not to the size of the corresponding instance of _Class_.)

## Current Support in Reek

Currently Large Class reports classes having more than a configurable number of methods or instance variables. The method count includes public, protected and private methods, and excludes methods inherited from superclasses or included modules.

##  Configuration

Reek's Large Class detector supports the [[Basic Smell Options]], plus:

| Option         | Value       | Effect  |
| ---------------|-------------|---------|
| max_methods |  integer | The maximum number of methods allowed in a class before a warning is issued. Defaults to 25. |
| max_instance_variables |  integer | The maximum number of instance variables allowed in a class before a warning is issued. Defaults to 9. |

The _Large Class_ detector is enabled whenever _reek_ is asked to check an instance of _Class_ or _Module_.