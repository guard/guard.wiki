You can pass a `Guardfile` content or a `Guardfile` location progammatically when calling `Guard.start`. Available options are as follow:

* `:guardfile` - The path to a valid `Guardfile`.
* `:contents`  - A string representing the content of a valid `Guardfile`.

Remember, without any options given, Guard will look for a `Guardfile` in your current directory and if it does not find one, it will look for it in your `$HOME` directory.

`Guard.run_all` can be used to run all Guard plugins. You can pass a scope to it with the `:plugins` / `:plugin` or `:groups` / `:group` options. Run Guard plugins, e.g. from a Rakefile:

```ruby
require 'guard'
require 'guard/commander' # needed because of https://github.com/guard/guard/issues/793

Guard.run_all group: :features

# or with multiple groups
Guard.run_all groups: [:features, :documentation]
```

Specify a custom `Guardfile` path:

```ruby
require 'guard'
require 'guard/commander' # needed because of https://github.com/guard/guard/issues/793

Guard.start(guardfile: '/path/to/Guardfile')
```

Start Guard and with a `Guardfile` as a string:

```ruby
require 'guard'
require 'guard/commander' # needed because of https://github.com/guard/guard/issues/793

guardfile = <<-EOF
  guard 'rspec' do
    watch(%r{^spec/.+_spec\.rb$})
  end
EOF

Guard.start(contents: guardfile)
```