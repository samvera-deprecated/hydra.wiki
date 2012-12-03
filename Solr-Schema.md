The solr schema as found in schema.xml uses a convention to label fields. This document is supposed to explain the convention. The idea is to have solr fields be named filed_name_xsimvpo where x is a short (1-2 letter) representation of the type (string, int, double, text...) and simvpo are optional single letters representing the field attributes (stored, indexed, multivalued, termVectors, termPositions, termOffsets).

Examples:

    `<dynamicField name="*_ti" type="text" stored="false" indexed="true" multiValued="false"/>`
    `<dynamicField name="*_tim" type="text" stored="false" indexed="true" multiValued="true"/>`
    `<dynamicField name="*_ts" type="text" stored="true" indexed="false" multiValued="false"/>`
    `<dynamicField name="*_tsm" type="text" stored="true" indexed="false" multiValued="true"/>`
    `<dynamicField name="*_tsi" type="text" stored="true" indexed="true" multiValued="false"/>`
    `<dynamicField name="*_tsim" type="text" stored="true" indexed="true" multiValued="true"/>`