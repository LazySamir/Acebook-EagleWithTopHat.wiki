Aim: return JSON files from e.g. /posts with JSON info for existing posts

Application modifications.  

Link: https://guides.rubyonrails.org/api_app.html

Step 1. /controllers/application  >  From: ApplicationController::Base To: ApplicationController:API
S1 Info.  All other Controllers standardly inherit from ApplicationController::API.   Default of Rack::SendFile 

Step 2. /config/application  > Add: config.api_only = true
S2 Info.  By default, config.debug_exception_response_format is set to :api, when config.api_only is set to true.

Step 3.  gem 'rack-cors'

Update middleware with bundle & check with: rails middleware. 

Step 4. /post_controller  > Below: @posts = Post.all . Add: render json: @posts


Tested with Postman