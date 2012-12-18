## Dependencies
### rails (web client)
You should have [rails >= 3.2](http://rubyonrails.org/download) installed in order to use the web-client 
### [virtuoso](http://virtuoso.openlinksw.com/) (data store)
[HowToo install virtuoso on fedora](http://wimmics.inria.fr/projects/dbpedia/doc/index.php/D%C3%A9ploiement_de_Virtuoso)

### java (extraction code)
[Download java 1.7](http://www.oracle.com/technetwork/java/javase/downloads/java-se-jre-7-download-432155.html)

## ZONE installation
Retrive the source code:
`git clone git@github.com:descl/ZONE.git`
### ZONE-extractor (extractor)
You need to configure the extractore in `ZONE-extractor/config/zone.properties`
In order to compile the application use (after configurating)
`mvn install`
In order to start the annotation process use
`mvn exec:java -pl ZONE-extractor-start`
### ZONEUR (web-client)
    cd ZeOntologyNewsExtractorUserRunner
    bundle install
    rails s