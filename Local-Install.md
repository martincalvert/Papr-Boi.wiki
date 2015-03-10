**Requirements**
+ OS X, while this is plenty possible on any machine this guide will be solely for OS X.
+ Internet

1. First step would be to check if Ruby is installed, which it should be in 99.9% of use cases.
1. Then we need to install Homebrew
1. Then you should install rbenv to manage your ruby versions
1. Once that is in place you can use brew to install rails & bundle
1. Now you can either use home-brew to install postgres or you can install their app.
1. At this point you should be able to run bundle to install the other dependencies, (from the project root).
1. You can now run `rake db:create db:migrate`
1. From here you need to open the rails console and create your first user then then open up the rail server and log in.

Pretty simple, if you need more help you can follow the setting up a rails project guide on [Heroku](//Heroku.com)