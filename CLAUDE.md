# picoruby-on-rails-example

A Rails app that runs on PicoRuby through picoruby-bundler (https://github.com/minishibakobo/picoruby-bundler).

## Rules

- Rails is used as rails/rails publishes it, with zero changes. The `Gemfile` takes it from GitHub at a fixed revision.
- This app takes only the changes an ordinary Rails app makes: configuration, routes, models, controllers, views, migrations and gems in the `Gemfile`.
- When the app behaves differently on PicoRuby than on CRuby, fix the difference in picoruby-bundler, following its CLAUDE.md, not in this app.
- Dependencies come from GitHub or rubygems.org, never from a local path.
