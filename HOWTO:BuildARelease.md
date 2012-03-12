Building a WiredTiger release package is straightforward.

You need:

* a clone of the github tree, using either git or Mercurial
* up-to-date installs of the build toolchain (GNU autoconf, automake and libtool; doxygen and python)
* a version of `tar` that understands `j` and `--exclude` arguments (modern bsdtar and GNU tar are both fine).

Then:

* if required, bump the version by editing `dist/RELEASE` and running `s_all`.
* if required, update the `NEWS` file with the changelog since the last release.  With Mercurial, I use the output from this then edit manually (removing anything that has no impact on applications):
    
    ```
    hg log -r release: --template '{desc}\n\n'
    ```

* Be sure to commit any changes (a local commit is sufficient).
* Cut a release:
    
    ``` 
    cd dist && sh s_release
    ```
    
    This will cut a release as of the latest commit in your current tree.  Uncommitted changes will not be included in the release.  The release package will be written to `../releases/wiredtiger-X.Y.Z.tar.bz2`.
* Sanity check the release by unpacking, then running `./configure && make check`
* If required, tag the tree.  With Mercurial, that is `hg tag X.Y.Z`
* Push changes to github.
* Update the `release` branch.  With git, this is:
    
    ```
    git checkout master && git pull && git checkout release && git merge master && git push origin release
    ```