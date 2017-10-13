
Use this setting in a `.rufo` file. Each configuration is a call with one argument. For example:

```ruby
# .rufo
indent_size 2
spaces_inside_hash_brace :match
```

## :warning: Settings are going away! :warning: 

The settings described below will be removed from future versions of rufo :skull: 

See https://github.com/ruby-formatter/rufo/issues/2 for more context!

## Table of contents

- [align_case_when](#align_case_when)
- [align_chained_calls](#align_chained_calls)
- [double_newline_inside_type](#double_newline_inside_type)
- [indent_size](#indent_size)
- [parens_in_def](#parens_in_def)
- [spaces_around_binary](#spaces_around_binary)
- [spaces_inside_hash_brace](#spaces_inside_hash_brace)
- [trailing_commas](#trailing_commas)
- [visibility_indent](#visibility_indent)

### align_case_when

Align successive case when?

- `false`: (default) don't align case when (preserve existing code)
- `true`: align successive case when

Given this code:

```ruby
case exp
when foo then 2
when barbaz then 3
end
```

With `true`, the formatter will change it to:

```ruby
case exp
when foo    then 2
when barbaz then 3
end
```

With `false` it won't modify it.

### align_chained_calls

Align chained calls to the dot?

- `false`: (default) don't align chained calls to the dot (preserve existing code)
- `true`: align chained calls to the dot

Given this code:

```ruby
foo.bar
   .baz

foo.bar
  .baz
```

With `true`, the formatter will change it to:

```ruby
foo.bar
   .baz

foo.bar
   .baz
```

With `false` it won't modify it.

Note that with `false` it will keep it aligned to the dot if it's already like that.

### double_newline_inside_type

Allow an empty line inside a type declaration?

- `:dynamic`: (default) allow at most one empty newline
- `:no`: no empty newlines inside type declarations

Given this code:

```ruby
class Foo

  CONST = 1

end

class Bar
  CONST = 2
 end
```

With `:no` the formatter will change it to:

```ruby
class Foo
  CONST = 1
end

class Bar
  CONST = 2
end
```

With `:dynamic` it won't modify it.

### indent_size

Sets the indent size. Default: 2

### parens_in_def

Use parentheses in defs?

- `:dynamic`: (default) don't modify existing methods parentheses choice
- `:yes`: always use parentheses (add them if they are not there)

Given this code:

```ruby
def foo x, y
end

def bar(x, y)
end
```

With `:yes` the formatter will change it to:

```ruby
def foo(x, y)
end

def bar(x, y)
end
```

With `:dynamic` it won't modify it.

### spaces_around_binary

How to format spaces around a binary operator?

- `:dynamic`: (default) allow any number of spaces around a binary operator
- `:one`: at most one space around a binary operator

Given this code:

```ruby
1+2
1 +2
1+ 2
1  +  2
```

With `:one` the formatter will change it to:

```ruby
1+2
1 + 2
1+2
1 + 2
```

Note that with `:one` the spaces are kept balanced: if there's no space
before the operator, no space is kept after it. If there's a space
before the operator, a space is added after it.

With `:dynamic` it won't modify it.

### spaces_inside_hash_brace

Allow spaces inside hash braces?

- `:dynamic`: (default) if there's a space, keep it. Otherwise don't add it.
- `:always`: always add a space
- `:never`: never add a space
- `:match`: if there's a leading space, keep it (just one) and match the closing brace with one space before it

With `:always`, hashes will look like this:

```ruby
{ :foo => 1, :bar => 2 }
```

With `:never`, hashes will look like this:

```ruby
{:foo => 1, :bar => 2}
```

With `:match`, hashes will look like any of these:

```ruby
{ :foo => 1, :bar => 2 }
{:foo => 1, :bar => 2}
```

With `:dynamic`, any of the above choices is fine, and any amount of space (or zero) is preserved.

### trailing_commas

Use trailing commas in array and hash literals, and keyword arguments?

- `:dynamic`: (default) if there's a trailing comma, keep it. Otherwise, don't remove it
- `:always`: always put a trailing comma
- `:never`: never put a trailing comma

Given this code:

```ruby
[
  1,
  2
]

[
  1,
  2,
]

{
  foo: 1,
  bar: 2
}

{
  foo: 1,
  bar: 2,
}

foo(
  x: 1,
  y: 2
)

foo(
  x: 1,
  y: 2,
)
```

With `:always`, the formatter will change it to:

```ruby
[
  1,
  2,
]

[
  1,
  2,
]

{
  foo: 1,
  bar: 2,
}

{
  foo: 1,
  bar: 2,
}

foo(
  x: 1,
  y: 2,
)

foo(
  x: 1,
  y: 2,
)
```
With `:never`, the formatter will change it to:

```ruby
[
  1,
  2
]

[
  1,
  2
]

{
  foo: 1,
  bar: 2
}

{
  foo: 1,
  bar: 2
}

foo(
  x: 1,
  y: 2
)

foo(
  x: 1,
  y: 2
)
```

With `:dynamic` it won't modify it.

### visibility_indent

How to indent code after a visibility method (`public`, `protected`, `private`)?

- `:dynamic`: (default) keep the current code's choice according to the first expression that follows
- `:indent`: indent code after the visibility method
- `:align`: align code at the same column as the visibility method

Given this code:

```ruby
class Foo
  private

  def foo
  end

    def bar
    end
end

class Bar
  private

    def foo
    end

  def bar
  end
end
```

With `:dynamic`, the formatter will change it to:

```ruby
class Foo
  private

  def foo
  end

  def bar
  end
end

class Bar
  private

    def foo
    end

    def bar
    end
end
```

Note that the formatter unified the indentation choice according to the first
expression. It makes no sense to keep two choices together inside a same type
declaration.

With `:align`, the formatter will change it to:

```ruby
class Foo
  private

  def foo
  end

  def bar
  end
end

class Bar
  private

  def foo
  end

  def bar
  end
end
```

With `:indent`, the formatter will change it to:

```ruby
class Foo
  private

  def foo
  end

    def bar
    end
end

class Bar
  private

    def foo
    end

    def bar
    end
end
```

**NOTE:** There's another commonly used indentation style which is `:dedent`:

```ruby
class Foo
  def foo
  end

private

  def bar
  end
end
```

Rufo currently doesn't support it, but in the future it might.