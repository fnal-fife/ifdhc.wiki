# ProjectStatus

### Goals

Provide a layer for IF experimenters to use for data handling, so that\
we can

-   make local vs. remote usage (i.e. CPN vs SRMcp) transparent
-   add logging
-   change usage as needed
-   document how we recommend they do things

### Designed

Swiss army knife client toolset:

-   Uses
    -   samweb client
    -   utility data calls
    -   message logging
    -   nucondb client lib
    -   ifbeam client lib
-   Interfaces
    -   Command line
    -   python api
    -   c api
    -   ART Services
    -   (others? -\> SWIG)

### ifdhc product

-   First major release (v1_0\_rc1) cut
-   Encouraging testing
    -   jobsub / datatet-dag working
    -   minerva - tice --- adding ifdh python calls to their production
        scripts
    -   nova - testing for production
-   easy to add new sam-web tools
-   possible add ons:
    -   command line nucondb?
    -   command line ifbeam?

### Issues

-   sam-web url\'s
    -   ~~just have to know~~
    -   could be computable?
        -   http://samweb.fnal.gov:8480/sam/\$EXPERIMENT/api
        -   http://samweb.fnal.gov:8480/sam/\$EXPERIMENT/dev/api
    -   ~~experiment qualifier to product setup?~~
-   Data copy in/out
    -   see \[\[New ifdh cp\]\]
