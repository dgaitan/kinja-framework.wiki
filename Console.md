# The Kinja Console

## Menu
* Introduction
* Usage

## Introduction

The kinja console has a collection of commands that help us to get code snippets ready to start adding our code. The kinja console was built using the Symfony Console Component, so if you are not familiar with the console you can try giving a look into it by running in your plugin root:

```bash
php console
```

And you should see something like:

```bash
Console Tool

Usage:
  command [options] [arguments]

Options:
  -h, --help            Display help for the given command. When no command is given display help for the list command
  -q, --quiet           Do not output any message
  -V, --version         Display this application version
      --ansi|--no-ansi  Force (or disable --no-ansi) ANSI output
  -n, --no-interaction  Do not ask any interactive question
  -v|vv|vvv, --verbose  Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

Available commands:
  hello         First Basic Command
  help          Display help for a command
  list          List commands
 make
  make:action   Generate an action for a Feature
  make:feature  Generate A Base Feature Command
  make:filter   Generate a filter for a Feature
  make:model    Generate a model for a Feature. Ie: php console make:model MyPostType --feature=MyFeature --slug=my-post-type --plural=My Post Type --singular=My Post Type --permalink=my-permalink --description=Example Post Type
```

## Usage