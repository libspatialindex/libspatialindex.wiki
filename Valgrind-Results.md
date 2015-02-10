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

`valgrind --leak-check=yes --log-file=log.txt ../RTreeLoad data tree 20 10NN`

