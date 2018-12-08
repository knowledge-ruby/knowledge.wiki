## Create a backup of your configuration

In some cases, you may want to be able to backup your configuration, i.e:

- You want to stop using Knowledge
- You have external services as source in production but want only one file in development to be independent of internet
- You want to switch between multiple sources to only 1 config file

### What's not supported yet

The gem is not able to handle multiple environments backups for the moment. If you want to do so, you'll have to do 1 backup per env.

### How to do it

First, configure Knowledge as usual (see other wiki pages if you need some details).

Once Knowledge is configured, instead of using `gather!` method to get your config set, use `backup!` method passing it the path to the yaml file to create.


```ruby
knowledge = Knowledge::Learner.new

knowledge.use(name: :default)
knowledge.variables = { foo: :bar }

knowledge.backup!(path: '/tmp/config-development.yml')
```