# Regular Expressions

* Match year: `\b(1[6-9][0-9]|20[0-2])[0-9](?![0-9])`
  * Match not-in-xref-year: `\b(1[6-9][0-9]|20[0-2])[0-9](?![0-9])(?!\l?\)?</xref>)(?!</year>)`
* Match `@rid` value: `(?<=rid="F)(\d+)`
* Match figure citation: `(Fig\.|Figure|Figs|Figures|Figs\.|Map|Maps\.)\s?(\d+)(([A-Za-z\-]{3})|([A-Za-z]?))`
  * Replace with `xref`: `<xref ref-type="fig" rid="F$2">$1 $2$3</xref>`
* Match table citation: `(Table|Tab\.)\s?(\d+)`
  * Replace with `xref`: `<xref ref-type="table" rid="T$2">$1 $2</xref>`
* Match web link: `(((http(s)?:\/\/)|(www\.))([\w\-_]+(\.[\w\-_]+)+([\w\-\.,@?^=%&amp;:/~\+#]*[\w\-\@?^=%&amp;/~\+#])?))`
  * Replace with `ext-link`: `<ext-link ext-link-type="uri" xlink:href="http$4://$5$6">$1</ext-link>`
  * Replace with `a`: `<a target="_blank" href="http$4://$5$6">$1</a>`
* Match DOI citation: `doi:\s*?([^ ,<]+)`
  * Replace with `ext-link`: `doi: <ext-link ext-link-type="uri" xlink:href="http://dx.doi.org/$1">$1</ext-link>`
  * Replace with `a`: `doi: <a target="_blank" href="http://dx.doi.org/$1">$1</a>`
* Match spherical coordinate: `((\d+\.)?\d+[º°˚][^<>]{0,7}[SWNE][^A-Za-z<>]{0,30}(\d+\.)?\d+[º°˚][^<>]{0,7}[SWNE])`
  * Replace with `named-content`: `<named-content content-type="dwc:verbatimCoordinates">$1</named-content>`
  * Replace with `locality-coordinates`: `<locality-coordinates latitude="" longitude="">$1</locality-coordinates>`
* Match empty `@full-name`: `(?<=full-name=")(?=")`
* Match taxon name in italic: `(?<=<italic>)(?<!<)(\u.*?)(?=</italic>)`
  * Replace with `taxon-name`: `<tp:taxon-name type="lower">$1</tp:taxon-name>`
* Match higher taxa: `(?<!name>)\b((\u\w*?)(?<!Ch)(idea|ineae|aceae|oideae|oidea|oidae|idae|inae|odd|ini|ina|anae|ineae|acea|oideae|mycota|mycotina|mycetes|mycetidae|phyta|phytina|opsida|phyceae|idae|phycidae|ptera|poda|phaga|itae|mida|odea|alia|ntia)|Insecta)\b`
  * Replace with `taxon-name`: `<tp:taxon-name>$1</tp:taxon-name>`
* Match abbreviation definition: `<p><bold>(.*?)</bold>(.*?)</p>`
  * Replace with `abbrev/def/p`: `<p><abbrev>$1<def><p>$2</p></def></abbrev></p>`
* Match ZooBank LSID: `id">(urn:lsid:zoobank(.*?))<`
  * Replace with `a`: `id"><a target="_blank" href="http://zoobank.org/?lsid=$1">$1</a><`
* Match IPNI LSID: `(urn:lsid:ipni.org:[^\s<>]+)`
  * `<ext-link ext-link-type="uri" xlink:href="http://ipni.org/$1">$1</ext-link>`
  * `<a target="_blank" href="http://ipni.org/$1">$1</a>`
  * Example: <http://ipni.org/urn:lsid:ipni.org:names:820779-1>
* Match Ohio LSID: `(urn:lsid:biosci.ohio_state.edu:osuc_pubs:\d+)`
  * `<ext-link ext-link-type="uri" xlink:href="http://lsid.tdwg.org/$1" xlink:type="simple">$1</ext-link>`
* Match GenBank ID: `(?<!href=")\b([A-Z]{1,3}_?\d{5,6}(\.\d+)?)\b(?!</ext-link>)`
  * `<ext-link ext-link-type="gen" xlink:href="$1" xlink:type="simple">$1</ext-link>`
* Match MorphBank ID: `(\d{6,6})`
  * `<ext-link ext-link-type="uri" xlink:href="http://www.morphbank.net/?id=$1" xlink:type="simple">$1</ext-link>`
* Match PDD Vouchers: `(PDD)\s*(\d+)`
  * `<ext-link ext-link-type="uri" xlink:href="http://scd.landcareresearch.co.nz/specimen/PDD_$2">$1 $2</ext-link>`
* Match BOLD ProcessId: `([A-Z]{5,5}\d{3,3})\W*?(\d{2,2})`
  * `<ext-link ext-link-type="uri" xlink:href="http://www.boldsystems.org/index.php/Public_RecordView?processid=$1-$2" xlink:type="simple">$1-$2</ext-link>`
* Match BOLD BIN: `\b(BOLD:\u{3,3}\d{4,4})\b`
  * `<a target="_blank" href="http://www.boldsystems.org/index.php/Public_BarcodeCluster?clusteruri=$1">$1</a>`
* Match invalid content in `italic`: `<italic>(\s*\.|[^<>]*[”“&/,;-])|\.\s*</italic>|</italic>\.?\s*<italic>`
* Match CASENT number: `(CASENT\s*\d+)`
  * `<ext-link ext-link-type="uri" xlink:href="http://data.antweb.org/specimen/$1" xlink:type="simple">$1</ext-link>`
  * Example: <http://data.antweb.org/specimen/CASENT0103295>
* Match `p`: `(?<=<p>)(.*?)(?=</p>)`
  * Replace with `styled-content`: `<styled-content style="padding-left:20px; text-indent:-20px; display:block;">$1</styled-content>`