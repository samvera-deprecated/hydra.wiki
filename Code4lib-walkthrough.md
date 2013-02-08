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

```text
Branch new-solr-schema set up to track remote branch new-solr-schema from origin.
Switched to a new branch 'new-solr-schema'
```

Then we'll ```cd ..``` back into the project directory.

We should tell git to ignore any files added into the jetty directory. We do that by editing ```.gitmodules``` and adding the line ```  ignore = dirty```.  It should look like this:

```text
[submodule "jetty"]
    path = jetty
    url = /Users/justin/workspace/hydra-jetty
    ignore = dirty
```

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

# Start jetty

One of the many files blacklight generated is config/jetty.yml.  This file configures how jettywrapper starts up jetty.  The defaults blacklight provided are not suitable for hydra-head, so lets replace the contents of ```config/jetty.yml``` with the following:
```yaml
default:
  startup_wait: 45
  jetty_port: 8983
  java_opts:
  - "-Xmx256m" 
  - "-XX:MaxPermSize=128m"
```

Save that file.  Then on the command line, at the project root, type ```rake jetty:start``` You should see output like this:
```
Initializing jettywrapper
Starting jetty with these values: 
jetty_home: /Users/justin/hydra-demo/jetty
solr_home: /Users/justin/hydra-demo/jetty/solr
jetty_command: java -Djetty.port=8983 -Dsolr.solr.home=/Users/justin/hydra-demo/jetty/solr -Xmx256m -XX:MaxPermSize=128m -jar start.jar
Logging jettywrapper stdout to /Users/justin/hydra-demo/jetty/jettywrapper.log
Wrote pid file to /Users/justin/hydra-demo/tmp/pids/_Users_justin_hydra-demo_jetty.pid with value 8315
Waited 5 seconds for jetty to start, but it is not yet listening on port 8983. Continuing anyway.
jetty started at PID 8315
```

hydra-jetty has a fair amount of stuff in it, so it may take up to a minute to start.  You can check to see if it's started by going to [[http://localhost:8983/solr]]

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

# Build Book model

```
rails generate active_fedora:model book
```

# Build simple datastream
# In Rails Console Show that Book.create(:title=>”whatever”) is loadable (Book.find(‘my:pid’).title => ‘whatever’)
# Build page model

```
rails generate active_fedora:model book
```

# Associate book and page model.
# Show what to_solr produces on a model
# See what that looks like in the solr console
# Start webbrick