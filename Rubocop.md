## What is it? 
Rubocop is a code analyser and code formatter. It will alert you of any lines of code or methods that are too long, unused variables etc. 
[Rubocop](https://github.com/rubocop-hq/rubocop)

## How do I install it? 
In your Gemfile:
`gem 'rubocop'`

Then in your terminal: `bundle`

## How do I use it? 
Navigate to your project folder and enter `rubocop` in your terminal. 

## How do I configure it? 
Configuration takes place in the `.rubocop.yml` file. 
For Acebook we have used Scaffolint for the configuration: https://github.com/makersacademy/scaffolint
Simply copy the `.rubocop.yml` file into the root of your project folder and then run `bundle` to use. 
