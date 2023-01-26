# # # Prerequisites

1. Installing docker desktop - https://docs.docker.com/desktop/install/mac-install/
2. Installing postgres on docker
```
docker pull postgres
docker run --net ml-network --name ml-postgres -p 5001:5432 -e POSTGRES_PASSWORD=<custom_password> -d postgres
```
Connect to postgres using username postgres and password <custom_password> on port 5432

3. (For reading) https://aws.amazon.com/s3/ , https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-examples.html
4. (For reading) https://towardsdatascience.com/sqlalchemy-python-tutorial-79a577141a91 , https://docs.sqlalchemy.org/en/14/dialects/postgresql.html