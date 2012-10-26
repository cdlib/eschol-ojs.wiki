I want contribute code I've implemented in eschol_ojs back to the official pkp ojs repository (https://. Before I do that, I want to make sure that the code works against the official PKP code. 

So I need to checkout OJS 2.4, for example, and test against it. Here's how:

## Checkout the version (tagged commit) you want

From within the ojs repository in a dev installation, list the current local branches:

    $ git branch

If the version you want to switch to has already been checked out as a branch, great. Switch to it:

    $ git checkout ojs-stable-2_4

If the version you want has not yet been checked out as a local branch, then do that now:

    $ git branch -a                                                # list all of the local and remote branches
    $ git checkout -b ojs-stable-2_4 pkp-origin/ojs-stable-2_4     # for example

OK, so now you have checked out a given version of the OJS code.

## Make sure the pkp-lib submodule is also at the right commit

In the superrepository (ojs):

    $ git status

This will tell you that there are modifications in the lib/pkp submodule, because the current ojs expects the submodule to be at a particular commit, and the submodule is still at a commit that corresponds to the version we were on before we switched to 2.4. To figure out which commit git thinks the pkp-lib submodule should be at:

    $ git submodule

This will show you something like the following:

    -67542cad1b08517498911e6f651ab5e72f691dc8 lib/pkp
    -31a1192887b7ff70a058ead1353f49be7246dccf plugins/importexport/duracloud/lib/DuraCloud-PHP

This tells me that for the current commit in ojs, there is a "pointer" registered for the 67542cad1b08 commit in the pkp-lib submodule. We want to make sure that pkp-lib is at that particular commit, otherwise it might not work with OJS.

    $ cd lib/pkp
    $ git checkout 67542cad1b08
    $ cd ../..
    $ git status

The discrepancy/change previously seen for lib/pkp should now be gone.

## Apply your change to this version, test.
### Find your fix and copy the (beginning of) the SHA1 hash for that commit. 

You can find your SHA1 in a couple of different ways. The simplest is probably from within your repo on the command line. For example: 

    $ git branch
    $ git checkout eschol_prod    # checkout the branch where your change exists
    $ git log                     # find the commit containing your change; copy the beginning of the SHA1
    [...]
    commit d234ad062e27acf947421c906ad5d08327d03c42
    Author: Lisa Schiff <lisa.schiff@ucop.edu>
    Date:   Mon Jul 9 14:09:19 2012 -0700
    [...]

Github is also pretty nice for finding commits. Either way, what you want is to find the SHA1 in question.

Now, apply the commit you just identified to your local ojs-stable-2_4 branch (see above for how to checkout a given version of the code into a local branch, if you haven't already).

    $ git checkout ojs-stable-2_4
    $ git cherry-pick d234ad062e27ac # you may have conflicts that need merging
    
Test to make sure things work.

### Tidy up your commit as necessary

As [described here](http://pkp.sfu.ca/wiki/index.php/Frequent_git_use_cases#Working_on_BugZilla_Bugs), PKP has certain naming conventions for commits that you should play nice and follow. In particular, include the Bugzilla # between asterisks in your commit message, e.g.:

    *7984* Show archived items on author home pages

If there isn't an existing entry in PKP's Bugzilla, create one. For example: [http://pkp.sfu.ca/bugzilla/show_bug.cgi?id=7984](http://pkp.sfu.ca/bugzilla/show_bug.cgi?id=7984)

## Issue a pull request to PKP
Go to Github cdlib/eschol-ojs
If there is no bugzilla bug, create one.  The bug number needs to be included in the pull request
If there is a link to a forum post, include that in the bug.
(Note git commit -amend lets you modify the commit message to include PKP bug Numbers.  Use carefully.)

Push the modified branch

    $ git push origin ojs-stable-2_4 (origin in our case is eschol-ojs (git remote -v shows you your origin))

Now on github make sure we're on ojs-stable-2_4

Click on "Pull Request"

Push into their ojs-stable-2_4

Put the bug # and description into the comment

Click on "Send Pull Request"

## Revert back to the eschol line of code

To get back to the eschol_prod branch, cd into the ojs repository, and checkout the eschol_prod branch:

    $ git checkout eschol_prod

Again, this should show a 'modification' in the lib/pkp submodule:

    Checking out files: 100% (5853/5853), done.
    M	    lib/pkp
    Switched to branch 'eschol_prod'

So let's update the submodule to be on the right commit again:

    $ git submodule
    -ce55cf2e2a207e9d224e73b8526d6ad73fd34f1f lib/pkp

    $ cd lib/pkp

    $ git checkout ce55cf2e2a207
    Previous HEAD position was 67542ca... *7725* Revert font changes for OJS 2.4.0
    HEAD is now at ce55cf2... Adding journal initials
    
    $ cd ../..
    $ git status
    # On branch eschol_prod
    nothing to commit (working directory clean)
    
    
