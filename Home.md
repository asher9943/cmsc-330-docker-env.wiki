# Welcome to the cmsc-330-docker-env wiki!

### There are a variety of development tools that come together to make this environment. The different sections will explain how they work and link to various materials that will allow to you get started.

## Summary: 
* Docker - Docker enables containerization of development environments. The `Dockerfile`, under `environment/` specifies an environment build.
* Docker compose - Docker compose enables the environment to be quickly run and linked with important externals such as your code. This process is specified by `docker-compose.yml`.
* VSCode - VSCode is a powerful IDE with a variety of extensions that can aid development. Importantly, it can be linked with a docker container to use that isolated environment.

## Quick start:
1. `git clone` your project(s) under `projects/` (REQ: git on host system)
2. `docker compose build` to create the `cmsc-330-env` image (REQ: docker-cli installed on host system)
3. `docker compose up -d` to run the `cmsc-330-testing` service as a background process
4. optionally, `docker compose run` can be used to launch a shell inside the container

The environment is now running. VSCode and/or a shell can now be used to interact with it.

When finished, use `docker compose down` to bring the environment back down. `docker container prune` may be necessary to clean up stopped containers.