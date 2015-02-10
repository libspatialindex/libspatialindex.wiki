## Setup

`git clone https://github.com/libspatialindex/libspatialindex.git`

`export AM_LDFLAGS=-static` (get around libtool wrappers, particularly on OSX)

`autogen.sh`

`./configure --enable-debug=yes`

`make`

Test;

`cd test/rtree/test1`

`./run`

## Valgrind

Install Valgrind - http://valgrind.org/

On Yosemite `brew install --HEAD valgrind`

Run test1 (above) to set up the data files.

## Configure Logging

`valgrind --leak-check=full --show-reachable=yes --error-limit=no --gen-suppressions=all --log-file=minimalraw.log ../RTreeLoad data tree 20 10NN`

Use this [gist](https://gist.github.com/normanb/a0b5623f61c89e90bd87) to parse the output as follows

./parse_valgrind_suppressions.py parse --input minimalraw.log

Examine the suppression file (default: minimal.supp) to create wildcards or include errors.

### Load

Run the test again as follows

`valgrind --leak-check=full --show-reachable=yes --error-limit=no --suppressions=./minimal.supp --gen-suppressions=all --log-file=rtreeload.log ../RTreeLoad data tree 20 10NN`

Log file is now rtreeload.log

### Query

### Exhaustive Search
