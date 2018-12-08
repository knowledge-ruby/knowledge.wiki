# Knowledge

Knowledge allows you to manage your project's configuration.
You can use Knowledge::Configuration as your project's config or use your own setter to chose how and where you want to set config vars.

## Basic Examples

### Using defaults

```ruby
knowledge = Knowledge::Learner.new

knowledge.use(name: :default)
knowledge.variables = { key: :value }
knowledge.gather!

Knowledge::Configuration.key # => "value"
```

### Using a config file

```yml
key: value
```

```ruby
knowledge = Knowledge::Learner.new

knowledge.use(name: :file)
knowledge.variables = 'path/to/file.yml'
knowledge.gather!

Knowledge::Configuration.key # => "value"
```

### Using a config file with different envs

```yml
development:
    key: value
production:
    key: other_value
```

```ruby
Knowledge.config.environment = :production

knowledge = Knowledge::Learner.new

knowledge.use(name: :file)
knowledge.variables = 'path/to/file.yml'
knowledge.gather!

Knowledge::Configuration.key # => "other_value"
```

### Setting a variable manually

```ruby
knowledge.setter.set(name: :foo, value: 42)

Knowledge::Configuration.foo # => 42
```