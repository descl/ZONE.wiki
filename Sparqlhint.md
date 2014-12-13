DELETE {?a <http://zone-project.org/model/plugins/ExtractArticlesContent#result> ?b} where {?a <http://zone-project.org/model/plugins/ExtractArticlesContent#result> ?b.  ?a <http://purl.org/rss/1.0/pubDateTime> ?date. FILTER(xsd:decimal(?date) < 1376000897000)}  LIMIT 100000

select count(?a) where {?a <http://zone-project.org/model/plugins/ExtractArticlesContent#result> ?b.  ?a <http://purl.org/rss/1.0/pubDateTime> ?date. FILTER(xsd:decimal(?date) < 1376000897000)}  LIMIT 100000



## Request in order to add triples for hashatags when they contains UpperCase and are not already copied

delete {?concept <http://zone-project.org/model/plugins/twitter#hashtag> ?tag .} 
WHERE 
{ 
{select ?concept, IRI(LCASE(str(?tag))) AS ?tt,?tag WHERE { ?concept <http://zone-project.org/model/plugins/twitter#hashtag> ?tag .FILTER( str(?tag) != LCASE(str(?tag))) }
LIMIT 100000
}
}

## remove triples containing uri

`DELETE{ ?a ?d ?e} where {?a <http://purl.org/rss/1.0/pubDateTime>  ?b. ?a ?d ?e FILTER (isURI(?b))}`


## add a triple for all tweets with bif:concat
> insert{?a <http://zone-project.org/model/plugins/twitter#authorURI>   `iri(bif:concat("https://twitter.com/",SUBSTR( xsd:string(?author), 2)))` } where {?a <http://zone-project.org/model/plugins/twitter#author> ?author. OPTIONAL{?a <http://zone-project.org/model/plugins/twitter#authorURI> ?d.} FILTER( !bound(?d)) } LIMIT 10000000





insert{?uri rdf:type <http://zone-project.org/model/sources#RSS>} WHERE {
?uri rdf:type <http://zone-project.org/model/sources#Source>.

FILTER (!bif:exists ((select (1) where { ?uri rdf:type <http://zone-project.org/model/sources#twitter/author> } )))
FILTER (!bif:exists ((select (1) where { ?uri rdf:type <http://zone-project.org/model/sources#twitter/hashtag> } )))
FILTER (!bif:exists ((select (1) where { ?uri rdf:type <http://zone-project.org/model/sources#twitter/timeline> } )))
FILTER (!bif:exists ((select (1) where { ?uri rdf:type <http://zone-project.org/model/sources#instagram/hashtag> } )))
FILTER (!bif:exists ((select (1) where { ?uri rdf:type <http://zone-project.org/model/sources#instagram/author> } )))
FILTER (!bif:exists ((select (1) where { ?uri rdf:type <http://zone-project.org/model/sources#RSS> } )))


}










select (count(?news) as ?number) ?source {?news <http://purl.org/rss/1.0/source> ?source} GROUP BY ?source ORDER BY DESC(?number)

