# Generate a rails application
Once you have installed the rails gem, begin by generating a new rails application
```
rails generate hydra-demo
```

This generates the file structure for an empty rails application. And it runs 'bundler' which loads in all of the external dependencies for rails.

Enter the directory for the new rails app: ```cd hydra-demo```, then you should see a file structure like this:

```
$> ls
Gemfile		Rakefile	config.ru	lib		script		vendor
Gemfile.lock	app		db		log		test
README.rdoc	config		doc		public		tmp
```

# Create a git repository
Now, let's turn this directory into a git repository.  Type the following:
```
git init .
```

Then you should see something like this:

```
Initialized empty Git repository in /Users/justin/hydra-demo/.git/
```

Next, we'll add all the files rails created into the repository.  This way we can jump back to this state later if the need arises.

```
git add .
git commit -m "Initial rails application"
```


# Install hydra-jetty

In order to use blacklight and hydra-head, you need an installation of Solr.  Additionally, hydra-head requires a copy of the Fedora repository.  We have created a package called hydra-jetty, which provides both of these within a Jetty Java application server.  You can install this package by running:

```
git submodule add git://github.com/projecthydra/hydra-jetty.git
```

This can be very slow (over 100Mb of download). So if you've got the hydra-jetty distribution already on a disk, you can instead type something like the following.  You'll have to put in the absolute path to hydra-jetty on your own machine.

```
git submodule add /Users/justin/hydra-jetty jetty
```

This will take a few moments.  When it's done you'll see the directory named ```jetty``` has been created.  We will ```cd jetty``` and then type ```git checkout new-solr-schema``` if it worked you should see:

```
Branch new-solr-schema set up to track remote branch new-solr-schema from origin.
Switched to a new branch 'new-solr-schema'
```

Then we'll ```cd ..``` back into the project directory.

# Add the hydra dependencies

Open up ```Gemfile``` in your editor.   We're going to add the following lines:

```ruby
gem 'blacklight'
gem 'hydra-head', '6.0.0.pre7'
gem 'jettywrapper'
```

This declares our application to have a dependency on ```blacklight``` and on the 6.0.0.pre7 version of hydra-head.

Now we save the file and install the dependencies by running ```bundle install```

# Run the Blacklight generator

Hydra is built on top of Blacklight, so it's important that we first run the Blacklight generator.

We do this by typing ```rails generate blacklight --devise```.  The ```--devise``` flag tells the generator to install the 'devise' gem, which takes care of authentication.

The blacklight generator has created a few database tables that store users, saved searches and bookmarks. Additionally, it's installed the devise gem and the bootstrap gem.  It's created an important file in our application ```app/controllers/catalog_controller.rb```.  This is the primary place where you configure the blacklight search.

# Run the Hydra-Head generator

```
rails generate hydra:head -f
```

This overwrites the ```app/controller/catalog_controller.rb``` from blacklight, with one that is appropriate for the solr schema that we are using.  

At this point it's a good idea to commit the changes:
```
git add .
git commit -m "Ran blacklight and hydra-head generators"
```

# Examine the catalog
If you open catalog_controller.rb and look at lines 11-13 you should see this:
```ruby
  # These before_filters apply the hydra access controls
  before_filter :enforce_show_permissions, :only=>:show
  # This applies appropriate access controls to all solr queries
  CatalogController.solr_search_params_logic += [:add_access_controls_to_solr_params]
```

This code tells blacklight to enforce access controls on the search and result view pages.  For the time being we will turn this off by commenting out lines 12 and 14 so that it looks like this:

```ruby
  # These before_filters apply the hydra access controls
  #before_filter :enforce_show_permissions, :only=>:show
  # This applies appropriate access controls to all solr queries
  #CatalogController.solr_search_params_logic += [:add_access_controls_to_solr_params]
```

Then, save the file.




