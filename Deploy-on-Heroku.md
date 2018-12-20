Steps to deploy on Heroku that I followed:

$ git clone https://github.com/chitkarsh/movie_master.git
$ cd movie_master
$ heroku login
$ heroku apps:create unique-name-of-your-app
$ heroku addons:create cleardb:ignite  (needs credit card)


on browser https://dashboard.heroku.com/apps/unique-name-of-your-app/settings
click 'reveal config var' button
edit the value of clear_db_url => remove ?reconnect=true from the end of string
also add new key FLASK_CONFIG

In code, instance/app_config.py update the value of SQLALCHEMY_DATABASE_URI = os.environ['CLEARDB_DATABASE_URL']

$ git add -f instance/app_config.py

add gunicorn to requirements.txt

Copy the below 2 files (Procfile, runtime.txt) to the root directory (where we have run_app.py)

$ git commit -m "heroku customization"
$ git push heroku master
$ heroku ps:scale web=1
$ heroku open (sanity test, see if app is up)
$ heroku run python -m movies.manage db upgrade
$ heroku run python -m movies.manage seed

