**1. Set up**

If you haven't done so already, follow instructions below to download Heroku CLI and setup login

https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up

**2. Prepare Deployment Files**
1.  Create a new directory and `cd` into it
2. `git init`
3. `git pull https://github.com/chingu-voyage4/Bears-Team-23.git <branch name>`
4. delete ALL `.lock` files from client and root
5. `git add .`
6. `git commit -m "remove .lock"`

**3. Create App and Deploy to Heroku**
1. create the app-
`heroku create <app name>`
2. set all (server & client) .env variables-
`heroku config:set <key=val> <key=val> ....`
3. test and see all .env variables are successfully created-
`heroku config`
4. deploy-
`git push heroku master`
5. Let it go through the build process, you should see `Build succeeded!` in the command line log
6. Check out the site and make sure it is working fine

