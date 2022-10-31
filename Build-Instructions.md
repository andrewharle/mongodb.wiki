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

