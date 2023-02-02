Docker is just diet virtual machines, change my mind.

Thinking about it that way is good enough for this application. The [documentation](https://docs.docker.com/) (**dock**umentation? sorry.) is a good starting point for beginners.

Basically, there is a dockerfile that depends build steps for an image. The image is like a disc image, think of the .iso file you would use to install an operating system. But, images are lighter weight and allow you to install custom dependencies.

If you want to build manually, you can use `docker build -t <image-name> environment/`, since that will point to the dockerfile. Feel free to look at the dockerfile; it has comments explaining what I did. Messing with it is good for learning.

Once the image has been built, docker will let you run commands inside the image. Something like `docker run --rm -it <image-name> /bin/bash` to kick off a shell, for instance. This will start a running instance of the image with the command specified, also known as a container. You can do whatever you want inside that container without affecting the host operating system, and when you exit it can be automatically removed. This is the primary advantage of using docker. 

However, in practice you may want to do more complex things, like copying or linking files from your host operating system. Docker compose is a useful tool for that. Once you feel comfortable with the basic functionality of docker, feel free to [[take a look at using compose|Docker compose]] for higher level functionality.