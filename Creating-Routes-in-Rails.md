UNDER CONSTRUCTION

***


This will cover the creation of controllers, routes, models and views. 

Using 'User' as an example. 

## How do I create a controller? 

In the terminal: 
`rails generate controller Users` <-- **NB:** A controller **must** be plural. 

As well as creating the User controller, it will also create all relevant files:
* view folder
* spec for controller
* app/helpers/user_helper.rb
* spec/helpers/user_helper_spec.rb
* Stylesheets and JS files

In the terminal: 
`rails generate controller Users index`

This will make the additional changes:
* create a user/index route in routes.rb
* create a view erb file to user/views

## How do I create a model? 

In the terminal:
`rails generate model User` <-- **NB:** A model must be the singular of the controller.

This will create a file in `app/models/` and relevant spec file. 

## How do I create a route that corresponds to this controller/model combo?
In `config/routes.rb` you can define your route, like so:

```
get 'users/new' => 'user#new'
```

Everything after the `=>` refers to the controller and the action (method) defined on that controller. So in the above example the url path `users/new` is pointing to the action `new` on the controller `Users`.

Actions on a controller will **always** render a view. E.G users#new will look for the new.html.erb file in `app/views/users/`