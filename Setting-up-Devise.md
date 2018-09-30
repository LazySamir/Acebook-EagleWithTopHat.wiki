### Devise prerequisites

1. Define default url options in config/environments. e.g. 
`config.action_mailer.default_url_options = { host: 'localhost', port: 3000 } `

2. Define root_url in config/routes.rb. e.g. `root to: "home#index"`

3. Set up flash messages in app/views/layouts/application.html.erb. e.g.
`<p class="notice"><%= notice %></p> <p class="alert"><%= alert %></p>`

### How to set up devise

- `rails generate devise:install`

- optional - copy all devise views for customisation
`rails g devise:views` 

- configure all devise options from Initializer.

- `rails generate devise MODEL`

- optional - see all flash messages in config/locales/devise.en.yml