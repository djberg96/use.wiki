## Description

This library allows you to selectively mixin methods from a given module and alias them on the fly if desired.

## Prerequisites

structured_warnings 0.3.0 or later
   
## Installation

gem install use

## Synopsis

```
require 'use'
   
module Foo
  def bar
    puts "hello"
  end

  def baz
    puts "world"
  end
end

module Test
  def bar
    puts "goodbye"
  end

  def blah
    puts "new york"
  end
end

class Zap
  use Foo, :bar
  use Test, :blah
end

z = Zap.new

z.bar  # => "hello"
z.blah # => "new york"
z.baz  # => NoMethodError
   
# Using the new keywords
class MyKlass
  use Foo, :alias => {:bar => :test}
end
   
m = MyKlass.new
m.test # => "hello"
m.bar  # => NoMethodError
```

## Current Thoughts

This library was originally created as a proof of concept to solve the multi-mixin problem, where multiple modules with the same method could create a conflict.

In practice this "problem" never really materialized in the wild, as Ruby programmers quickly learned various techniques and the discipline to avoid such issues. Eventually Ruby also added refinements, which further mitigated the issue.

And so I doubt you will ever actually need this library in practice. But, I have left it out there just in case someone still does find it useful.