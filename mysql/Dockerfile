FROM mysql:8.0
COPY db/schema.sql /docker-entrypoint-initdb.d/01-schema.sql
COPY db/master-data.sql /docker-entrypoint-initdb.d/02-master-data.sql
COPY db/app-user.sql /docker-entrypoint-initdb.d/03-app-user.sql
