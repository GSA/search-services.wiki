Below are some basic Docker commands. More complete information is available on the [Docker website](https://docs.docker.com/).

# Container management

Create and run the required services in containers:

    $ docker compose up

Stop and remove containers and networks:

    $ docker compose down

Restart a service:

    $ docker compose restart mysql

# General info

View stats on running containers:

    $ docker stats

List containers:

    $ docker compose ps

List images:

    $ docker image ls

List networks:

    $ docker network ls

View Docker disk usage:

    $ docker system df --verbose

# Running commmands in containers

Execute a command in a running container:

$ docker compose exec elasticsearch6 ...

Fire up a bash shell within a container:

$ docker compose exec elasticsearch6 bash

# Housekeeping

Remove stopped containers, dangling images, unused networks, etc.

    $ docker system prune

## Recreate an Elasticsearch cluster

Certain features require an active trial license, which is valid for 30 days. If your license expires, you will need to rebuild your local cluster:

1. Shut everything down:

    `$ docker compose down (or Ctrl-C)`
    
1. Force-remove the relevant Elasticsearch container:

    `$ docker compose rm -f elasticsearch6`
    
1. Remove the relevant Elasticsearch volume:

    `$ docker volume rm search-services_es_6_data`
    
1. Start everything up again:

    `$ docker compose up`
    
1. Verify that a new license has been applied:
```
    $ curl localhost:9200/_license
    {
      "license" : {
        "status" : "active",
        "type" : "trial",
        ...
      }
    }
```
(NB: The Kibana web interface of the locally running Elasticsearch container is usually available at localhost:5601.)

# Troubleshooting

## Container exited with code 137
Exit code 137 indicates that a container was killed after it ran out of memory. This can usually be resolved by increasing the memory allotted to your Docker containers (in Docker Desktop: Preferences > Resources > Advanced).

## Burn it all down and start from scratch

NOTE: The commands below will take quite a while to run. Use only when under extreme duress.

    # Purge data stored in Docker volumes:
    $ docker compose down -v

    # Recreate the images w/o using caches
    $ docker compose build --no-cache 

    # Recreate containers
    $ docker compose up --force-recreate