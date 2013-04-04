This lesson is known to work with hydra-head version 6.0.0.rc4.   
_Please update this wiki to reflect any other versions that have been tested._

# Goals

# Explanation

So far, we've only added datastreams that bear metadata.  Let's add a datastream that has some content to it.  For example, this could be a content datastream in our book model that is an image of the book's cover, or a datastream added to the page model that is an image or pdf of that actual page.

In this case, we'll add a file datastream where we can store a pdf of a page.

# Steps

In our page model, we'll add the following line underneath our descMetadata datastream:

```ruby
has_file_datastream :name => "pageContent", :type=>ActiveFedora::Datastream
```

Now we have a datastream called "pageContent" that can hold any kind of file we wish to add to it.  To add the file to one of our page objects, open up the console again:

```ruby
 > p = Page.find("changeme:2")
 => #<Page pid:"changeme:2", number:[1], text:["Happy families are all alike; every unhappy family is unhappy in its own way."]> 
 > p.datastreams.keys
 => ["DC", "RELS-EXT", "descMetadata", "pageContent"] 
 > p.datastreams["pageContent"].content = File.new("/Users/adamw/Desktop/page1.pdf")
 => #<File:/Users/adamw/Desktop/page1.pdf> 
 > p.save
 => true
```

Now if you go to [[http://localhost:8983/fedora/objects/changeme:2/datastreams]], you'll see the pageContent datastream in Fedora.  Following the links to it will allow us to view or download the file we've added.

# Next Step
Go on to [[Lesson: Adding Content Datastreams]] or return to the [[Dive into Hydra]] page.