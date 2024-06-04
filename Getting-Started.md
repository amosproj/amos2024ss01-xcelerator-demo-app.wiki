# Prerequestries

### NX
Make sure you have NX installed globally. Otherwise you will always have to use ```npx nx``` to execute commands in the workspace.

```
npm i -g nx
```

We also recommend installing the [NX-Console Extension](https://nx.dev/getting-started/editor-setup). It allows you to easily navigate through all the commands in our project so you don't have to memorize all the commands or search through the docs. 

### Backend
If you want to send HTTP-Requests, we recommend using tools such as [Postman](https://www.postman.com/) or [Thunder Client](https://www.thunderclient.com/)

Make sure, you have set up the [Environment Variables](https://github.com/amosproj/amos2024ss01-xcelerator-demo-app/blob/develop/.env.example) under  ```apps/backend/.env``` in your local repository. Otherwise, you might get some error messages when executing the backend application. 

### Other

Please make sure that [Node.js](https://nodejs.org/) (version >= 16) is installed on your operating system.

# General

### pnpm
If you have not installed pnpm, you can install it globally:
```
npm install -g pnpm
```

### Dependencies

To install the dependencies, run:
```
pnpm install
```
In case you have the wrong version of pnpm installed you can start cmd as admin and run the following commands:
```
corepack enable
corepack prepare pnpm@8.15.1 --activate
```

Should it still fail (probably because of windows), try changing the following line in package.json:
```
"prepare": "if [[ $NODE_ENVIRONMENT != "production" ]]; then husky install; fi",
// change it to
"prepare": "husky install",
```

### Prettier
To format all files in the current directory and its subdirectory , run

```
npx prettier . --write
```

# Running tasks

To execute tasks with Nx use the following syntax:

```
nx <target> <project> <...options>
```

You can also run multiple targets:

```
nx run-many -t <target1> <target2>
```

..or add `-p` to filter specific projects

```
nx run-many -t <target1> <target2> -p <proj1> <proj2>
```

For example, to run the tests both in backend and frontend, run
```
nx run-many -t test
```

Targets can be defined in the `package.json` or `projects.json`. Learn more [in the docs](https://nx.dev/features/run-tasks).

# Frontend

### Development Server
To start the development server, run
```
nx serve frontend
```

### Static Code Analysis
We use [ESLint](https://eslint.org/). It will print any issues it finds, or nothing at all if your code is clean.
To run the static code analysis for the backend, run
```
nx run frontend:lint
```

To make eslint automatically fix issues, run
```
nx run frontend:lint -- --fix
```

### Build
The build artifacts are stored in the output directory (e.g. ```dist/``` or ```build/```), ready to be deployed. To build the application, run
```
nx run frontend:build
``` 

### Test
To run frontend tests, run
```
nx run frontend:test
```

### Serve
```
nx run frontend:serve
``` 

### extract-i18n
```
nx run frontend:extract-i18n
```

# Backend

### Static Code Analysis
We use [ESLint](https://eslint.org/). It will print any issues it finds, or nothing at all if your code is clean.
To run the static code analysis for the backend, run
```
nx run backend:lint
```

To make eslint automatically fix issues, run
```
nx run backend:lint -- --fix
```

### Build
To build the backend application, run
```
nx run backend:build
```

### Serve
To build and execute the backend application, run
```
nx run backend:serve
```

### Preview
```
nx run backend:serve
```

### Serve-Static
```
nx run backend:serve-static
```

### Test
To test the backend, run
```
nx run backend:test
```

### Seeding the database 🌱

If you want to seed the database with some initial data, you have to first generate the migrations:
```
npx prisma migrate dev
```

After that you can run the actual seed script: 
```
npx ts-node prisma/seed.ts
```

To regenerate your prisma schema, run:
```
npx prisma generate
```

### Inspecting the database 🕵️‍♂️

If you want to inspect the database, you can use Prisma Studio. You can start it with the following command:

```sh
pnpx prisma studio
```

# Project Graph

You can view a graph of the tasks in the workspace:
```
nx graph
``` 
