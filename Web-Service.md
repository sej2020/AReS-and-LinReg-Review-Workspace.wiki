# Prerequisites

1. Installing docker desktop - https://docs.docker.com/desktop/install/mac-install/
2. Installing postgres on docker
```
docker pull postgres
docker run --net ml-network --name ml-postgres -p 5001:5432 -e POSTGRES_PASSWORD=<custom_password> -d postgres
```
Connect to postgres using username postgres and password <custom_password> on port 5432

3. (For reading) https://aws.amazon.com/s3/ , https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-examples.html
4. (For reading) https://towardsdatascience.com/sqlalchemy-python-tutorial-79a577141a91 , https://docs.sqlalchemy.org/en/14/dialects/postgresql.html
5. Schedulers in python - https://www.geeksforgeeks.org/python-schedule-library/


# High level architecture

![automl_arch](https://drive.google.com/file/d/1PmIbv6ZW4REsmu1YKHQv_eZ2dz5qnQ7z/view?usp=share_link)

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
