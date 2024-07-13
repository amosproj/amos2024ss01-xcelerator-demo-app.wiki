# Introduction
Welcome to the project wiki! This document provides detailed instructions on setting up and running the project, including prerequisites, general commands, running tasks, and more. Follow these steps to get started and use the project efficiently.

# Table of Contents
- [Prerequisites](#prerequisites)
  - [NX](#nx)
  - [pnpm](#pnpm)
  - [Backend](#backend)
  - [Other](#other)
- [General Commands](#general-commands)
  - [Dependencies](#dependencies)
  - [Prettier](#prettier)
- [Running tasks](#running-tasks)
- [Frontend](#frontend)
  - [Development Server](#development-server)
  - [Static Code Analysis](#static-code-analysis)
  - [Build](#build)
  - [Test](#test)
  - [Serve](#serve)
  - [extract-i18n](#extract-i18n)
- [Backend](#backend-1)
  - [Static Code Analysis](#static-code-analysis-1)
  - [Build](#build-1)
  - [Serve](#serve-1)
  - [Preview](#preview)
  - [Serve-Static](#serve-static)
  - [Test](#test-1)
  - [Seeding the database 🌱](#seeding-the-database-)
  - [Inspecting the database 🕵️‍♂️](#inspecting-the-database-)
- [Project Graph](#project-graph)
- [.env file](#env-file)
- [Docker 🐳](#docker-)

# Prerequestries

### NX
Make sure you have NX installed globally. Otherwise, you will always have to use ```npx nx``` to execute commands in the workspace.

```
npm i -g nx
```

We also recommend installing the [NX-Console Extension](https://nx.dev/getting-started/editor-setup). It allows you to easily navigate through all the commands in our project, so you don't have to memorize all the commands or search through the docs. 

### pnpm
Make sure you have installed pnpm:
```
npm install -g pnpm
```

### Backend
If you want to send HTTP-Requests, we recommend using tools such as [Postman](https://www.postman.com/) or [Thunder Client](https://www.thunderclient.com/)

Make sure, you have set up the [Environment Variables](https://github.com/amosproj/amos2024ss01-xcelerator-demo-app/blob/develop/.env.example) under  ```apps/backend/.env``` in your local repository. Otherwise, you might get some error messages when executing the backend application. 

### Other

Please make sure that [Node.js](https://nodejs.org/) (version >= 16) is installed on your operating system.

# General Commands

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
To format all files in the current directory and its subdirectory, run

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
This will only work if the .env file is complete and in the correct location,
for more information read the section: [.env file](#env-file).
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
This will only work if the .env file is complete and in the correct location,
for more information, read the section: [.env file](#env-file)
the database will also require docker for more information see [Docker](#docker-).

If you want to seed the database with some initial data, you have to first generate the migrations:
```
pnpm prisma migrate dev
```
This migrates the database, but does not fill it with data.

After that you can run the actual seed script: 
```
pnpm ts-node prisma/seed.ts
```
This is actually fill the empty database with the data from the .json files in the demo_data directory

To regenerate your prisma schema, run:
```
pnpm prisma generate
```

Before rerunning the commands e.g for a new branch, you need to delete the created Docker container **and** 
the created volume in Docker Desktop.

### Inspecting the database 🕵️‍♂️

If you want to inspect the database, you can use Prisma Studio. You can start it with the following command:

```
pnpx prisma studio
```

# Project Graph

You can view a graph of the tasks in the workspace:
```
nx graph
``` 

# .env file

This section contains a current version of the .env file, as it is ignored by git.
The .env file needs to be copied into the root directory called: amos2024ss01-xcelerator-demo-app,
otherwise, the backend will not build.

Current environment contents:
```
APP_PORT=3000
APP_HOST=localhost
APP_NAME=MyApp
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=amos
POSTGRES_PASSWORD=amos
POSTGRES_DB=amos
BACKEND_PORT=3333
BACKEND_HOST=localhost
BACKEND_NAME=MyApp
DATABASE_URL=postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}:${POSTGRES_PORT}/${POSTGRES_DB}
XD_API_URL=http://${BACKEND_HOST}:${BACKEND_PORT}
```

# Docker 🐳
Prerequisites:
Install Docker and Docker Compose on your local machine, they are not the same,
this step will vary for every operating system.

For Windows users, you must have Docker Desktop running before 
being able to run any docker commands. Otherwise, an error will occur. 
