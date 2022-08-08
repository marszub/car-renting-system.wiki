# Dev wiki
## Standards
### Slice
Slice folder is moved to car-renting-system/shared
## Endpoints
Auth
- 5010: api
- 5011: postgres
- 5012: ice
## Run in developement
Source car-renting-system/shared/scripts/compose.sh from root directory (/car-renting-system). 

Windows: 
```shell
car-renting-system> .\shared\scripts\compose.bat
```

Linux (not tested):
```
car-renting-system> chmod u+x .\shared\scripts\compose.bat
car-renting-system> source .\shared\scripts\compose.bat
```

### Auth
To run tests and application outside docker, you need running postgresql database:
```
docker run -d -p 5011:5432 --name auth-postgres -e POSTGRES_PASSWORD=password postgres
```