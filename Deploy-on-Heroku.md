Steps to deploy on Heroku that I followed:

Prerequisite:
You need git and heroku-cli installed on your system.
[Installation](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

1. Clone the repository
```
$ git clone https://github.com/chitkarsh/movie_master.git
$ cd movie_master
```
2. Login to Heroku and create your app and database
```
$ heroku login
$ heroku apps:create unique-name-of-your-app
$ heroku addons:create cleardb:ignite  (needs credit card)
```
3. Set env variables
```
* Visit this url on browser: (Change name of your app) https://dashboard.heroku.com/apps/unique-name-of-your-app/settings
* click 'reveal config var' button
* edit the value of clear_db_url => remove '?reconnect=true' from the end of string
* add new key FLASK_CONFIG = dev
```
4. Edit code config
```
File: instance/app_config.py update the value of SQLALCHEMY_DATABASE_URI = os.environ['CLEARDB_DATABASE_URL']
```
add gunicorn to requirements.txt

Copy the below 2 files (Procfile, runtime.txt) to the root directory (where we have run_app.py)

Commit and run
```
$ git add -f instance/app_config.py
$ git commit -m "heroku customization"
$ git push heroku master
$ heroku ps:scale web=1
$ heroku open (sanity test, see if app is up)
$ heroku run python -m movies.manage db upgrade
$ heroku run python -m movies.manage seed
```
