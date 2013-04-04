This lesson is known to work with hydra-head version 6.0.0.rc4.   
_Please update this wiki to reflect any other versions that have been tested._

# Goals

# Explanation

# Steps
If you open ```app/controllers/catalog_controller.rb``` and look at lines 11-13 you should see this:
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


# Next Step
Go on to [[Lesson: Build a Book Model]] or return to the [[Dive into Hydra]] page.