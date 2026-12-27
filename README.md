# picoruby-on-rails-example

A Rails app, made with `rails new` and a scaffold, that runs on [PicoRuby](https://github.com/picoruby/picoruby) with the gems of CRuby. [picoruby-bundler](https://github.com/minishibakobo/picoruby-bundler) does the work.

Rails is the main branch at the revision in the `Gemfile`, with Active Record on SQLite, Hotwire, Solid Queue, Solid Cache and Solid Cable. CRuby is 4.1.0, as in `.ruby-version`.

The gems with C extensions, such as nokogiri, have no compiled files for CRuby 4.1 yet, so the first `bundle install` compiles them. It needs a C compiler, make, patch and xz.

## Run it with PicoRuby as its Ruby

In this directory, on CRuby:

```bash
bundle install
bundle picoruby install "$(rbenv root)/versions/picoruby-4.1.0-gems"
```

Then everything runs on PicoRuby:

```bash
export RBENV_VERSION=picoruby-4.1.0-gems
bundle install
bin/rails db:prepare
bin/rails server
```

Open http://localhost:3000/posts. `bin/rails test` runs the tests. `unset RBENV_VERSION` goes back to CRuby. `rbenv local` would change `.ruby-version`, which the CI and the Dockerfile's Ruby follow.

## Run only the server on PicoRuby

```bash
bundle install
bundle picoruby build
bin/rails db:prepare
bin/rails server
```

`bin/rails server` starts itself on PicoRuby. The other commands run on CRuby.

## What does not run on PicoRuby

RuboCop, the debug gem, and what else [Known limitations](https://github.com/minishibakobo/picoruby-bundler#known-limitations) lists.

## Check it

```bash
script/picoruby_check
```

This follows both ways above in a copy of the app below `tmp`, runs the tests on PicoRuby, and compares each page of creating, showing, updating and deleting a post with what CRuby answers. It takes a few minutes the first time and about one after that. `bin/ci` runs it after the checks on CRuby. The CI on GitHub runs on CRuby only.
