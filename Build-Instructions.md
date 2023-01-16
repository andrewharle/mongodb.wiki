# Update to new version

Clone the repo and start a python http server to host the source files. 

Uscan doesn't work anymore because of an update to the mongodb site. It is necessary to download the .tar.gz manually because it contains a version.json file.

https://fastdl.mongodb.org/src/mongodb-src-r4.0.28.tar.gz
https://fastdl.mongodb.org/src/mongodb-src-r4.0.28.tar.gz.sig

```sh
gbp clone --verbose https://github.com/andrewharle/mongodb.git
python3 -m http.server 9000

gbp pq import
#Unfortunately, there appears to be a bug in gbp import-orig where the --upstream-signatures=on can't be used
gbp import-orig --sign-tags --keyid=0CDEA3BBE213DA29 --uscan

gbp pq rebase && gbp pq export
gbp dch --snapshot --auto ./debian
```
# How to create quilt patches

Prior to working on the source, create a new branch from a clean source (`dh clean`).

```sh
git branch newpatch && git checkout newpatch
dpkg-source --commit
```
Now one can work on the patches and commit etc.

Then rerun `dpkg-source --commit` to create the patch.

It may be desirable to cherry pick the patch onto another branch.

# Building

```sh
git checkout debian/buster && git merge master
gbp dch --debian-branch=debian/buster --snapshot --auto ./debian
gbp buildpackage --git-ignore-new --git-upstream-tag='v%(version)s' \
--git-builder=DEB_BUILD_OPTIONS=parallel=12 sbuild --chroot=buster-amd64-sbuild \
--host=armhf --profiles=cross --keyid=XXXXXXXXXXXX
```

# Release

```sh
gbp dch --ignore-branch --auto -R --distribution=experimental --git-author
git commit --amend -m "Release w.z.y-z" -S
```



