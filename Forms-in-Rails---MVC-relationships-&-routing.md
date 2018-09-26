Example: user sign-up form.  

Feature test says: go to /users/new, fill in form and hit submit. Expect page to have content 'You are now signed up'

Error 1: 'users#create' does not exist. 

Explanation 1: Rails knows where to look for users#create because the current path (/users/new) and Rails inbuilt setup of the form knows where to search.

Fix 1: Need to define a create action (method) in the Users controller.  As per create action in Posts controller, our create method/action assigns info to @user and then 'redirect_to users_url'

Error 2: 'users#index' does not exist

Explanation 2: Again, Rails is looking for index action in Users Controller.  

Fix 2: Create empty index method that, by default, renders the index.html.erb (within App/Views/Users)

