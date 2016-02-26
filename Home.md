##Setup and installation instruction

#####Assumptions 
This setup instruction assume you've already installed docker and docker-compose _(If you haven't, installation instruction can be found @ [https://docs.docker.com/](https://github.com/) )_.


#####Clone demo app
    $ git clone https://github.com/Tosyn/reflex-demo.git

#####Build docker image
    $ cd reflex-demo
    $ make dbuild            <--- This is going to take a while so you might want to go grab some beer.

#####Start the container
    $ cd docker
    $ docker-compose up

#####Check it out
[http://reflex-demo.dev:8282](https://reflex-demo.dev:8282)

#####Start playing
    $ docker exec -it docker_reflexDemo_1 bash
    $ cd reflex-platform
    $ ./start