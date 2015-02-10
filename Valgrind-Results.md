## Setup

`git clone https://github.com/libspatialindex/libspatialindex.git`

`./configure --enable-debug=yes`

`make`

Test;

`cd test/rtree/test1`

`./run`

## Valgrind

Install Valgrind - http://valgrind.org/

On Yosemite `brew install --HEAD valgrind`

Having run test1 (above) execute

(full details - https://wiki.wxwidgets.org/Valgrind_Suppression_File_Howto#Valgrind_and_suppression_files)

### Load

`valgrind --leak-check=full --show-reachable=yes --error-limit=no --gen-suppressions=all --log-file=minimalraw.log ../RTreeLoad data tree 20 10NN`

`cat ./minimalraw.log | ./parse_valgrind_suppressions.sh > minimal.supp`

