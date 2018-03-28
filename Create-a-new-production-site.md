**1. Set up**

If you haven't done so already, follow instructions below to download Heroku CLI and setup login

https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up

**2. Prepare Deployment Files**
* Create a new directory and `cd` into it
* `git init`
* `git pull https://github.com/chingu-voyage4/Bears-Team-23.git <branch name>`
* delete ALL `.lock` files from client and root
* `git add .`
* `git commit -m "remove .lock"`

**3. Create App and Deploy to Heroku**
* create the app

`heroku create <app name>`
* set all server side .env variables

`heroku config:set key=val key=val ....`
* test and see all .env variables are successfully created

`heroku config`
* deploy

`git push heroku master`

Let it go through the build process, you should see `Build succeeded!` in the command line log
* Check out the site and make sure it is working fine

