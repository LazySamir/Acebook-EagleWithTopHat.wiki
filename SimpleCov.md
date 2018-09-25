## What is it?
SimpleCov is a code coverage tool. It allows you to see what percentage of your code have tests associated with it. 

## How do I use it? 
In your Gemfile: 
`gem 'simplecov'`

Then in either `spec_helper.rb` or `rails_helper.rb` at the very top:
```
require 'simplecov'
SimpleCov.start 'rails'
```

## Output
Now when you run your tests a coverage folder will be generated in your repo. This will contain a html file that will display your coverage. 
**Make sure to add the `coverage/` folder to `.gitignore`**

## How do I get SimpleCov to display results in the terminal?
This functionality is provided by SimpleCov-Console.
In your Gemfile:
*  `gem 'simplecov-console'` 

Then in the terminal, `bundle install`.

Then in `spec_helper.rb` or `rails_helper.rb`:
```
require 'simplecov-console'
SimpleCov.formatter = SimpleCov::Formatter::Console
```


Final code in 'spec_helper.rb` or `rails_helper.rb` to look like:
```
require 'simplecov'
require 'simplecov-console'
SimpleCov.formatter = SimpleCov::Formatter::Console
SimpleCov.start 'rails'
```