Docker + PSQL
=============
Install docker from docker store.

Run **docker-daemon** and pull `postgres` (alpine version in current example) image. In *docker-toolbox* for Windows it can be done like this (in **powershell** only):
```powershell
# iex == InvokeExpression
docker-machine start; docker-machine env | iex
docker pull postgres:alpine
```

Run docker instance:
```powershell
# setup env variables manually
docker run --rm --name my-psql -p 5432:5432 -e POSTGRES_PASSWORD=pass123 -e POSTGRES_USER=user -e POSTGRES_DB=mydb -t postgres:alpine
```
Read more in [documentation](https://store.docker.com/images/postgres).

Then connection to database from python can be done like this (for **peewee**):
```python
from playhouse.pool import PostgresqlDatabase

db = PostgresqlDatabase(
    database="mydb",
    host="localhost",
    port=5432,
    user="user",
    password="pass123",
    autorollback=True
)
```
