Welcome to the graphql-closet-server wiki!
Local


Heroku

Need to create an app and a database on Heroku

Create new DB
* check status of heroku addons.  This is a list of additional features that are held on Heroku, including postgres
> heroku addons

* create the empty heroku database and specify which app it will be run against
> heroku addons:create --app=graphql-recipe-server heroku-postgresql:hobby-dev

* view information about the empty db on the command line
> heroku pg:info --app=graphql-recipe-server

* view information about the app connected to the db on the Heroku dashboard.
> click Resources
> see under "add-ons" that heroku-postgres is listed with the name of the db.  You can click on the db and it will take you to the "Data" area and you will see your attached empty db.
> you can also click on the upper-right dotted pad to the left of the avatar. Click on data and you will see your new db and that it is attached to your app.


copy table structure from local postgres db to the new empty heroku postgres db.  Well you pushed your code to your Heroku repository, so Heroku has your migration and seed files ready to go. If you now go to your settings tab instead of resources you'll see this.

> Click "Reveal config Vars".  You will see the auto generated a DATABASE_URL
> add another key:  NODE_ENV value: production
> Click "More" button at the top of screen
> Click 'Run Console'.  YOu are in the Bash console
>sequelize db:migrate
