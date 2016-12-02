## Run locally
* check that Postgres is running on the 5432 port, has database *crm*, and provides access with *postgres:postgres* 
* check, that 80 port is open
* kill already running app process
* from app directory execute `mvnw compile spring-boot:run` (Windows) or `./mvnw compile spring-boot:run` (Linux)

## Log in (at the beginning)
* start an app
* run crm_users.sql against *crm* database
* use credentials *test@gmail.com : password*