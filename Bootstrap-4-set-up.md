
Set up gemfile:
`gem 'bootstrap' gem 'jquery-rails'`

- Rename app/assets/stylesheets/application.css to application.scss.
- Open the file and remove all the *= require, and *= require_tree statements.
- Use the syntax @import to import Sass files and include @import ‘bootstrap’; then save and exit.

Open app/assets/javascripts/application.js and include:

`
//= require jquery3
//= require popper
//= require bootstrap
//= require_tree .
`