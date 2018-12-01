## Creating your adapter

Your helper needs to have a constructor which accepts `setter:` and `variables:` as keyword arguments and `params:` as optional keyword arguments.

It also needs a run method which is in charge of processing the variables.

You'll find 2 implementations below which work exactly the same way.

### From scratch

```ruby
#
# === Description ===
#
# Custom Knowledge adapter.
# It's used to log data before setting config vars
#
# === Usage ===
#
# @example:
#   adapter = MyCustomAdapter.new(setter: knowledge_setter, variables: variables)
#
#   adapter.run
#
# === Variables ===
#
# @attr_reader [Class] @setter
# @attr_reader [Hash] @variables
# @attr_reader [Hash | nil] @params
#
class MyCustomAdapter
  # == Attributes ======================================================================================================
  attr_reader :setter, :variables, :params

  # == Constructor =====================================================================================================
  #
  # @option [Hash] :variables
  # @option [Class] :setter
  # @option [Hash] :params
  #
  def initialize(variables:, setter:, params: nil)
    @params = params
    @setter = setter
    @variables = variables
  end

  # == Instance Methods ================================================================================================
  #
  # === Description ===
  #
  # Runs through the variables and pass it to the setter in the good way
  #
  def run
    variables.each do |name, value|
      puts '-' * 20
      puts "[MyCustomAdapter#run] Trying to set variable #{name} with value #{value}"
      puts '-' * 20

      setter.set(name: name, value: value)
    end
  end
end
```

### Inheriting from knowledge's base adapter (recommanded)

```ruby
#
# === Description ===
#
# Custom Knowledge adapter.
# It's used to log data before setting config vars
#
# === Usage ===
#
# @example:
#   adapter = MyCustomAdapter.new(setter: knowledge_setter, variables: variables)
#
#   adapter.run
#
# === Variables ===
#
# @attr_reader [Class] @setter
# @attr_reader [Hash] @variables
# @attr_reader [Hash | nil] @params
#
class MyCustomAdapter < Knowledge::Adapters::Base
  # == Instance Methods ================================================================================================
  #
  # === Description ===
  #
  # Runs through the variables and pass it to the setter in the good way
  #
  def run
    variables.each do |name, value|
      puts '-' * 20
      puts "[MyCustomAdapter#run] Trying to set variable #{name} with value #{value}"
      puts '-' * 20

      setter.set(name: name, value: value)
    end
  end
end
```


## Registering / Enabling your adapter

See adapters section for more details