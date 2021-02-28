## Setup
 * Get a free account on [Heroku](https://signup.heroku.com/)
 * Start a new app in your [dashboard](https://dashboard.heroku.com/apps)
 * Select GitHub as `Deployment method`
 * Connect to your repo
 * Enable `Automatic deploys` or deploy a branch manually

### Set Env Vars
 * Select the `Settings` Tab
 * Click `Reveal Config Vars`
 * Add your Env vars
 * You can consume them in the app via `process.env.<YOUR_CUSTOM_KEY>`

## Issues

### Hosting on Heroku

 * Make sure to provide the host `0.0.0.0` to uWebSockets.js.
 * You can view the Heroku environment variables like PORT via `heroku run printenv`
 * You can access the Heroku environment variables like PORT via `process.env.PORT`
 * Keep in mind that the websocket connections do a timeout after 55sec [More Infos](https://devcenter.heroku.com/articles/http-routing#timeouts)
 * Here are the general limitations of Heroku: [limits](https://devcenter.heroku.com/articles/limits)

### Building on Heroku

 * the `build` script is automatically called. In addition you can also provide:
   * `heroku-prebuild` This runs before Heroku installs dependencies.
   * `heroku-postbuild` This runs after Heroku installs dependencies, but before Heroku prunes and caches dependencies.
   * `heroku-cleanup` This runs after Heroku prunes and caches dependencies.
 * More informations [here](https://devcenter.heroku.com/articles/nodejs-support#build-behavior)

