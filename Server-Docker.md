## Docker

The server can be run in a docker container. To get the container up and running simply [install docker](https://docs.docker.com/install/), and:

Build the image
```
docker build -t emberhunt_server:latest .
```

Run the container
```
docker run -it -p "22122:22122/udp" emberhunt_server:latest
```