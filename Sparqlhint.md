DELETE {?a <http://zone-project.org/model/plugins/ExtractArticlesContent#result> ?b} where {?a <http://zone-project.org/model/plugins/ExtractArticlesContent#result> ?b.  ?a <http://purl.org/rss/1.0/pubDateTime> ?date. FILTER(xsd:decimal(?date) < 1376000897000)}  LIMIT 100000

select count(?a) where {?a <http://zone-project.org/model/plugins/ExtractArticlesContent#result> ?b.  ?a <http://purl.org/rss/1.0/pubDateTime> ?date. FILTER(xsd:decimal(?date) < 1376000897000)}  LIMIT 100000



Request in order to add triples for hashatags when they contains UpperCase and are not already copied

insert {?concept <http://zone-project.org/model/plugins/twitter#hashtag> ?tagl.}  
WHERE { 

?concept <http://zone-project.org/model/plugins/twitter#hashtag> ?tagB.
{select ?concept, ?tag, iri(LCASE(str(?tag))) AS ?tagl WHERE { ?concept <http://zone-project.org/model/plugins/twitter#hashtag> ?tag .FILTER( str(?tag) != LCASE(str(?tag))) }}

FILTER(?tagB != ?tagl)

 }LIMIT 100000


delete tags with upper case
insert {?concept <http://zone-project.org/model/plugins/twitter#hashtag> ?tagl.}  
WHERE { 

?concept <http://zone-project.org/model/plugins/twitter#hashtag> ?tagB.
{select ?concept, ?tag, iri(LCASE(str(?tag))) AS ?tagl WHERE { ?concept <http://zone-project.org/model/plugins/twitter#hashtag> ?tag .FILTER( str(?tag) != LCASE(str(?tag))) }}

FILTER(?tagB != ?tagl)

 }LIMIT 100000
