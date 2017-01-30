# Tagger Documentation

## Tagging Process

* Initial format [-i]
  * correct invalid punctuation in italics. Search with `<italic>(\s*\.|[^<>]*[”“&/,;-])|\.\s*</italic>|</italic>\.?\s*<italic>`

* Tag external links (web links) [-w, -d]
  * URL
  * DOI
  * PMID

* Process static content
  * Tag coordinates: [-c] or manual search with `[º°˚]|(?<![\u\l])[NSWE](?![\u\l])` or `((\d+\.)?\d+[º°˚][^<>]{0,7}[SWNE][^A-Za-z<>]{0,30}(\d+\.)?\d+[º°˚][^<>]{0,7}[SWNE])`.
    * Wrapping tag name should be `locality-coordinates`
    * If a coordinate is split in columns of a `table` use `locality-coordinates[@type="latitude"]` or `locality-coordinates[@type="longitude"]` for corresponding part. Different part will be combined automatically if in a `tr` there is only one `locality-coordinates` of each type.
  * Parse coordinates [-k]
    * Attributes `@latitude` and `@longitude` of the `locality-coordinates` element will be set.
    * If these attributes are set, in the final XSLT execution, a child element `named-content[@content-type="geo-json"]` will be created in each `locality-coordinates` element.
  * Other: tag dates [+TagDates], tag altitudes, quantities, etc.

* Tag internal cross-references (x-ref)
  * Floating objects (figures, tables, supplementary materials, etc.) [-f]
    * Manually move figures and tables to their corresponding place in the document. Search citations with regexes line `(?<=rid="F)(\d+)`.
  * Bibliographic references [-R]
    * Check for malformed references in the file `*-references.xml` with `""|,_|_[^<>,"]*\s` (`surname` and `given-names` of each authors are concatenated with underscore `_`; `prefix` and `suffix` nodes are not visualized).
    * Correct errors and re-run [-R] if needed.
    * Manually check for missed citations.

* Taxonomy
  * Tag lower taxa [-A]
    * elements `tp:taxon-name[@type="lower"]` or `tn[@type="lower"]` will be created
  * Tag higher taxa [-B]
    * elements `tp:taxon-name[@type="higher"]` or `tn[@type="higher"]` will be created
  * Parse lower taxa ranks [-C]
    * depends on [-A]
    * splits lower taxa into parts: `tp:taxon-name-part` or `tn-part`
  * Parse higher taxa ranks [-D]
    * depends on [-B]
    * splits higher taxa into parts: `tp:taxon-name-part` or `tn-part`
    * warnings for missing ranks may happen
  * Resolve abbreviated taxa names [-E]
    * depends on [-A] and [-C]
  * Format treatment nomenclatures [-t]
    * depends on [-A] and [-B]
  * Resolve taxonomic classifications in nomenclatural acts [parse treatment meta]

* Tag abbreviations [--abbrev]

* Bio-codes
  * Tag known specimen codes (e.g., OSUC, CASENT, EMEC)
  * Tag institutional codes and institutional names
  * Tag collection codes and collection names
  * Tag other specimen codes

* Data validation
  * Validate cross-references [+validatec]
  * Validate taxa names [+validatet] [Redis or MongoDB cache are optional]
  * Validate external links [+validatee] [Redis or MongoDB cache are optional]
