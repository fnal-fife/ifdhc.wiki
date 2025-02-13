# Releasing a new ifdhc and/or ifdhc_config version to UPS

These are general vanilla instructions, cribbed from `ups/build_all.sh`.

1.  Make sure version is updated in ifdh_version.h, setup.py, and
    ifdh.cfg.
2.  Commit changes to master branch and tag with the version.
3.  ssh into build machine (pick almost any gpvm from your favorite
    experiment, just make sure it\'s not a special snowflake machine)
    and make a temporary directory
        $ mkdir /tmp/$USER$$
        $ cd /tmp/$USER$$
4.  git clone or download tarball of tagged release
        $ git clone ssh://p-ifdhc@cdcvs.fnal.gov/cvs/projects/ifdhc/ifdhc.git
        $ cd ifdhc
5.  build (not required to release only config)
        $ make all install
6.  test
        $ setup -. ifdhc,ifdhc_config
        $ ifdh cp ...
        $ python
        >>> import ifdh
        >>> ...
7.  publish to fnkits
        $ setup upd
        $ DECLAREBITS=&#39;-4&#39;    # or whatever flavor. see ups/build_node_setup.sh for hints
        $ VERSION=`git describe --tags --match &#39;v*&#39;`
        $ upd addproduct -. $DECLAREBITS ifdhc $VERSION
        ## this publishes a bunch of unnecessary stuff, see below $ upd addproduct -. -0 ifdhc_config $VERSION

    \
    Take note of the values of `$DECLAREBITS` and `$VERSION`, you\'ll
    need these below.
8.  clean up
        cd 
        rm -rf /tmp/$USER$$
9.  publish to common products
        $ ssh products@fifeutilgpmv01.fnal.gov
        -bash-4.2$ . /grid/fermiapp/products/common/etc/setups.sh
        -bash-4.2$ setup ups
        -bash-4.2$ setup upd
        -bash-4.2$ upd install ifdhc $VERSION $DECLAREBITS
        ## see below -bash-4.2$ upd install ifdhc_config $VERSION -0
10. (optional, probably a good idea) declare as test
        -bash-4.2$ ups declare -t ifdhc $VERSION $DECLAREBITS
        -bash-4.2$ ups declare -t ifdhc_config $VERSION -0
11. (optional, probably after some testing) declare as current
        -bash-4.2$ ups declare -t ifdhc $VERSION $DECLAREBITS
        -bash-4.2$ ups declare -t ifdhc_config $VERSION -0
12. (optional, good idea after any change) sync cvmfs
        -bash-4.2$ /grid/fermiapp/cvmfsfermilab/bin/sync-cvmfs common

## Installing to local ups database for testing

Scenario: You are a non-expert and must do an emergency install of a new
ifdhc_config version to UPS

1.  Check out the tagged release you are supposed to release\
    \`\`\`\
    \[dbox\@mu2egpvm01 \~\]\$ mkdir ifdhc_release\
    \[dbox\@mu2egpvm01 \~\]\$ cd ifdhc_release\
    \[dbox\@mu2egpvm01 ifdhc_release\]\$ git clone
    ssh://p-ifdhc\@cdcvs.fnal.gov/cvs/projects/ifdhc/ifdhc.git\
    Cloning into \'ifdhc\'...\
    remote: Enumerating objects: 7222, done.\
    remote: Counting objects: 100% (7222/7222), done.\
    remote: Compressing objects: 100% (2155/2155), done.\
    remote: Total 7222 (delta 4858), reused 6874 (delta 4611)\
    Receiving objects: 100% (7222/7222), 1.08 MiB \| 0 bytes/s, done.\
    Resolving deltas: 100% (4858/4858), done.\
    \[dbox\@mu2egpvm01 ifdhc_release\]\$ cd ifdhc\
    \[dbox\@mu2egpvm01 ifdhc\]\$ git checkout -b branch_v2_6\_1b
    v2_6\_1b\
    Switched to a new branch \'branch_v2_6\_1b\'\
    \`\`\`
2.  set up a local ups repository\
    \`\`\`\
    \[dbox\@mu2egpvm01 ifdhc\]\$ mkdir local_ups\
    \[dbox\@mu2egpvm01 ifdhc\]\$ cd local_ups\
    \[dbox\@mu2egpvm01 local_ups\]\$ wget
    \'https://fnkits.fnal.gov/cgi-bin/updxfr.cgi?operation=download&amp;dir=products/bootstrap/v3_0/ups_bootstrap_traditional_v6_0\_7_Linux64bit%2b2.6-2.12.tar.gz\'
    -O ups.tgz\
    \[dbox\@mu2egpvm01 local_ups\]\$ tar xzf ups.tgz\
    \[dbox\@mu2egpvm01 local_ups\]\$ . etc/setups.sh\
    \[dbox\@mu2egpvm01 local_ups\]\$ setup upd\
    \[dbox\@mu2egpvm01 local_ups\]\$ ups active\
    Active ups products:\
    upd v6_0\_1 -f NULL -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    ups v6_0\_7 -f Linux64bit+2.6-2.12 -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    \`\`\`
3.  install ifdhc and ifdhc_config in local ups repository (so you have
    something to compare against if the new one installs incorrectly)\
    \`\`\`\
    \[dbox\@mu2egpvm01 local_ups\]\$ upd list -aK+ ifdhc\
    "ifdhc" "v2_2\_0" "Linux64bit+3.10-2.17" "python26" ""\
    "ifdhc" "v2_2\_0" "Darwin64bit+15.6.0" "python26" ""\
    "ifdhc" "v2_2\_0" "Darwin64bit+15.6.0" "e14" ""\
    "ifdhc" "v2_2\_0" "Darwin64bit+15.6.0" "" ""\
    . . . .\
    "ifdhc" "v2_6\_1" "Linux64bit+3.10-2.17" "python27" ""\
    "ifdhc" "v2_6\_1" "Linux64bit+3.10-2.17" "" ""\
    "ifdhc" "v2_6\_1" "Linux64bit+3.10-2.17" "python36" ""\
    "ifdhc" "v2_6\_1" "Linux64bit+2.6-2.12" "" ""\
    \[dbox\@mu2egpvm01 local_ups\]\$ upd install ifdhc v2_6\_1 -f
    Linux64bit+2.6-2.12\
    informational: installed cigetcertlibs v1_1.\
    Listing
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db/../prd/cigetcert/v1_18_1/Linux64bit-3-10-2-17/python
    ...\
    Compiling
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db/../prd/cigetcert/v1_18_1/Linux64bit-3-10-2-17/python/cigetcert.py
    ...\
    informational: installed cigetcert v1_18_1.\
    informational: installed kx509 v3_1\_1.\
    informational: installed cpn v1.7.\
    informational: installed ifdhc_config v2_4\_5.\
    informational: installed ifdhc v2_6\_1.\
    WARNING: product cigetcertlibs not in local dependency list\
    Execute the following to resolve chains:\
    ups declare -f Linux64bit+3.10-2.17 -q "" -g current cigetcert
    v1_18_1 -z /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    ups declare -f NULL -q "" -g current kx509 v3_1\_1 -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    ups declare -f NULL -q "" -g current cpn v1.7 -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    ups declare -f NULL -q "" -g current ifdhc_config v2_4\_5 -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    upd install succeeded.\
    \[dbox\@mu2egpvm01 local_ups\]\$ ups list -aK+\
    "cigetcert" "v1_18_1" "Linux64bit+3.10-2.17" "" ""\
    "cigetcertlibs" "v1_1" "Linux64bit+3.10-2.17" "" ""\
    "cpn" "v1.7" "NULL" "" ""\
    "ifdhc" "v2_6\_1" "Linux64bit+2.6-2.12" "" ""\
    "ifdhc_config" "v2_4\_5" "NULL" "" ""\
    "kx509" "v3_1\_1" "NULL" "" ""\
    "upd" "v6_0\_1" "NULL" "" "current"\
    "upd_libs" "v5_8\_8" "Linux64bit+2" "" "current"\
    "upd_libs" "v5_10_1" "Linux64bit+2.6-2.12" "" "current"\
    "ups" "v6_0\_7" "Linux64bit+2.6-2.12" "" "current"\
    \[dbox\@mu2egpvm01 local_ups\]\$ ups declare -c ifdhc v2_6\_1\
    \[dbox\@mu2egpvm01 local_ups\]\$ ups declare -c ifdhc_config
    v2_4\_5\
    \[dbox\@mu2egpvm01 local_ups\]\$ setup ifdhc\
    \[dbox\@mu2egpvm01 ups\]\
    \[dbox\@mu2egpvm01 local_ups\]\$ ups active\
    Active ups products:\
    ifdhc_config v2_4\_5 -f NULL -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    ifdhc v2_6\_1 -f Linux64bit+2.6-2.12 -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    upd v6_0\_1 -f NULL -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    ups v6_0\_7 -f Linux64bit+2.6-2.12 -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    \`\`\`
4.  install the new tagged release of ifdhc_config into the local_ups
    repo\
    \`\`\`\
    \[dbox\@mu2egpvm01 local_ups\] cd ../ups\
    \[dbox\@mu2egpvm01 ups\]\
    \[dbox\@mu2egpvm01 ups\]\$ ./install_ifdhc_config.sh
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db v2_6\_1b\
    \[dbox\@mu2egpvm01 ups\]\$ ups list -aK+ ifdhc\
    "ifdhc" "v2_6\_1" "Linux64bit+2.6-2.12" "" "current"\
    \[dbox\@mu2egpvm01 ups\]\$ ups list -aK+ ifdhc_config\
    "ifdhc_config" "v2_4\_5" "NULL" "" ""\
    "ifdhc_config" "v2_6\_1b" "NULL" "" "current"\
    \[dbox\@mu2egpvm01 ups\]\$ unsetup ifdhc_config\
    \[dbox\@mu2egpvm01 ups\]\$ setup ifdhc_config\
    \[dbox\@mu2egpvm01 ups\]\
    \[dbox\@mu2egpvm01 ups\]\$ ups active\
    Active ups products:\
    ifdhc_config v2_6\_1b -f NULL -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    ifdhc v2_6\_1 -f Linux64bit+2.6-2.12 -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    upd v6_0\_1 -f NULL -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    ups v6_0\_7 -f Linux64bit+2.6-2.12 -z
    /nashome/d/dbox/ifdhc_release/ifdhc/local_ups/db\
    \[dbox\@mu2egpvm01 ups\]\$\
    \`\`\`
