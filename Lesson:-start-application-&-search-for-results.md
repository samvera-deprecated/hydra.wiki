This lesson is known to work with hydra-head version 6.0.0.rc4.   
_Please update this wiki to reflect any other versions that have been tested._

# Goals

# Explanation

# Steps

Now, let's see our model on the web.  You can start 'webrick', a development server that comes with rails by typing:

```bash
$> rails server
```

Then you can see the application running at [[http://localhost:3000/]]

If it worked you should see a page with the text: "Welcome aboard. You’re riding Ruby on Rails!".  This is the default page, but now that we know it works, we can delete it.  Open a new terminal (so we can keep the server running) and type:

```bash
$> rm public/index.html
```
Then reload the page at [[http://localhost:3000/]].  You should see something that looks like a default blacklight install.  If you search for 'Anna' however, you don't see any results.  This is because we haven't told solr which fields we want to search in.  Let's fix that by setting the default 'qf' solr parameter.  Open `app/controllers/catalog_controller.rb` and set the `default_solr_params` section (around line 18) to this:

```ruby
    config.default_solr_params = { 
      :qf => 'title_tesim author_tesim',
      :qt => 'search',
      :rows => 10 
    }
```

Save the file, and refresh your web browser. You should now see a result for "Anna Karenina" when you search for "Anna"

# Next Step
Go on to [[Lesson: Build Page Model]] or return to the [[Dive into Hydra]] page.