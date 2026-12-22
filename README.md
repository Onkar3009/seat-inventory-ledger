# Seat inventory ledger

Project 2 of 6 · [Previous exercise](https://github.com/Onkar3009/workshop-catalogue) · [Complete implementation guide](https://github.com/Onkar3009/workshop-catalogue/blob/main/MANUAL.md)

Use JDBC to show exactly where a seat is deducted. Read Ledger.java and the Flyway migration. Run the following against a disposable test database. The rollback test forces the insert to fail after decrementing capacity.

```powershell
$env:DEMO_PASSWORD = [guid]::NewGuid().ToString()
docker compose up -d --wait db
$env:TEST_DB = 'jdbc:postgresql://localhost:55432/postgres'
$env:SPRING_DATASOURCE_URL = $env:TEST_DB
$env:SPRING_DATASOURCE_USERNAME = 'postgres'
$env:SPRING_DATASOURCE_PASSWORD = $env:DEMO_PASSWORD
.\mvnw.cmd clean verify
java -jar target/workshop-catalogue.jar ledger import fixtures/catalogue-v1.json
java -jar target/workshop-catalogue.jar ledger list
```
Use the printed workshop ID with ledger book S1 ID key1. Repeat that command and compare IDs. The ledger queues events for later processing. This standalone exercise has no consumer.

Requires Java 21 and Docker Desktop. Stop with docker compose down. Keep the same password when reusing a volume.