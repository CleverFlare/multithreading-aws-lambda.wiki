# Instructions
there are few easy-to-follow steps that we need to do in order for the system to run properly, the following explains each step:
> **NOTE:** this page assumes you have cloned the repository already.
## 1. Creating and Activating a Virtual Environment
first we run the following command to create the environment:
```
python -m venv [ENV_NAME]
```
the `[ENV_NAME]` is any name you like.
##
now we run the following command to activate the environment:
```
source [ENV_NAME]/bin/activate
```

## 2. Installing The Required Packages and Modules
now to install all the required packages and modules, you'll find a file called `requirements.txt`, this file is like a data source for all the packages and modules needed for the project to work properly, to install the requirements we run the following command:
```
pip install -r requirements.txt 
```

## 3. Running The Scripts
this is the final step, now we'll just run our server and then our testing client,\
first we run the server using the following command:
```
python server.py
```
and then we run the testing client using the following command:\
```
python client.py
```

and that's it! now you have the system running on your local machine, I hope this documentation was sufficiently detailed and easy to understand, if it happened that you noticed something wrong in the documentation or the project, don't hesitate to create an issue on this repository and I'll look into it as soon as possible.