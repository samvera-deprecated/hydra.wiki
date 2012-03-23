If you're upgrading from a previous version of Hydra Head you may need to make the following changes:

Remove any instance of ActiveFedoraHelper from your code -- it's been excised. 
require 'mediashelf/active_fedora_helper'

Remove any instance of :register_solr (in the before filters) -- also excised.