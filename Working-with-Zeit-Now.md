
Currently and instance of Nikeza is hosted at https://lc-nikeza.now.sh

## Install Zeit now
```
npm install -g now
```

## Deploying a Docker Container using now

* Option 1. Build and deploy from a Dockerfile. (This doesn't work with multistage builds at the moment). 
  Navigate to the directory that has a Dockerfile and enter the command "now" 

* Option 2. Build and deploy a docker hub image.  
  1 Create a new Dockerfile in any directory add the following line
   FROM lambdacartel/nikeza:latest
  2 save the file 
  3 in the same directory enter the command "now" 
