Welcome to the graphql-closet-server wiki!
Local


Heroku

Need to create an app and a database on Heroku

Create new DB
* check status of heroku addons.  This is a list of additional features that are held on Heroku, including postgres
> heroku addons

* create the empty heroku database and specify which app it will be run against
> heroku addons:create --app=graphql-recipe-server heroku-postgresql:hobby-dev

* view information about the db
> heroku pg:info --app=graphql-recipe-server