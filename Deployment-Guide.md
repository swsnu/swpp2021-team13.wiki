# ProbLoom
## Deployment Guide

### Preparation

#### Environment Variables
Please determine the following environment variables and fill it in your bash profile.
```bash
# Setting PROBLOOM_DEPLOY will configure Django to use PostgreSQL instead of SQLite.
export PROBLOOM_DEPLOY=1
# The value of PROBLOOM_SECRET_KEY will be used as SECRET_KEY of Django.
export PROBLOOM_SECRET_KEY=(secret)
# The value of PROBLOOM_DB_PASSWORD will be used as the database password.
export PROBLOOM_DB_PASSWORD=(secret)
```

#### Cloning Repository
```bash
cd
git clone https://github.com/swsnu/swpp2021-team13.git
```

#### Back-End
```bash
cd ~/swpp2021-team13/backend/probloom
# poetry install --no-dev -E deploy # If you don't want to debug
poetry install -E ipython -E deploy
```

### Docker Images
```bash
docker pull python:3.8
docker pull nginx:1.20
docker pull postgres:14
```

#### Docker Containers
First, create a user-defined bridge network.
```bash
docker network probloom-net
```

Then, create a volume for the database.
```bash
docker volume create probloomdb
```

### Deployment

#### Preparation
```bash
cd ~/swpp2021-team13/
git checkout main
git pull
```

#### Back-End
```bash
cd ~/swpp2021-team13/backend/probloom
poetry install
poetry run python manage.py migrate --database localhost
poetry run python manage.py collectstatics # If static files have changed
```

#### Front-End
First, compile the front-end code in your local machine (since building deployment code does not seem to work in EC2 instance).
```bash
cd path/to/frontend/probloom/
yarn build
tar cf deploy.tar.gz build
scp deploy.tar.gz 3.34.29.178:.
```

Then, connect to our EC2 instance and extract the file to our repo.
```bash
cd ~/swpp2021-team13/frontend/probloom
tar xf ~/deploy.tar.gz
```

#### Docker Images
```bash
cd ~/swpp2021-team13/backend/probloom
docker build -t probloom_backend .
cd ../../frontend/probloom
docker build -t probloom_frontend .
```

After creating the images, the original images with the same tag will be orphaned (dangling).
To remove those images, you can execute `docker image prune`.


#### Docker Containers
```bash
# Database
docker run -d --network probloom-net --network-alias db.probloom.xyz -p 5432:5432 -e POSTGRES_PASSWORD=$PROBLOOM_DB_PASSWORD -v probloomdb:/var/lib/postgresql/data --name db_container postgres:14

# Back-end
docker run -d --rm --network probloom-net --network-alias api.probloom.xyz -e PROBLOOM_SECRET_KEY -e PROBLOOM_DB_PASSWORD -e PROBLOOM_DEPLOY -e USER=ubuntu --name backend_container probloom_backend:latest

# Front-end
docker run -d --rm --network probloom-net -p 80:80 -p 8000:8000 -v /var/www/static/probloom:/var/www/static/probloom:ro --name frontend_container probloom_frontend:latest
```
Note that database container is not removed even if it is stopped; you have to manually remove it.

### Container Management

#### See Logs
```bash
docker logs container_name
```

#### Connect to a shell
```bash
docker exec -it container_name /bin/bash
```

### Database Management

#### Interactive
The following works only if PostgreSQL is installed on host.
```bash
psql --username ubuntu probloomdb
```

#### Interactive (Using Docker)
```bash
docker exec -it db_container /usr/bin/env PGPASSWORD=\'$PROBLOOM_DB_PASSWORD\' psql --username ubuntu probloomdb
```

#### Initialize
In the interactive shell, enter the following SQL query. Substitute `$PROBLOOM_DB_PASSWORD` with actual password.
```sql
CREATE USER ubuntu WITH PASSWORD '$PROBLOOM_DB_PASSWORD';
ALTER ROLE ubuntu SET client_encoding TO 'utf8';
ALTER ROLE ubuntu SET default_transaction_isolation TO 'read committed';
ALTER ROLE ubuntu SET timezone TO 'UTC';
CREATE DATABASE probloomdb;
GRANT ALL PRIVILEGES ON DATABASE probloomdb TO ubuntu;
```

#### Create Backup
```bash
docker exec -i db_container /usr/bin/env PGPASSWORD=\'$PROBLOOM_DB_PASSWORD\' pg_dump --username ubuntu probloomdb > ~/backups/db_$(date +%Y-%m-%dT%H).sql
```

#### Reset Database
In the interactive shell, enter the following SQL query.
```sql
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;
```

#### Restore Backup
```bash
cat <backup_file_name>.sql | docker exec -i db_container /usr/bin/env PGPASSWORD=\'$PROBLOOM_DB_PASSWORD\' psql --username ubuntu probloomdb
```

### Miscellaneous

#### Using WSGI without Docker
```bash
uwsgi --wsgi-file probloom/wsgi.py --http :8000 --daemonize ~/probloom_wsgi.log
```
