# Prerequestries

We recommend installing the [NX-Console Extension](https://nx.dev/getting-started/editor-setup). It allows you to easily navigate through all the commands in our project so you don't have to memorize all the commands or search through the docs. It can also generate a 

In order to send HTTP-Requests, we recommend using tools such as [Postman](https://www.postman.com/) or [Thunder Client](https://www.thunderclient.com/)

Please make sure that [Node.js](https://nodejs.org/) (version >= 16) is installed on your operating system.

# General

To install the dependencies, run:
```
pnpm install
```

if it fails because the wrong version of pnpm is installed then
start cmd as admin and run the following commands:
```
corepack enable
corepack prepare pnpm@8.15.1 --activate
```

if it still fails probably because of using windows change the following line in package.json:
```
"prepare": "if [[ $NODE_ENVIRONMENT != "production" ]]; then husky install; fi",
// change it to
"prepare": "husky install",
```

# Running tasks

To execute tasks with Nx use the following syntax:

```
npx nx <target> <project> <...options>
```

You can also run multiple targets:

```
npx nx run-many -t <target1> <target2>
```

..or add `-p` to filter specific projects

```
npx nx run-many -t <target1> <target2> -p <proj1> <proj2>
```

Targets can be defined in the `package.json` or `projects.json`. Learn more [in the docs](https://nx.dev/features/run-tasks).

# Frontend

### Development Server
To start the development server, run
```
npx nx serve frontend
```

### Static Code Analysis
We use [ESLint](https://eslint.org/). It will print any issues it finds, or nothing at all if your code is clean.
To run the static code analysis for the backend, run
```
npx nx run frontend:lint
```

To make eslint automatically fix issues, run
```
npx nx run frontend:lint -- --fix
```

### Build
The build artifacts are stored in the output directory (e.g. ```dist/``` or ```build/```), ready to be deployed. To build the application, run
```
npx nx run frontend:build
``` 

### Test
To run frontend tests, run
```
npx nx run frontend:test
```

### Serve
```
npx run frontend:serve
``` 


### extract-i18n
```
npx nx run frontend:extract-i18n
```

# Backend

To start the postgres database, run
```
docker-compose up
```

### Static Code Analysis
We use [ESLint](https://eslint.org/). It will print any issues it finds, or nothing at all if your code is clean.
To run the static code analysis for the backend, run
```
npx nx run backend:lint
```

To make eslint automatically fix issues, run
```
npx nx run backend:lint -- --fix
```

### Build
To build the backend application, run
```
npx nx run backend:build
```

### Serve
To build and execute the backend application, run
```
npx nx run backend:serve
```

### Preview
```
npx nx run backend:serve
```

### Serve-Static
```
npx nx run backend:serve-static
```

### Test
To test the backend, run
```
npx nx run backend:test
```

# Project Graph

You can view a graph of the tasks in the workspace:
```
npx nx graph
``` 
