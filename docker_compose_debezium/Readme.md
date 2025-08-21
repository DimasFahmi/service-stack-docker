Run Postgresql Container
1. docker run -d --name my-postgres -v my-postgres-data:/var/lib/postgresql/data -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=testdb -p 1418:5432 postgres:14.18 -c wal_level=logical -c max_replication_slots=10 -c max_wal_senders=10
2. jalankan docker exec -it my-postgres psql -U postgres -d testdb
3. create table dengan
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255),
    created_at TIMESTAMP DEFAULT now()
);

4. check schema dengan \dn dan table yang ada dengan \dt
5. cari hostname postgresql container dengan
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-postgres
6. masukan "database.hostname": "host.docker.internal", di Payload Collection Debezium


