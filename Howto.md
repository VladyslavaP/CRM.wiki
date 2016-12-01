## Run locally
* check that MySql is running, has database *crm*, and provides access with *root:root* 
* check, that 80 and 9876 ports are open
* shutdown already running app instance with `curl localhost:9876/shutdown -X POST`
* from app directory execute `mvnw compile spring-boot:run` (Windows) or `./mvnw compile spring-boot:run` (Linux)