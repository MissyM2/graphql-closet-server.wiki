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


copy table structure from local postgres db to the new empty heroku postgres db.  There are several ways to do this.  Backup and restore is what is discussed here.
* Back up your local db:  this takes the table structure and any data.
> pg_dump -Fc --no-acl --no-owner -h localhost -U newuser recipe-db1 > recipe-db1.sql

* login to your aws console, s3 bucket and create a folder.  this folder must have Read-Write permissions (ACL).  Upload the recipe-db1.sql file and change/set the permissions to read/write.  They are read only by default.  This will not work if you do not change this.

* Restore the files to the Heroku db.
> heroku pg:backups:restore 'https://fdmtempbucket.s3.amazonaws.com/misc/recipe-db1.sql' DATABASE_URL --app=graphql-recipe-server

You can check that the files are there in 2 ways:
1. on the command line.  Enter psql and check the database.  Do a couple of sql statements.
> heroku psql --app graphql-recipe-server
> \du
> select * from "Recipes"; (please note that, if the tables have any capital letters in them, Postgres requires you to put quotes around them)

Well you pushed your code to your Heroku repository, so Heroku has your migration and seed files ready to go. If you now go to your settings tab instead of resources you'll see this.

> Click "Reveal config Vars".  You will see the auto generated a DATABASE_URL
> add another key:  NODE_ENV value: production
> Click "More" button at the top of screen
> Click 'Run Console'.  YOu are in the Bash console
>sequelize db:migrate
