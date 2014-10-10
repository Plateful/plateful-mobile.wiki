The plateful mobile site is deployed from a separate repository:<br>
https://github.com/Plateful/plateful-client

The mobile site is deployed on heroku:<br>
http://platefulclient.herokuapp.com/

###Accessing Plateful-Client
1. Create a new folder on your local computer
1. Clone the `plateful-client` repo and add a remote:
```
git clone https://github.com/Plateful/plateful-client.git
git remote add upstream https://github.com/Plateful/plateful-client.git`
```

###Deploying to Plateful-Client
1. Push final revisions to `plateful-mobile` master
1. Pull current `plateful-mobile` master branch: `git pull --rebase upstream master`
1. Run `gulp build` to compile the `www` file directory locally
1. Navigate to your local `plateful-client` directory as created above
1. Replace the `www` directory with the newly compiled `www` directory
1. Add the commit the updated `www` directory: `git commit -a -m "Deploy client version 0.1"
1. Push the changes to `plateful-client` master: `git push upstream master`
1. Push the changes to heroku: `git push heroku master`

_Pushing to heroku automatically runs npm install and executes the Procfile which starts the static server: `node staticServer.js`._