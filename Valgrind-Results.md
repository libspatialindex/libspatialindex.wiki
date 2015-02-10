## Setup

`git clone https://github.com/libspatialindex/libspatialindex.git`

`export AM_LDFLAGS=-static` (get around libtool wrappers, particularly on OSX)

`./autogen.sh`

`./configure --enable-debug=yes`

`make`

## Valgrind

Install Valgrind - http://valgrind.org/

On Yosemite `brew install --HEAD valgrind`

## RTree

### Configure Logging

`cd test/rtree`

`valgrind --leak-check=full --show-reachable=yes --error-limit=no --gen-suppressions=all --log-file=minimalraw.log ./CRTree`

Use this [gist](https://gist.github.com/normanb/a0b5623f61c89e90bd87) to parse the output as follows

./parse_valgrind_suppressions.py parse --input minimalraw.log

Examine the suppression file (default: minimal.supp) to create wildcards or include errors.

Run the test again as follows

`valgrind --leak-check=full --show-reachable=yes --error-limit=no --suppressions=./minimal.supp --gen-suppressions=all --log-file=rtree.log ./CRTree`

Log file is now rtree.log

