# Settings

Use this setting in a `.rufo` file. Each configuration is a call with one argument. For example:

```ruby
# .rufo
indent_size 2
spaces_inside_hash_brace :match
```

## Table of contents

- [align_assignments](#align_assignments)
- [align_case_when](#align_case_when)
- [align_chained_calls](#align_chained_calls)
- [align_comments](#align_comments)
- [align_hash_keys](#align_hash_keys)
- [double_newline_inside_type](#double_newline_inside_type)
- [indent_size](#indent_size)
- [parens_in_def](#parens_in_def)
- [spaces_after_comma](#spaces_after_comma)
- [spaces_after_lambda_arrow](#spaces_after_lambda_arrow)
- [spaces_after_method_name](#spaces_after_method_name)
- [spaces_around_binary](#spaces_around_binary)
- [spaces_around_block_brace](#spaces_around_block_brace)
- [spaces_around_dot](#spaces_around_dot)
- [spaces_around_equal](#spaces_around_equal)
- [spaces_around_hash_arrow](#spaces_around_hash_arrow)
- [spaces_around_unary](#spaces_around_unary)
- [spaces_around_when](#spaces_around_when)
- [spaces_in_commands](#spaces_in_commands)
- [spaces_in_suffix](#spaces_in_suffix)
- [spaces_in_ternary](#spaces_in_ternary)
- [spaces_inside_array_bracket](#spaces_inside_array_bracket)
- [spaces_inside_hash_brace](#spaces_inside_hash_brace)
- [trailing_commas](#trailing_commas)
- [visibility_indent](#visibility_indent)

### align_assignments

Align successive assignments?

- `false`: (default) don't align assignments (preserve existing code)
- `true`: align successive assignments

Given this code:

```ruby
foo = 1
barbaz = 2
```

With `true`, the formatter will change it to:

```ruby
foo    = 1
barbaz = 2
```

With `false` it won't modify it.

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

### align_comments

Align successive comments?

- `false`: (default) don't align comments (preserve existing code)
- `true`: align successive comments

Given this code:

```ruby
foo = 1 # some comment
barbaz = 2 # some other comment
```

With `true`, the formatter will change it to:

```ruby
foo = 1    # some comment
barbaz = 2 # some other comment
```

With `false` it won't modify it.

### align_hash_keys

Align successive hash keys?

- `false`: (default) don't align hash keys (preserve existing code)
- `true`: align successive hash keys

Given this code:

```ruby
{
  foo: 1,
  barbaz: 2,
}

{
  :foo => 1,
  :barbaz => 2,
}

method foo: 1,
       barbaz: 2
```

With `true`, the formatter will change it to:

```ruby
{
  foo:    1,
  barbaz: 2,
}

{
  :foo =>    1,
  :barbaz => 2,
}

method foo:    1,
       barbaz: 2
```

With `false` it won't modify it.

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

### spaces_after_comma

How to format spaces after commas?

- `:dynamic`: (default) allow any number of spaces around block braces
- `:one`: always use one space after a comma

Given this code:

```ruby
foo 1,  2,   3
[1,  2,  3]
```

With `:one` the formatter will change it to:

```ruby
foo 1, 2, 3
[1, 2, 3]
```

With `:dynamic` it won't modify it.

### spaces_after_lambda_arrow

How to format spaces after a lambda arrow?

- `:dynamic`: (default) allow any number of spaces after a lambda arrow
- `:one`: one space after a lambda arrow
- `:no`: no spaces after a lambda arrow

Given this code:

```ruby
->{ 1 }
->  { 2 }
```

With `:one` the formatter will change it to:

```ruby
-> { 1 }
-> { 2 }
```

With `:no` the formatter will change it to:

```ruby
->{ 1 }
->{ 2 }
```

With `:dynamic` it won't modify it.

For spaces inside the braces, the `spaces_around_block_brace` setting is used.

### spaces_after_method_name

How to format spaces after a method name?

- `:dynamic`: (default) allow any number of spaces
- `:no`: no spaces after a method name

Given this code:

```ruby
def plus_one   (x) x + 1 end
def plus_twenty(x) x + 20 end
```

With `:no` the formatter will change it to:

```ruby
def plus_one(x) x + 1 end
def plus_twenty(x) x + 20 end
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

### spaces_around_block_brace

How to format spaces around block braces?

- `:dynamic`: (default) allow any number of spaces around block braces
- `:one`: always use one space around block braces

Given this code:

```ruby
foo{|x|1}
foo {|x|1}
foo { |x|1}
foo { |x| 1}
```

With `:one` the formatter will change it to:

```ruby
foo { |x| 1 }
foo { |x| 1 }
foo { |x| 1 }
foo { |x| 1 }
```

With `:dynamic` it won't modify it.

### spaces_around_dot

How to format spaces around a call dot?

- `:dynamic`: (default) allow any number of spaces around a call dot
- `:no`: no spaces around a call dot

Given this code:

```ruby
foo .  bar
foo :: bar
foo &. bar
```

With `:no` the formatter will change it to:

```ruby
foo.bar
foo::bar
foo&.bar
```

With `:dynamic` it won't modify it.

### spaces_around_equal

How to format spaces around an equal (`=`) sign?

- `:dynamic`: (default) allow any number of spaces (even zero) around the equal sign
- `:one`: always use one space before and after the equal sign

Given this code:

```ruby
a=1
b  =  2
```

With `:one` the formatter will change it to:

```ruby
a = 1
b = 2
```

With `:dynamic` it won't modify it.

If `align_assignments` is `true`, then this setting has no effect and `:one`
will be used when no other assignments are above/below an assignment.

### spaces_around_hash_arrow

How to format spaces around a hash arrow or keyword argument?

- `:dynamic`: (default) allow any number of spaces around hash arrows
- `:one`: always use one space around hash arrows

Given this code:

```ruby
{ 1  =>  2, 3    =>  4 }
{ foo:  1,  bar:  2 }
```

With `:one` the formatter will change it to:

```ruby
{ 1 => 2, 3 => 4 }
{ foo: 1, bar: 2}
```

With `:dynamic` it won't modify it.

If `align_hash_keys` is `true`, then this setting has no effect and `:one`
will be used when no other hash keys are above/below.

### spaces_around_unary

How to format spaces around a unary operator?

- `:dynamic`: (default) allow any number of spaces around a unary operator
- `:no`: no spaces around a unary operator

Given this code:

```ruby
+1
-  2
! x
```

With `:no` the formatter will change it to:

```ruby
+1
-2
!x
```

With `:dynamic` it won't modify it.

### spaces_around_when

How to format spaces around a case when and then?

- `:dynamic`: (default) allow any number of spaces around a case when and then
- `:one`: always use one space around a case when and then

Given this code:

```ruby
case foo
when   1  then 2
end
```

With `:one` the formatter will change it to:

```ruby
case foo
when 1 then 2
end
```

With `:dynamic` it won't modify it.

If `align_case_when` is `true`, then this setting has no effect and `:one`
will be used when no other case when are above/below.

### spaces_in_commands

How to format spaces after command names (a command is a call without parentheses)?

- `:dynamic`: (default) allow any number of spaces after a command name
- `:one`: always use one space after a command name

Given this code:

```ruby
include Foo
extend  Bar
```

With `:one` the formatter will change it to:

```ruby
include Foo
extend Bar
```

With `:dynamic` it won't modify it.

### spaces_in_suffix

How to format spaces around a suffix `if`, `unless`, etc?

- `:dynamic`: (default) allow any number of spaces (even zero) around `if`
- `:one`: always use one space before and after `if`

Given this code:

```ruby
a  if  b
```

With `:one` the formatter will change it to:

```ruby
a if b
```

With `:dynamic` it won't modify it.

### spaces_in_ternary

How to format spaces around a ternary (`cond ? then : else`) operator?

- `:dynamic`: (default) allow any number of spaces (even zero) around `?` and `:`
- `:one`: always use one space before and after `?` and `:`

Given this code:

```ruby
a?b:c
a  ?  b  :  c
```

With `:one` the formatter will change it to:

```ruby
a ? b : c
a ? b : c
```

With `:dynamic` it won't modify it.

### spaces_inside_array_bracket

Allow spaces inside array brackets?

- `:dynamic`: (default) if there's a space, keep it. Otherwise don't add it.
- `:always`: always add a space
- `:never`: never add a space
- `:match`: if there's a leading space, keep it (just one) and match the closing bracket with one space before it

With `:always`, arrays will look like this:

```ruby
[ 1, 2 ]
```

With `:never`, arrays will look like this:

```ruby
[1, 2]
```

With `:match`, arrays will look like any of these:

```ruby
[ 1, 2 ]
[1, 2]
```

With `:dynamic`, any of the above choices is fine.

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

## spaces_in_inline_expressions

How to format spaces in inline expressions?

- `:dynamic`: (default) allow any number of spaces
- `:one`: one space in inline expressions

Given this code:

```ruby
begin  1  end

def foo(x)  2  end
```

With `:one` the formatter will change it to:

```ruby
begin 1 end

def foo(x) 2 end
```

With `:dynamic` it won't modify it.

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

