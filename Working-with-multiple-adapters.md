```ruby
# Get your learner instance
knowledge = Knowledge::Learner.new

# Use default key/value adapter
knowledge.use(name: :default)

# Use default env adapter
knowledge.use(name: :environment)

# Set variables for each adapter
knowledge.variables = {
  default: { foo: :bar },
  environment: { application_token: 'RUBY_APPLICATION_TOKEN' }
}

knowledge.gather!

Knowledge::Configuration.foo # => "bar"
Knowledge::Configuration.application_token # => Value present in ENV['RUBY_APPLICATION_TOKEN']
```