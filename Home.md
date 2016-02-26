##Setup and installation instruction

#####Assumptions 
This setup instruction assume you've already installed docker and docker-compose _(If you haven't, installation instruction can be found @ [https://docs.docker.com/](https://github.com/) )_.


#####Clone demo app
    $ git clone https://github.com/Tosyn/reflex-demo.git

#####Build docker image
    $ cd reflex-demo
    $ make dbuild           # Go grab some beer, this is going to take a while.

#####Start the container
    $ cd docker
    $ docker-compose up

#####Start playing
    $ docker exec -it docker_reflexDemo_1 bash
    $ git clone https://github.com/reflex-frp/reflex-platform
    $ ./start
#####Check it out
[http://reflex-demo.dev:8282](http://reflex-demo.dev:8282)
