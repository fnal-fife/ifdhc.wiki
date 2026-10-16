# New & Improved "ifdh cp" / "ifdh mv"

`ifdh cp [--force=srm|https|xrootd] [-r]  src1 dest1 [ ";" src2 ...  dest2 [ ";" ... ]  ]`\
`ifdh cp [--force=srm|https|xrootd] -f listfile`\
`ifdh cp [--force=srm|https|xrootd] -D [-r]  src1 src2 destdir1 [ ";" src3 src4 ...  destdir2 [ ";" ... ]  ]`

One can also set IFDH_FORCE= in the environment rather than using
---force=

This should do:

\* multiple copies with one lock\
\* transparently use:\
srm --- srmcp \
https -- gfal-cp \
xrootd -- xrdcp \
owned by the user who submitted the grid job)

as appropriate.

ifdh mv

should do the same, but remove the source files when/if the copy is
successful.

Note that using -r with ---force=srm is an error.

Issue: plain cp will copy a source file to a destination
directory, but neither srmcp nor xrdcp will. 
