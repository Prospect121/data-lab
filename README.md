# Data Lab (Kafka + Spark + MinIO + Iceberg REST + Trino + Prodi)

## Requisitos
- Docker + Docker Compose

## Inicio rápido
1) Copiar variables:
   cp .env.example .env

2) Levantar:
   docker compose up -d

3) Ver estado:
   docker compose ps

## Pruebas rápidas
### Spark
docker compose exec -it spark-master spark-shell --master spark://spark-master:7077

### Trino + Iceberg
docker compose exec trino trino --execute "SHOW CATALOGS;"
docker compose exec trino trino --execute "CREATE SCHEMA IF NOT EXISTS iceberg.demo;"
docker compose exec trino trino --execute "CREATE TABLE IF NOT EXISTS iceberg.demo.prueba (id INTEGER, nombre VARCHAR);"
docker compose exec trino trino --execute "INSERT INTO iceberg.demo.prueba VALUES (1, 'Alice'), (2, 'Bob');"
docker compose exec trino trino --execute "SELECT * FROM iceberg.demo.prueba;"
