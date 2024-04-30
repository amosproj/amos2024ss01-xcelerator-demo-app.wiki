# Prerequestries

# General

To install the dependencies, run:
```
pnpm install
```

To start the postgres database, run
```
docker-compose up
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

For example, if you want to run the static code analysis for the backend, run
```
npx nx run backend:lint
```

# Frontend

To start the development server, run
```
npx nx serve frontend
```

The build artifacts are stored in the output directory (e.g. ```dist/``` or ```build/```), ready to be deployed. To build the application, run
```
npx nx build frontend
``` 

# Project Graph

You can view a graph of the tasks in the workspace:
```
npx nx graph
``` 
