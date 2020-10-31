[Original source](https://github.com/fiki574/DDT/blob/master/BuildYourOwnBotnet/Dockerfile_webgui)

To be able to even run the Console Application inside a Docker container, you must first build a Docker image out of the provided source code. The following Dockerfile snippet does exactly that.

```Dockerfile
FROM ubuntu:bionic

WORKDIR /app
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y build-essential git cmake && \
    apt-get install -y python3.6 python3-pip && \
    git clone https://github.com/malwaredllc/byob.git . && \
    rm -rf .github .gitattributes .gitignore .travis.yml LICENSE README.md

WORKDIR /app/web-gui
RUN python3.6 -m pip install pip --upgrade && \
    python3.6 -m pip install wheel && \
    python3.6 -m pip install cmake && \
    python3.6 -m pip install -r requirements.txt

EXPOSE 5000
ENTRYPOINT ["python3.6", "run.py"]
```

The `git clone` in the first `RUN` is not a proper way of building Docker images. Instead, you are advised to remove that line, remove the `git` package installation and add the upper snippet as `Dockerfile` to the appropriate root directory. This is optional step.

**NOTE:**
This image does not support cross-compilation, which is normally done by using the images from [these Dockerfiles](https://github.com/malwaredllc/byob/tree/master/web-gui/docker-pyinstaller1). There is a possibility to add a support for that too, but until then the Python payloads which require Python installation on target machine are the only way of using this effectively.

To build the image with the Dockerfile snippet, run the following command in the appropriate root directory containing the mentioned Dockerfile.
```Shell
docker build -t byob-web:latest .
```

To run the built image as a container in detached mode, simply type the following command:
```Shell
docker run -d -p 5000:5000 byob-web:latest
```
