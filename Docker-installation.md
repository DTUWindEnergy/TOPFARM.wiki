

docker run -t -i piredtu/topfarm /bin/bash

Mounting a local directory in the docker container

docker run -t -i -v $(pwd):/topfarm piredtu/topfarm /bin/bash

docker run -t -i -v %cd%:/topfarm piredtu/topfarm /bin/bash