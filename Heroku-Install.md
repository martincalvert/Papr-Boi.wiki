**Requirements**
+ Have a Heroku account
+ Have the Heroku tool belt installed

1. Pull down this repo
1. Navigate to the root directory of the project and run `heroku create`
1. Now you can push the app up with a simple `git push heroku master`
1. Spin up a heroku instance with `heroku ps:scale web=1`
1. Now run create the db and migrate it with `heroku run db:create db:migrate`
1. Last but not least create your user by accessing the rails console with `heroku run rails c`
1. Now you can open your app with `heroku open`

It is magic!