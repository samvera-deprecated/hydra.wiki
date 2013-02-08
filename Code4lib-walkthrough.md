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


# Install hydra-jetty

In order to use blacklight and hydra-head, you need an installation of Solr.  Additionally, hydra-head requires a copy of the Fedora repository.  We have created a package called hydra-jetty, which provides both of these within a Jetty Java application server.  You can install this package by running:

```
git submodule add git://github.com/projecthydra/hydra-jetty.git
```

# Add the hydra dependencies

Open up ```Gemfile``` in your editor.   We're going to add the following lines:

```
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

```rails generate hydra:head -f```



