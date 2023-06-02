# Prerequisites

1. Installing docker desktop - https://docs.docker.com/desktop/install/mac-install/
2. Installing postgres on docker
```
docker pull postgres
docker run --name auto-ml-postgres -p 5001:5432 -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=auto-ml-db -d postgres
```

Connect to postgres using username postgres and password <custom_password> on port 5432

3. (For reading) https://aws.amazon.com/s3/ , https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-examples.html
4. (For reading) https://towardsdatascience.com/sqlalchemy-python-tutorial-79a577141a91 , https://docs.sqlalchemy.org/en/14/dialects/postgresql.html
5. Schedulers in python - https://www.geeksforgeeks.org/python-schedule-library/

## Deploying RabbitMQ on Docker

```
docker pull rabbitmq
docker run -d --hostname my-rabbit --name some-rabbit -p 8080:15672 -p 5672:5672 rabbitmq:3-management
```

## Deploying an Object Store service

We are using [Zenko Cloudserver] (https://www.zenko.io/cloudserver/), an S3 compatible object store service.

#### Local installation using docker

To pull the docker image, run the following command:
```
docker pull zenko/cloudserver
```


To run with an in-memory backend, run the following command:

```
docker run -d --name s3server -e S3BACKEND=mem -e SCALITY_ACCESS_KEY_ID=accessKey1 -e SCALITY_SECRET_ACCESS_KEY=verySecretKey1 -e SSL=FALSE -p 8000:8000 zenko/cloudserver
```

To run with a file backend, run the following command:

```
mkdir -m 700 $(pwd)/data
mkdir -m 700 $(pwd)/metadata
docker run -d --name s3server_file \
-v $(pwd)/locationConfig.json:/usr/src/app/locationConfig.json \
-v $(pwd)/authdata.json:/usr/src/app/conf/authdata.json \
-v $(pwd)/data:/usr/src/app/localData -v $(pwd)/metadata:/usr/src/app/localMetadata \
-e S3BACKEND=file \
-e SCALITY_ACCESS_KEY_ID=accessKey1 \
-e SCALITY_SECRET_ACCESS_KEY=verySecretKey1 \
-e REMOTE_MANAGEMENT_DISABLE=1 \
-p 8000:8000 -d zenko/cloudserver
fbedbb8f2d3173839b0df4424be046b8046f98966f5fbfe858f48f344474aac2
```


#### Accessing with AWS S3 CLI

Install AWS CLI from [here](https://aws.amazon.com/cli/)

add the following into *~/.aws/creditials* file

```
[default]
aws_access_key_id = accessKey1
aws_secret_access_key = verySecretKey1
region = us-east-1
```

After this, you can use the AWS CLI to access the local deployment of s3 using **--endpoint=http://localhost:8000** option as follows:

```
aws s3 ls --endpoint-url http://localhost:8000
```

#### For more details refer https://s3-server.readthedocs.io/en/latest/DOCKER.html

# High level architecture

![automl_arch](https://github.com/sej2020/Machine-Learning-Project/blob/docs/automl_arch.png)

Following is the high level workflow we can implement:

1. User visits the webpage and inputs all the details including data upload and submits the form.
2. User is returned with a unique request id.
3. Web service creates a entry for the request with all user entered details in the database.
4. A scheduler is run every X seconds once to look for any new request.
5. As soon as a new request is found, based on the details of the request, appropriate ML models are run.
6. Both raw results and graphical results are stored to be served to the user.
7. Request id is updated in the database to mark its completion.
8. User is notified of the completion.

Steps 1-3 and 8 are handled in the web-service component.
Steps 4-7 are handled in the event handler component of the architecture.

## Event Listener

The Event Listener component is the one that runs the scheduler to see for any new requests. However, we may also want to extend this to deal with other statuses like "partial success/failure", "retry", etc.

## Event Handler

For every status, the event listener will call an appropriate functions called event handlers with all the details which knows how to handle the event. For example, the event handler for "new request" will parse the request details, download the data and run appropriate ML models for the same.

## ML Models

These are functions that contain specific regression/classification model implementations.

## Docker commands to run all services:

```
docker run --network host -d --name webserver -e POSTGRES_PORT=5432 -e TEMP_UPLOAD_DIR="/automl_webserver/uploads" -e TEMP_DOWNLOAD_DIR="/automl_webserver/downloads" -p 8081:8081 madhavankr/automlwebserver
docker run --network host -d --name consumer -e POSTGRES_PORT=5432 -e TEMP_UPLOAD_DIR="/automl_webserver/uploads" -e TEMP_DOWNLOAD_DIR="/automl_webserver/downloads"  madhavankr/automlconsumer
docker run --entrypoint '/bin/sh' -d -p 8080:4200 --name ui madhavankr/automlui -c "ng serve --ssl true --host 0.0.0.0 --disable-host-check"
```
