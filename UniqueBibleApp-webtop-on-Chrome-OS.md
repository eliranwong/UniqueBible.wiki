On Chrome OS, users simply need to set up docker to run Unique Bible App webtop version.

# Set up Docker

Read this useful post: https://dvillalobos.github.io/2020/How-to-install-and-run-Docker-on-a-Chromebook/

# Set up Unique Bible App webtop version

Run in Linux terminal:

> sudo docker run -d --name=uniquebibleapp --security-opt seccomp=unconfined -e PUID=1000 -e PGID=1000 -e TZ=Europe/London -e SUBFOLDER=/ -e KEYBOARD=en-gb-qwerty -p 3000:3000 -v ~/uniquebibleapp-webtop:/config -v /var/run/docker.sock:/var/run/docker.sock --shm-size="1gb" --restart unless-stopped eliranwong/uniquebibleapp

# To run Unique Bible App webtop version

Open "localhost:3000" on a web browser. Please note that the first run normally takes extra few minutes for set up.

# More about Webtop version

https://github.com/eliranwong/uniquebibleapp-webtop
