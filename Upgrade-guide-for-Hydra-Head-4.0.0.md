If you're upgrading from a previous version of Hydra Head you may need to make the following changes:

* Remove any instance of ActiveFedoraHelper from your code -- it's been excised. 

    require 'mediashelf/active_fedora_helper'

* Remove any instance of:

      before_filter :require_solr

    This is no longer necessary, solr is automatically configured.


* ActiveFedora::SolrService.instance.conn.query should be changed to ActiveFedora::SolrService.query
  Then don't call .hits on the output, that's already done for you.