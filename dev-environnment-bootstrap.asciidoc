<pre>
cat dev-env-bootstrap.sh 

#!/bin/bash

#
# Berrymuch 2020
#

# Bootstrap build environnment using BlackBerry SDK and Docker

which docker > /dev/null || exit 1
which wget   > /dev/null || exit 1
which make   > /dev/null || exit 1

wget https://raw.githubusercontent.com/BerryFarm/berrymuch/master/Makefile
wget https://raw.githubusercontent.com/BerryFarm/berrymuch/master/Dockerfile

make shell

</pre>