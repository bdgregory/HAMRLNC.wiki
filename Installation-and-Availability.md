** Docker Distribution
HAMRLNC is primarily provided as a docker image and we highly recommend running HAMRLNC via docker. If you are not familiar with container technology and would like to learn the basics, please check out [CyVerse Container & Cloud Native Camp Documentation](https://cc.cyverse.org/). It is open source. Dig in! Please see this [page](https://docs.docker.com/engine/install/) for direction on how to install docker on your computer if you don't already have it installed.
To run HAMRLNC on your unix based OS, you need to first pull the pipeline's [docker image](https://hub.docker.com/r/chosenobih/hamrlnc/tags) to your computer or build the pipeline's docker image using the [Dockerfile](https://github.com/harrlol/HAMRLNC/blob/main/Dockerfile) in the pipeline repo

Pull HAMRLNC docker image. This should take a few minutes depending on your internet speed.
```
docker pull chosenobih/hamrlnc:v0.02
```

After pulling the image, run the code below to be sure that you now have the image on your computer
```
docker image ls
``` 
![HAMRLNC_docker](https://github.com/user-attachments/assets/902b0b20-1b31-4bec-a68f-d17415ad01f6)


Print the help function of HAMRLNC
```
docker run \
  --rm -v $(pwd):/working-dir \
  -w /working-dir chosenobih/hamrlnc:v0.02 \
  -h
```

Alternatively, HAMRLNC can also be run on a server without docker. Please see the [for_server](https://github.com/harrlol/HAMRLNC/tree/main/for_server) directory in the pipeline repo for a step-by-step guild.