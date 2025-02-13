# Wiki

## Overview

\[\[SupportedPlatforms\]\]

\[\[SupportedProtocols\]\]

\[\[NotesOnTimeouts\]\]

\[\[TipsandTricks\]\]

This package is the client libraries for using web-based IF tools.

There is a [Design
note](http://cd-docdb.fnal.gov/cgi-bin/RetrieveFile?docid=4669;filename=IFDH_Design.pdf;version=3)
and an \[\[ifdh commands\]\] reference. as well as sample shell script
source:demo.sh and python script source:demo.py for the basic data
handling commands. Also an \[\[Environment Variable Reference\]\].

There are 4 C libraries bundled with the package:

-   \[\[C Usage\|IFDH\]\] - Intensity Frontier Data Handling and SAMWEB
    interface
-   \[\[BeamsFolders\|IFBEAM\]\] - for accessing the IF beam database
-   \[\[nucondbFolders\|NUCONDB\]\] for conditions database access
-   \[\[numsg\|NUMSG\]\] - for centrally logging messages

all of which share the same, light-weight underlying \[\[WebAPI\]\] to
contact their respective web services.

## Obtaining

The software is distributed as
[ups](http://www.fnal.gov/docs/products/ups) products, installed via
[upd](http://www.fnal.gov/docs/products/upd) and installed upon release
in the product areas of /grid/fermiapp/products/common/db and
/nusoft/app/externals on the Fermilab bluearc file servers.

Source is included in the ups products, or you can use http support in
Git to clone a copy:

    git clone http://cdcvs.fnal.gov/projects/ifdhc/ifdhc.git
    git clone http://cdcvs.fnal.gov/projects/ifdh-art/ifdh_art.git

\
The ifdh_art repository has the [ART
framework](https://sharepoint.fnal.gov/project/ArtDoc-Pub/SitePages/Home.aspx)
interfaces\
to the ifdhc code; currently 3 binary distributions (ifdh, ifdh_art,
ifbeam) and one source distribution (nucondb) are\
built from these repositories.

\[\[ProjectStatus\]\]

  ------------------------ ------------------------ ------------------------------------------- ------------
  WIKI                     Product                                                              
  \[\[ifdh-art:            ART\]\]                  IFDH interface to ART                       
  \[\[ifdh commands        IFDHC\]\]                IFDH CP command reference \[\[New ifdh cp   *old* \]\]
  \[\[ifdhcpn:             CPN\]\]                  CPN regulation of Bluearc access            
  \[\[ifdhcp-itil-ci\]\]   CI for ITIL management                                               
  ------------------------ ------------------------ ------------------------------------------- ------------

## Guides

-   \[\[ifdh v2_x config file\]\]
-   \[\[Using ifdh_fetch and SRM tools interactively\]\]
-   \[\[what about mkdir -p\]\]
-   \[\[Building ifdhc for SciSoft\]\]
-   \[\[Releasing a new ifdhc_config version to UPS\]\]

## Proposals

\[\[Shared File Access\]\]\
\[\[Output staging vi SRM\]\]\
\[\[Output staging initial implementation\]\]\
\[\[Smarter data routing\]\]
