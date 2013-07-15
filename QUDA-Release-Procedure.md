# QUDA Release Procedure

Perform the following steps in order when releasing a new version of QUDA:

* Update `QUDA_VERSION_*` at the top of include/quda.h.

* Update NEWS file with any relevant changes, new version number, and date.

* Update README file with new version number and date.

* Check that the parameters and volumes in the test programs are set to
reasonable values that should work on most devices (e.g., set cuda_prec
to single, and keep memory requirements under 512 MB).

* Commit changes and push.

* Tag the branch as follows (replacing "0.4.0" as appropriate):

        git tag -a v0.4.0 -m 'Release 0.4.0'
        git push origin v0.4.0

* Perform a `git archive master | tar xv` into a new directory
(replacing "master" with the relevant branch name when doing a point
release).

* Remove the .gitignore file.

* Rename the directory to quda-\<version\> (e.g., quda-0.4.0), and tar it
up as quda-\<version\>.tar.gz.

* Within the "gh-pages" branch of the "downloads" repo, copy the tarball
to the "quda" subdirectory, and update index.html with a link.  The
updates should be visible at http://lattice.github.com/downloads/quda
after you push.

* Update the QUDA webpage by editing index.html in the gh-pages branch
of the main "quda" repo.  At a minimum, change the version number,
release date, and link to the tarball.  Also replace the NEWS and
README files in quda-latest/ with new versions.

* Update the doxygen reference, if desired.  See the [instructions](https://github.com/lattice/quda-ref/blob/master/README) in the quda-ref repository.