# Troubleshooting
This page contains the information on the most common issues found while working on the Project.
The first step is to run the following command to ensure all the dependencies are loaded:
```
pnpm install
```

### Docker 
This project requires the user to have Docker and Docker Compose installed. This is not 
done via the pnpm install command. These are two different downloads. 

Whenever changes were made to the database, the database has to be newly seeded.
This requires to open Docker Desktop and delete the xcelerator-d container 
and the xcelerator-demo-app_postgres volume. Both can be accessed via the menu on the left.

Attention:
DO NOT DELETE THE IMAGE IN THE IMAGES SECTION


### .env file
Make sure to have the .env file in the right place, that is in the root folder.
In addition, make sure to have it correctly set up. The content of the .env file should 
look like the .env example file. In addition, you need the Siemens API key, for these 
ask the other devs as these are not published in the repo.


### Seeding the Database
This is the most important step in getting the front and backend to run together.
Prerequisites: Clear Docker, successful pnpm install 
Step 1:
Starting Docker, to get the database running in the background.
```
docker compose up postgres
```
Step 2:
Seeding of the Database, includes running the first command, which migrates the 
scheme to the database:
```
pnpm prisma migrate dev
```
The second command, fills the data into the database 
```
pnpm ts-node prisma/seed.ts
```
Step 3:
Start the backend: 
```
nx run backend:serve
```
Step 4: 
Start the frontend: 
```
nx run frontend:serve
```

Debugging:
To see if the Database is working, run:
```
pnpx prisma studio
```

### Migration error 
In the case the backend is not running, one issue might be too many migration files
in the prisma folder. In that case, you have to delete the files which are to many and 
revert to a previous or other branch.  

### No Facilities are displayed
In case there are no facilities displayed after the Postgres DB is seeded and started 
and the backend is serving. Input the following URL in the browser, this should seed 
the facilities again and the facilities should now be displayed. 
```
localhost:3333/api/facilities/seed
```

 
### Husky install (Fixed in current version)
The first line in the scripts section of the package.json file
used to create an error in previous versions of the repo.
This error was only present when using pnpm install on Windows. 

Fix: 
The line:
```
"prepare": "if [[ $NODE_ENVIRONMENT != \"production\" ]]; then husky install; fi",
```
had to be changed to:
```
"prepare": "husky install",
```
