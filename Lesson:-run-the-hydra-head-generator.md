This lesson is known to work with hydra-head version 6.0.0.rc4.   
_Please update this wiki to reflect any other versions that have been tested._

# Goals

# Explanation

# Steps


```bash
$> rails generate hydra:head -f
```

This overwrites the `app/controller/catalog_controller.rb` from blacklight, with one that is appropriate for the solr schema that we are using.  

At this point it's a good idea to commit the changes:

```bash
$> git add .
$> git commit -m "Ran blacklight and hydra-head generators"
```

# Next Step
Go on to [[Lesson: Start Jetty]] or return to the [[Dive into Hydra]] page.