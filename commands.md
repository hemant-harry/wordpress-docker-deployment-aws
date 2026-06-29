# Docker Commands Used

## Pull Images

```bash
docker pull mysql:8.0
docker pull wordpress:latest
```

## Create MySQL Container

```bash
docker run -d \
--name db \
-e MYSQL_ROOT_PASSWORD=redhat \
-e MYSQL_DATABASE=mydb \
-e MYSQL_USER=hmt \
-e MYSQL_PASSWORD=redhat \
-v /mydata:/var/lib/mysql \
mysql:8.0
```

## Check Running Containers

```bash
docker ps
```

## Inspect Container IP

```bash
docker inspect db
```

## Create WordPress Container

```bash
docker run -d \
--name mywp \
-p 8080:80 \
wordpress:latest
```

## Check Logs

```bash
docker logs db
docker logs mywp
```

## Remove Container

```bash
docker rm -f db
docker rm -f mywp
```

## Verify Persistent Data

Delete the WordPress container and recreate it using the same MySQL data directory (/mydata). The website and data remain available because the database is stored outside the container.