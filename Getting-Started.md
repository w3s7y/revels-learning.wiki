# Installation

## Pre-Reqs
There are a couple of pre-requisite packages you will need in order to run this project.
Please download the latest version of Git, Docker and docker-compose and install them to the machine you wish to run this project on. 

[Git Downloads Page](https://git-scm.com/downloads)

[Docker Downloads Page](https://www.docker.com/community-edition#/download)

[Docker Compose Downloads Page](https://docs.docker.com/compose/install/) 

## Install
Once these pre-requisites are met, please open a terminal and run the following code:
```
git clone git@github.com:w3s7y/revels-learning.git
cd revels-learning
```
From here, edit the docker-compose.yaml file and update the volumes paths with the paths to the cloned code. 

In the postgres block, edit the first volume (the data directory) to a *empty* folder on your local machine.  Protect this folder as it is the postgresql root data directory. 
```
- /home/user/postgresqldata:/var/lib/postgresql/data
```
The bit to the left of the ':' is the local folder on your machine, the right of the ':' is where it will be mounted in the container (leave this alone!)

Next up in the python block is to sort out the mount for the code, similar to above enter the current directory path (should be called revels-learning) to the volume piece of code: 
```
- /home/user/revels-learning:/data
```
This as above should be updated with the path to the cloned repository on your local machine (leave :/data on the end)

Write and Quit from editing this file, now start the containers!
```
docker-compose up -d
```

## Verify Install
Once the above has been performed, you may want to verify the installation has successfully completed by running `docker ps` and checking for 2 running containers named:
* revelslearning_python_1
* revelslearning_postgres_1

# Data Load
When you first clone and startup this project, the database will be empty and we need to perform the initial data load (note only complete this step once!) 

Luckily, we have automated this and to perform data load simply execute:

```
docker exec -i revelslearning_python_1 pyt/bootstrap.py do-initial-dataload
```

This will connect to the python container and execute the bootstrap.py script and tell it to perform the initial data load.  This will then: 
* Scan for the latest SQL dump file in /data/psql/
* Load that dump file into memory
* Open a database connection (as postgres user) using code in /data/pyt/dbase.py
* Re-Execute the SQL dump to populate the database

# Model Building
Please see the Model Building In Depth pages for information on how to build the models yourself.  However for quick and dirty model building...

```
docker exec -i revelslearning_python_1 pyt/bootstrap.py do-train-model
```

This will connect to the python container and execute the bootstrap.py script and tell it to perform the model training.  This will then:
* Use the code in preprocessing.py and dbase.py to retrieve the revels data into memory
* Using the sklearn module, train and validate multiple machine learning models and save the models into ephemeral storage in the container.
* Report on the model training and validation results.

# Looking at the results 
Please see Looking at results pages for more in depth content.  However if you are in a hurry, you can execute the below code to get a textual representation of the results:

```
docker exec -i revelslearning_python_1 pyt/bootstrap.py do-show-results
```

This will connect to the python container and execute the bootstrap.py script and tell it to show a textual representation of the data (statistics).  This will then:
* Load the ephemeral state files left over from do-train-model
* Report statistical results on all variables in the model
* Report on estimated model accuracy

# Predicting future revels
This is the main aim of the project, to give a capability to predict the type of an unknown revel.  Once the model has been trained you can achieve this by asking it to predict a new observation.

```
docker exec -it revelslearning_python_1 pyt/bootstrap.py do-predict-revel
```

This will connect to the python container and execute the bootstrap.py script and tell it to perform the interactive prediction.  This will then:
* Load the preferred (most accurate) model into memory from ephemeral state
* Use the models methods and the database code to predict and report on the given sample. 
* It will return a table with it's confidence level in the sample being each type.
