# Welcome to the DPDL wiki!
**D**eep **P**henotyping for **D**eep **L**earning - introduction

## Set Up
* Install MySQL Server - [MySQL](https://dev.mysql.com/downloads/)
* Install Ruby and ruby on rails version higher than 5 - [Rails](http://railsinstaller.org/en)
* Open the command line and create a new rails app  
   run `rails new <ProjectName> -d mysql` to create the app
* Follow the rails guide to ensure the rails setup is done properly. Make sure you can see the Rails default information page of your new app - [RailsGuide](http://guides.rubyonrails.org/getting_started.html)
* Before cloning the DPDL repository, you will need to generate the devise model
    * change into the new ruby project : `cd <ProjectName>`
    * Add devise to your application Gemfile: `gem 'devise'` and install it by running `bundle install`
    * Now run `rails generate devise:install`
* To get the DPDL code, clone the DPDL repo
  `git clone https://github.com/igsb/dpdl.git`
* There are some files with a password which we didn't commit to GitHub. To get all config files, you could do one of the 
  following:
  * git clone dpdl project and copy everything into your project folder generated from the last step.
  * You could also copy the files in config folder from the new project folder (ProjectName) to dpdl project folder.
* Run `rake db:migrate` or `rake db:migrate RAILS_ENV=roduction` if you run on server mode to setup your database.
* Run `rake bootstrap:all` or `rake bootstrap:all RAILS_ENV=production` to import all default settings.
* Run rails s or rails s -e production to start DPDL server on your machine.