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

Run test1 (above) to set up the data files.

(full details - https://wiki.wxwidgets.org/Valgrind_Suppression_File_Howto#Valgrind_and_suppression_files)

### Load

`valgrind --leak-check=full --show-reachable=yes --error-limit=no --gen-suppressions=all --log-file=minimalraw.log ../RTreeLoad data tree 20 10NN`

Use this [gist](https://gist.github.com/normanb/a0b5623f61c89e90bd87) to parse the output as follows

./parse_valgrind_suppressions.py parse --input minimalraw.log
