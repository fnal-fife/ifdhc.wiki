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
handling commands. Also an \[\[Environment Variable Reference\]\]
all of which share the same, light-weight underlying \[\[WebAPI\]\] to
contact their respective web services.

## Obtaining

The software is distributed as [Spack](https://spack.readthedocs.io/) packages, 
and installed in CVMFS at /cvmfs/fermilab.opensciencegrid.org/packages/common and in various experiment
spack CVMFS areas; also as legacy [ups](http://www.fnal.gov/docs/products/ups) products
in  /cvmfs/fermilab.opensciencegrid.org/products/common.

Source is included in the ups products or you can download it from here on GitHub.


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
