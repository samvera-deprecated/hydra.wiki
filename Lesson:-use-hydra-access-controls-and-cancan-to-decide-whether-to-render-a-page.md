This Tutorial is known to work with hydra-head version 6.0.0.  
_Please update this wiki to reflect any other versions that have been tested._

# Goals

# Explanation

# Steps

### Step: Make sure you have generated the Rails Scaffolding for Books

Before starting this lesson, you need to have Controller, Views and Routes set up for Books.  The easiest way to do this is by using the rails scaffold generator.  See [[Lesson: Generate Rails Scaffolding for Creating and Editing Books]] in the [[Dive into Hydra]] tutorial for step-by-step instructions.


### Step: 

At the top of app/controllers/books_controller.rb add a line that simply says `load_and_authorize_resource` 
```ruby
class BooksController < ApplicationController

  load_and_authorize_resource

  # GET /books
  # GET /books.json
  def index
    @books = Book.all

    respond_to do |format|
      format.html # index.html.erb
      format.json { render json: @books }
    end
  end

  [...]

end
```


```text
CanCan::AccessDenied in BooksController#show

You are not authorized to access this page.
```

# Next Step
Go on to [[ ]] or return to the [[Access Controls with Hydra]] tutorial.