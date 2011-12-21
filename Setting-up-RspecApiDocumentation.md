## Installation

Add RspecApiDocumentation to your Gemfile

        gem 'rspec_api_documentation', :git => "git://github.com/zipmark/rspec_api_documentation.git"

Bundle it!

        $ bundle


## Configuration

By default RspecApiDocumentation will save generated documents into `docs`. The outputted format is HTML. You can edit `spec/spec_helper.rb` to change configuration options. The README contains more information about configuration options.

## Writing specs

RspecApiDocumentation looks for documentation in `spec/acceptance`. It will run anything underneath this directory with the suffix `_spec`.

See the example app for how to use the DSL.

## Generate Documentation

In order to generate documentation run the following command:

        $ rake docs:generate