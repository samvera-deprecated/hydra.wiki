The 6.0 release is predicated on a solr schema change.  Make sure you copy the new schema into solr, restart and then reindex everything: ```ActiveFedora::Base.reindex_everything```

The default control group changed from Inline (X) to Managed (M).  If you want to retain the current configuration add: ```:control_group=>'X'``` to any ```has_metadata``` declarations.

