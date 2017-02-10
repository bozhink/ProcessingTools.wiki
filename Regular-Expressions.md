# Regular Expressions

* Match year: `\b(1[6-9][0-9]|20[0-2])[0-9](?![0-9])`
  * Match not-in-xref-year: `\b(1[6-9][0-9]|20[0-2])[0-9](?![0-9])(?!\l?\)?</xref>)(?!</year>)`
* Match `@rid` value: `(?<=rid="F)(\d+)`
* Match figure citation: `(Fig\.|Figure|Figs|Figures|Figs\.|Map|Maps\.)\s?(\d+)(([A-Za-z\-]{3})|([A-Za-z]?))`
* Match table citation: `(Table|Tab\.)\s?(\d+)`
* Match web link: `(((http(s)?:\/\/)|(www\.))([\w\-_]+(\.[\w\-_]+)+([\w\-\.,@?^=%&amp;:/~\+#]*[\w\-\@?^=%&amp;/~\+#])?))`
* Match DOI citation: `doi:\s*?([^ ,<]+)`
* Match spherical coordinate: `((\d+\.)?\d+[º°˚][^<>]{0,7}[SWNE][^A-Za-z<>]{0,30}(\d+\.)?\d+[º°˚][^<>]{0,7}[SWNE])`
* Match empty `@full-name`: `(?<=full-name=")(?=")`
* Match taxon name in italic: `(?<=<italic>)(?<!<)(\u.*?)(?=</italic>)`
* Match higher taxa: `(?<!name>)\b((\u\w*?)(?<!Ch)(idea|ineae|aceae|oideae|oidea|oidae|idae|inae|odd|ini|ina|anae|ineae|acea|oideae|mycota|mycotina|mycetes|mycetidae|phyta|phytina|opsida|phyceae|idae|phycidae|ptera|poda|phaga|itae|mida|odea|alia|ntia)|Insecta)\b`
* Match abbreviation definition: `<p><bold>(.*?)</bold>(.*?)</p>`
* Match ZooBank LSID: `id">(urn:lsid:zoobank(.*?))<`
* Match IPNI LSID: `(urn:lsid:ipni.org:[^\s<>]+)`
* Match Ohio LSID: `(urn:lsid:biosci.ohio_state.edu:osuc_pubs:\d+)`
* Match GenBank ID: `(?<!href=")\b([A-Z]{1,3}_?\d{5,6}(\.\d+)?)\b(?!</ext-link>)`
* Match MorphBank ID: `(\d{6,6})`
* Match PDD Vouchers: `(PDD)\s*(\d+)`
* Match BOLD ProcessId: `([A-Z]{5,5}\d{3,3})\W*?(\d{2,2})`
* Match BOLD BIN: `\b(BOLD:\u{3,3}\d{4,4})\b`
* Match invalid content in `italic`: `<italic>(\s*\.|[^<>]*[”“&/,;-])|\.\s*</italic>|</italic>\.?\s*<italic>`
* Match CASENT number: `(CASENT\s*\d+)`
* Match `p`: `(?<=<p>)(.*?)(?=</p>)`