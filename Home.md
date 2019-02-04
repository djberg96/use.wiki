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