This lesson is known to work with hydra-head version 6.0.0.rc4.   
_Please update this wiki to reflect any other versions that have been tested._

Note: This lesson is basically equivalent to the [Getting Started](http://curriculum.railsbridge.org/curriculum/getting_started) step in the RailsBridge Curriculum.

# Goals
* Create your new Ruby on Rails 

This Rails app will become your sample Hydra Head

# Steps
Once you have installed the rails gem, begin by generating a new rails application.  You can choose any name for your application.  In this tutorial we are calling it hydra-demo

```bash
$> rails new hydra-demo
```

This generates the file structure for an empty rails application. And it runs 'bundler' which loads in all of the external dependencies for rails.

Enter the directory for the new rails app: ```cd hydra-demo```, then you should see a file structure like this:

```bash
$> ls
Gemfile		Rakefile	config.ru	lib		script		vendor
Gemfile.lock	app		db		log		test
README.rdoc	config		doc		public		tmp
```

# Next Step
Go on to [[Lesson: Create a git Repository]] or return to the [[Dive into Hydra]] page.