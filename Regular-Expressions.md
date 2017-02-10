# Regular Expressions

* Match year: `\b(1[6-9][0-9]|20[0-2])[0-9](?![0-9])`
* Match `@rid` value: `(?<=rid="F)(\d+)`
* Match figure citation: `(Fig\.|Figure|Figs|Figures|Figs\.|Map|Maps\.)\s?(\d+)(([A-Za-z\-]{3})|([A-Za-z]?))`
* Match table citation: `(Table|Tab\.)\s?(\d+)`
* Match web link: `(((http(s)?:\/\/)|(www\.))([\w\-_]+(\.[\w\-_]+)+([\w\-\.,@?^=%&amp;:/~\+#]*[\w\-\@?^=%&amp;/~\+#])?))`
* Match DOI citation: `doi:\s*?([^ ,<]+)`
* Match spherical coordinate: `((\d+\.)?\d+[º°˚][^<>]{0,7}[SWNE][^A-Za-z<>]{0,30}(\d+\.)?\d+[º°˚][^<>]{0,7}[SWNE])`
* Match empty `@full-name`: `(?<=full-name=")(?=")`
* Match taxon name in italic: `(?<=<italic>)(?<!<)(\u.*?)(?=</italic>)`