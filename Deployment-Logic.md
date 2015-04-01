# Deployment Logic
**Warning:** this wiki page is not meant for tutorial, but rather a documentation of how deployment process works.

## Work Flow
This repository will consist of two main branches (and many other during development process). These two are **master** and **deploy**. **master** is used for fully merged and up-to-date code of this project. **deploy** is used for auto-deployment to Heroku. Hence, whenever someone pushes to **deploy** branch, it will also update project in Heroku, allowing us to test up-to-date project on cloud interface. The command to deploy (so far) is simply: `git push <remote> deploy`.

One may directly deploy to Heroku with Heroku remote given, but this project is integrated with continuous integration (CI) called Travis CI. Travis CI will run our test scripts (not yet implemented) to show that the deployment to GitHub repository is successful. Also, **deploy** branch will not be fully update to Heroku unless CI has been passed; this is to ensure our clients use application with less bugs. To summarize, when someone pushes to **deploy** branch, it will run Travis CI and test scripts and update the application to Heroku if CI and tests are passed. 

## Heroku Environment
As of now, Heroku is being used as free as well as its add-ons. MongoLab add-on is installed to ensure MongoDB server is running with our Heroku server. Once deployed to Heroku, it will read **Procfile** and execute our application built with Node.js. Make sure **package.json** is well-defined in order to work in Heroku properly. Optionally, **CNAME** file should be able to redirect to our own DNS (not yet implemented).