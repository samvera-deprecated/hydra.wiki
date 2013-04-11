This Tutorial is known to work with hydra-head version 6.0.0..  
_Please update this wiki to reflect any other versions that have been tested._

# Goals


# Explanation

# Steps

### Step 1: Add the Datastream to your Model

Add this line to an ActiveFedora model
```ruby
has_metadata :name => "rightsMetadata", :type => Hydra::Datastream::RightsMetadata
```

If you're using the Book model from [[Dive into Hydra]] it might look like this with the rightsMetadata line added
```ruby
class Book < ActiveFedora::Base
  has_many :pages, :property => :is_part_of
  has_metadata 'descMetadata', type: Datastream::BookMetadata
  has_metadata 'pageList', type: Datastream::StructureMetadata
  has_metadata :name => "rightsMetadata", :type => Hydra::Datastream::RightsMetadata


  delegate :title, to: 'descMetadata', unique: true
  delegate :author, to: 'descMetadata'

  delegate :page_list, to: 'pageList'
end
```

Save the file.

# Next Step
Go on to [[Lesson: Set permissions on an object]] or return to the [[Access Controls with Hydra]] tutorial.