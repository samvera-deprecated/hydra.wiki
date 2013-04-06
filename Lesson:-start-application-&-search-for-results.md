This lesson is known to work with hydra-head version 6.0.0.rc4.   
_Please update this wiki to reflect any other versions that have been tested._

# Goals
* Start and Stop a local "development" copy of the application
* Tell Blacklight which fields to use in searches

# Steps

### Step 1: Start the Rails server

Now, let's see our model on the web.  You can start 'webrick', a development server that comes with rails by typing:

```bash
$> rails server
```

Leave that terminal window open.  It will print info whenever the server does anything.  You will return to this window when you want to stop or restart the server.

### Step 2: Look at the application in your Browser

Now you can visit your local copy of the application with a web browser when you point the browser at [[http://localhost:3000/]]

If it worked you should see a page with the text: "Welcome aboard. You’re riding Ruby on Rails!".  This is the default page, but now that we know it works, we can delete it.  

### Step 3: Remove the Rails default "Welcome" page

Open a new terminal (so we can keep the server running) and type:

```bash
$> rm public/index.html
```
Then reload the page at [[http://localhost:3000/]].  

### Step 4: Tell Blacklight what fields to use in queries

Now that you've removed the default "Welcome" page and reloaded the page in your browser, you should see something that looks like a default Blacklight install.  If you search for 'Anna' however, you don't see any results, even though we created a Book called "Anna Karenina" and indexed it in Solr in the last lesson.  The reason why we're not getting any hits is because we haven't told Blacklight which fields to search in.  Let's fix that by setting the default 'qf' solr parameter.  Open `app/controllers/catalog_controller.rb` and set the `default_solr_params` section (around line 18) to this:

```ruby
    config.default_solr_params = { 
      :qf => 'title_tesim author_tesim',
      :qt => 'search',
      :rows => 10 
    }
```

Save the file, and refresh your web browser. You should now see a result for "Anna Karenina" when you search for "Anna"

**Tip:** When you make changes like this, you *don't* need to restart the Rails server.  This is because in development mode (which is the default environment for the Rails server), the Rails server reloads any files in app/models, app/controllers, app/views, etc. for every request it receives from a browser.  This makes the server slower, but it makes life much smoother when you're actively developing and making changes.

### Step 5: Stop the Rails server

Whenever you want to stop or restart the Rails server, simply enter ''Ctrl-C'' in the terminal window where the server is running.  This will shutdown the server.


# Next Step
Go on to [[Lesson: Define Relationships Between Objects]] or return to the [[Dive into Hydra]] page.