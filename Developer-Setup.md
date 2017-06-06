# Basic Dev Setup
Requirements: php with composer, mysql, yarn

A mailgun account, along with `ngrok` is required for handling incoming mail locally.

## Backend
* `cd backend`
* `composer install`
* `cp .env.example .env` and edit .env with your DB credentials (and optionally mailgun credentials)
* make sure it's running with nginx/apache/`php artisan serve`
* run `php artisan migrate` to migrate the DB
## Frontend:
* `cd frontend`
* `yarn install` to get packages
* `yarn run start` to start the webpack dev server on :3000
* `yarn run test` to start the test suite watcher (useful to run these 2 in a tmux session)
* `cp src/config.example.js src/config.js` and edit `API_BASE_URL` in `config.js` to point to your backend.
  * hint: To make sure that your API_BASE_URL is correct, just go to it in the browser, it should return something like `{"success":true,"data":"hi"}`