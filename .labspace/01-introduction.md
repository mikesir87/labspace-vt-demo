# Introduction

## Run your first container

Welcome! 🐳

1. Run a container using the `docker run` command:

    ```bash
    docker run -d nginx
    ```

2. See the container running using the `docker ps` command:

    ```bash
    docker ps
    ```

    You should see output similar to the following:

    ```console no-run-button no-copy-button
    CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS     NAMES
    10165bd18b83   nginx     "/docker-entrypoint.…"   16 seconds ago   Up 16 seconds   80/tcp    upbeat_germain
    ```