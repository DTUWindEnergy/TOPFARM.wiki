

docker run -t -i piredtu/topfarm /bin/bash

Mounting a local directory in the docker container [(see docker help)](https://docs.docker.com/userguide/dockervolumes/):

in MacOSX/Linux:

    ``docker run -t -i -v <abs_path>:/topfarm piredtu/topfarm /bin/bash``

in Windows (only files available in you home directory):

    ``docker run -t -i -v /c/Users/<path>:/topfarm piredtu/topfarm /bin/bash``