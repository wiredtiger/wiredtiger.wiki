Building a WiredTiger release package is straightforward.

You need:

* a clone of the github tree, using either git or Mercurial
* up-to-date installs of the build toolchain (GNU autoconf, automake and libtool; doxygen, npm and python)
* a version of `tar` that understands `j` and `--exclude` arguments (modern bsdtar and GNU tar are both fine).

Then:

1. Ensure that you are working on the develop branch.

1. Ensure that all relevant API changes are mentioned in the upgrading documentation. With Git I use:
    ```
    git diff master develop src/include/wiredtiger.in
    ```
   Upgrade documentation is at `src/docs/upgrading.dox`

1. if required, bump the version by editing `RELEASE_INFO` and running `s_all -f`.

1. if required, update the `NEWS` file with the changelog since the last release.
    
    With Git I add:
    ```
    rel-log = !sh -c 'git log develop...master --grep=\"Merge pull\" --merges --date=short --pretty=format:\"%h  %b\" | sed -e \"s/\\(WT-[0-9]*\\) /\\1: /g\" | sed -e \"s/\\(SERVER-[0-9]*\\) /\\1: /g\" '
    ```
    To my .gitconfig file, and then run ``git rel-log`` from within a WiredTiger tree. Then manually edit the results to be in the correct format.

1. Edit the landing page in `src/docs/top/main.dox`, generate and copy it into place:
    ```
    cd dist && sh s_docs -l
    cp ../docs/top/* /path/to/wiredtiger.github.com
    ```
1. Rebuild the `wtstats` tool template file (requires npm)
    ```
    cd dist && sh s_wtstats
    ```

1. Commit any changes (a local commit is sufficient).

1. Cut a release:
    ``` 
    cd dist && sh s_release
    ```
    
    This will cut a release as of the latest commit in your current tree.  Uncommitted changes will not be included in the release.  The release package will be written to `../releases/wiredtiger-X.Y.Z.tar.bz2`.

1. Sanity check the release by unpacking, then running `./configure && make check`

1. If required, tag the tree.  With Mercurial, that is `hg tag X.Y.Z`, with Git `git tag X.Y.Z`.

1. Push changes to github.  You also need to push the new tag `git push --tags` if using git to create a tag.

1. Update the `master` branch.  With git, this is:
    
    ```
    git checkout develop && git pull origin develop && git checkout master && git pull origin master && git merge develop && git push origin master
    ```

1. Update the wiredtiger.github.com tree with the new release package and documentation.

    ```
    cd wiredtiger/dist
    sh s_release_docs
    cd /path/to/wiredtiger.github.com
    git push origin
    ```

**Take care with this step** - it can get confused when updating the landing page version strings, especially when bumping major releases. Sanity check the changes in wiredtiger.github.com prior to pushing.

1. Update https://github.com/wiredtiger/wiredtiger/releases, copy/paste the release notes, upload the tarball.
1. Announce the release on the [Google Group's wiredtiger-users list](https://groups.google.com/forum/?fromgroups#!forum/wiredtiger-users).
1. Announce the release on the WiredTiger "announce" list.
1. Announce the release on the [WiredTiger Facebook page](https://www.facebook.com/WiredTigerInc) page.
1. Bump patch number in RELEASE file on develop branch, run dist/s_all, commit and push result.
1. Create a new version number for the WiredTiger project in [JIRA](https://jira.mongodb.org/browse/WT/?selectedTab=com.atlassian.jira.jira-projects-plugin:versions-panel). Move all outstanding unresolved tickets marked with the previous release version to the new version. Mark the released version as "released" in JIRA via the manage versions page.
1. Create a new JIRA ticket titled "MongoDB changes for WiredTiger X.X.X" where X.X.X is the new release number.