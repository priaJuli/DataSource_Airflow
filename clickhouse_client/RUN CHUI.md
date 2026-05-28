docker run --rm -p 3488:3488 -v ch-ui-data:/app/data -e CLICKHOUSE_URL='http://clickhouse_server:8123' -e CONNECTION_NAME='Local ClickHouse' ghcr.io/caioricciuti/ch-ui:latest
