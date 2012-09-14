# How to upgrade our highly customized OJS code when a new OJS release comes out

1. Start on dev as subi
2. Create a new eschol-ojs branch
git branch NAME
git checkout NAME
git branch #should show the name of your branch
## Update submodule first
3. Go into lib/pkp
create a new branch
git branch NAME
git checkout NAME
git  branch #should show the name of your branch

4. Get PKP's code
lib/pkp/.git/config should have this entry 

[remote "pkp_origin"]
    fetch=
    url = 

5. Looking at github.com/pkp/pkp-lib/tags
go to branch master
click on tags
get the TAG name of the release you want
subi:lib/pkp% git fetch pkp_origin #get the code)
subi:subi:lib/pkp% git merge [TAG] #merges the code 
subi:subi:lib/pkp% git status #shows the list of actions
subi:subi:lib/pkp% git diff
subi:subi:lib/pkp% git mergetool