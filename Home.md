# Dev wiki
## Standards
### Slice
Slice folder is moved to car-renting-system/shared
## Endpoints
Auth
- 5010: api
- 5011: postgres
- 5012: ice

CarDB
- 5030: api
- 5031: postgres
## Run in developement
Source files ```car-renting-system/shared/scripts/<microservice-name>.bat``` from root directory (/car-renting-system). Where ```<microservice-name>``` is one of: 
- ```auth```
- ```cardb```

Windows example: 
```
.\shared\scripts\auth.bat
```

Linux example (not tested):
```
chmod u+x .\shared\scripts\auth.bat
source .\shared\scripts\auth.bat
```

### Auth
To run tests and application outside docker, you need running postgresql database:
```
docker run -d -p 5011:5432 --name auth-postgres -e POSTGRES_PASSWORD=password postgres
```

### CarDB
To run tests and application outside docker, you need running postgresql database:
```
docker run -d -p 5031:5432 --name cardb-postgres -e POSTGRES_PASSWORD=password -e POSTGRES_DB=cars postgres
```