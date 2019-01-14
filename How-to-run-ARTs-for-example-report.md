To run ARTs for example (demo) report follow these steps:

`docker-compose -f testx.docker-compose.yml build`

`docker-compose -f testx.docker-compose.yml up --abort-on-container-exit`

If you are running tests locally again, be sure to reset named volumes. Issue the following command:

`docker-compose -f testx.docker-compose.yml down --volumes`