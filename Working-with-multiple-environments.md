## General

Default environment is set to `development`.

## Files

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

## Key/Value

```yml
development:
    key: value
production:
    key: other_value
```

```ruby
variables = {
  development: {
    key: 'value'
  },
  production: {
    key: 'other_value'
  }
}

Knowledge.config.environment = :production

knowledge = Knowledge::Learner.new

knowledge.use(name: :default)
knowledge.variables = variables
knowledge.gather!

Knowledge::Configuration.key # => "other_value"
```