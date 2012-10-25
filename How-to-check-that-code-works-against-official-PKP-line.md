I want contribute code I've implemented in eschol_ojs back to the official pkp ojs repository. Before I do that, I want to make sure that the code works against their code. 

So I need to checkout OJS 2.4, for example, and test against it. Here's how:

## Checkout the version (tagged commit) you want

From within the ojs repository in a dev installation:

    git branch # list the current local branches

If the version you want to switch to has already been checked out as a branch, great. Switch to it:

    git checkout ojs-stable-2_4

If the version you want has not yet been checked out as a local branch, then do that now:

    git branch -a                                                # list all of the local and remote branches
    git checkout -b ojs-stable-2_4 pkp-origin/ojs-stable-2_4     # for example

OK, so now you have checked out a given version of the OJS code.

## Make sure the pkp-lib submodule is also at the right commit

In the superrepository (ojs):

    git status

This will tell you that there are discrepancies of some sort in the lib/pkp submodule. To figure out which commit git thinks the pkp-lib submodule should be at:

    git submodule

This will show you something like the following:

    -67542cad1b08517498911e6f651ab5e72f691dc8 lib/pkp
    -31a1192887b7ff70a058ead1353f49be7246dccf plugins/importexport/duracloud/lib/DuraCloud-PHP

This tells me that for the current commit in ojs, there is a "pointer" registered for the 67542cad1b08 commit in the pkp-lib submodule. We want to make sure that pkp-lib is at that particular commit, otherwise it might not work with OJS.

    cd lib/pkp
    git checkout 67542cad1b08
    cd ../..
    git status

The discrepancy/change previously seen for lib/pkp should now be gone.

## Apply your patch to this version, test

Details coming...

## Create a patch, issue a pull request to pkp

Details coming...

## Revert back to the eschol line of code

To get back to the eschol_prod branch, cd into the ojs repository, and do the following:

    git checkout eschol_prod
    git update submodule

That should be it.
    
    



