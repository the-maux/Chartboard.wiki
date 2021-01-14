<img src="https://github.com/the-maux/Chartboard/raw/develop/src/chartboard/docs/ressources/logo-chartboard.svg" width="150" height="150" />   <img src="https://cdn.pixabay.com/photo/2018/05/08/21/29/windows-3384024_960_720.png" width="150" height="150" />

## Problem definition
To use Chartboard on Windows you will need python3.8, Django, and somes dependencies.  
Channels is the librarie used in Django to be able to use websocket.  
Chartboard use websocket to inform the client about new data in case of update  
Unfortunately Channels is not compatible with >= python3.5 on windows :crying_cat_face:   
You can check the issue [#108](https://github.com/the-maux/Chartboard/issues/108) for further information    
Meanwhile, you can use Chartboard with the docker image and update your tiles with curl/postman/script etc  

:whale2: [Official image](https://hub.docker.com/repository/docker/themaux/chartboard)  
The list of images with possibilitis is [here](https://github.com/the-maux/Chartboard/wiki/Docker-Img-Usage)

### Usage
`  $> docker pull themaux/chartboard ` Pull chartboard image  
`  $> docker run -p 8080:8080 themaux/chartboard `   Start & Expose Chartboard on 8080 port

You can still use all [the sensors exemples](https://github.com/the-maux/Chartboard/tree/develop/src/sensors)  
Because they don't use channels has a dependencies, there is no problem  
Full documentation how to use chartboard with docker is [here](https://github.com/the-maux/Chartboard/wiki/Quick-Deploy-&-Install#2-how-to-use-with-docker-whale)