##Deploying Sever on Heroku

Current server: http://platefulserver.herokuapp.com/

####Creating the Server on Heroku
1. Make sure all needed npm packages are in dependencies in the package.json file (heroku does not install devDependencies.
1. Add a Procfile, which will tell heroku how to start your server: web: node server/app.js
1. Create a heroku app: `heroku create`
1. Push the app to heroku: `git push heroku master`

####Updating the Heroku Server:
1. Make sure you have heroku added as a remote: `git remote add heroku git@heroku.com:platefulserver.git`
1. Push all final revisions to Plateful:master
1. Pull changes into your local branch: `git pull --rebase upstream master`
1. Push changes to heroku: `git push heroku master`