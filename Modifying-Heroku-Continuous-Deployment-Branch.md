In order to modify the stipulated continuous deployment branch stipulated on Heroku:

1. Change the name/path of the branch in the 'Deployment method' of the 'Deployment' tab
2. Create 'Procfile' (no suffix/extension) 
3. Add `heroku run rake db:migrate` in the newly created Procfile
4. Check Travis build and deployment functioning with merge
