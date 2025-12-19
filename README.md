# Getting started

SQLite creates and uses temporary files. See [here](https://www.sqlite.org/tempfiles.html). This can cause unforseen 
consequences when handling large files, in particular on linux based systems. This package has a simple, single 
function which creates and overwrites a custom temporary directory for (R)Sqlite.

**NOTE**: for "cloud" services, where files are written over network disk, there is a major caveat to this. Although this may solve
potential issues with "space", an advantage of the default `/tmp` is it is much more performant. Using this may solve "space" issue,
but at the cost of speed. Ideally, `/tmp` (or `C:` or similar) should be increased in space rather than changing to a location in network disk

```r
remotes::install_github("LAMaglan/RSQLiteTmpDir")
```

Load the package

```r
library(RSQLiteTmpDir)
```


The single function in the package (read the docs):

```r
create_rsqlite_tmp()
```
