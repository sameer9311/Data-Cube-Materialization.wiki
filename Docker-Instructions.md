The following instructions mention the steps taken to create a docker image of the the application and the steps to maintain it.

# Building Docker Image

First of all, pull the official Ubuntu 14.04 image from the docker hub. Run this command on the host machine (assuming docker is already installed on the host machine). If docker is not installed on your host machine, your follow the instructions [here on official site](https://docs.docker.com/engine/installation/linux/ubuntulinux/). <br />

``` root@host-PC:~$ docker pull ubuntu:14.04 ```

## Running the Image

Now run the image on host using the following command: <br />
``` root@host-PC:~$ docker run -t -i ubuntu:14.04 /bin/bash ```

This connects to the terminal of the docker container running the image where we can start installing required dependencies.

## Install Java 7
Once inside the docker container, you can install JAVA using the following commands:
```
root@c267f0980dff:/# sudo apt-get update  
root@c267f0980dff:/# sudo apt-get install default-jre   
root@c267f0980dff:/# sudo apt-get install default-jdk  
root@c267f0980dff:/# export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64  
```
## Install Spark 

1) Download .tgz file of **"spark 1.6.1 pre bulit with hadoop 2.6"** from the [official site](http://spark.apache.org/downloads.html) manually from browser on host machine.

2) `cd` to the folder where the .tgz is downloaded and extract the .tgz file into a folder called **spark**  
``` root@host-PC:~/Downloads$ tar xvzf spark-2.6.1-hadoop.tar.gz ```    

3) Copy the .tgz file from host to Docker image. Copy the folder into **/usr/local/** in the Docker container. Open a new terminal instance on host machine and execute:  
```root@host-PC:~/Downloads$ docker cp spark <container_name or id>:/usr/local/ ```  

You can verify Spark installation by running spark shell using `./bin/spark-shell` from **/usr/local/spark**  
` root@c267f0980dff:/usr/local/spark# ./bin/spark-shell `

## Install Maven  
```
root@c267f0980dff:/# apt-get update  
root@c267f0980dff:/# apt-cache search maven  
root@c267f0980dff:/# sudo apt-get install maven  
```

## Install mongoDB
```
root@c267f0980dff:/# sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10  
root@c267f0980dff:/# echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list  
root@c267f0980dff:/# sudo apt-get update  
root@c267f0980dff:/# sudo apt-get install -y mongodb-org  
```

## Create datastore for mongoDB

We need to create a folder which will store all the data of mongoDB. Usually it is **/data/db/** .
```
root@c267f0980dff:/# mkdir data  
root@c267f0980dff:/# cd data  
root@c267f0980dff:/data# mkdir db  
```

These are all the required installations to run the code properly. We will also install some additional programs to help us run and maintain the application.

## Install Git
```
root@c267f0980dff:/# sudo apt-get update  
root@c267f0980dff:/# sudo apt-get install git  
```
## Cloning the code
To get the latest version of the code, we will pull the code from github repository.
```
cd /home  
git clone https://github.com/sameer9311/Data-Cube-Materialization.git  
```  
This pulls all code into **/home/Data-Cube-Materialization** folder

## Running the Code

To run the code, we need the runnable JAR to start the Spark task. `cd` to **/usr/local/spark/** and run: 
```
./bin/spark-submit --class org.sbubmi.datacube.spark.Driver --master local[2] /path/to/jar/jar_name.jar
```


