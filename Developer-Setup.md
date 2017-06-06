# Basic Dev Setup
Requirements: php with composer, mysql, yarn

A mailgun account with a domain is required for the tests to pass. A sandbox domain is OK (i think).  `ngrok` is necessary to receive mail locally.

## Backend
* `cd backend`
* `composer install`
* `cp .env.example .env` and edit .env with your DB credentials (and optionally mailgun credentials)
* make sure it's running with nginx/apache/`php artisan serve`
* run `php artisan migrate` to migrate the DB
* run `composer run-script tests` to run the tests.
## Frontend:
* `cd frontend`
* `yarn install` to get packages
* `yarn run start` to start the webpack dev server on :3000
* `yarn run test` to start the test suite watcher (useful to run these 2 in a tmux session)
* `cp src/config.example.js src/config.js` and edit `API_BASE_URL` in `config.js` to point to your backend.
  * hint: To make sure that your API_BASE_URL is correct, just go to it in the browser, it should return something like `{"success":true,"data":"hi"}`

# Viewing code coverage + testing

On the backend, `composer run-script tests` will run the tests and generate a codecov report. run `open coverage/index.html` from the backend folder to have it open in your browser.

On the frontend, writing tests is a pain, todo: do that.

