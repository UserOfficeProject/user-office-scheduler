
# User Office Scheduler

[![Build Status](https://github.com/UserOfficeProject/user-office-scheduler/actions/workflows/test-build.yml/badge.svg?branch=master)](https://github.com/UserOfficeProject/user-office-scheduler/actions)
[![DeepScan grade](https://deepscan.io/api/teams/19157/projects/22488/branches/665548/badge/grade.svg)](https://deepscan.io/dashboard#view=project&tid=19157&pid=22488&bid=665548)
[![Known Vulnerabilities](https://snyk.io/test/github/UserOfficeProject/user-office-scheduler/master/badge.svg?targetFile=package.json)](https://snyk.io/test/github/UserOfficeProject/user-office-scheduler/master?targetFile=package.json)

---
## Getting started

To be able to start both backend and frontend locally you will need to:

1. Install all needed dependencies with `npm install`
2. Start the application using `npm run dev` or `npm run start`

If running with a  non-docker container engine you may be reuqired to set `$CONTAINER_SOCK` e.g.

```bash
export CONTAINER_SOCK=$XDG_RUNTIME_DIR/podman/podman.sock
```

## Check the .env file
If .env file is not present during startup of the project, it will be created using example.env file template
The `example.env` and `.env` files are located in `apps/backend` and `apps/frontend` respectively.

## Running with docker compose

If you want to get something running for testing purposes only, you can run the docker compose file located at the root of the repository. Use the following steps:

1. docker compose up
2. For core visit **localhost:3000**
3. For scheduler visit **localhost:33000**
4. Use the default users for login, Aaron_Harris49@gmail.com (User Officer) or Javon4@hotmail.com (User) with password "Test1234!"

## Monorepo future plans

Plan on how to continue with the monorepo in the future:

1.  Start adding the shared libraries like: shared-types, validation and others that need to be shared between different apps (example here: https://github.com/martin-trajanovski/user-office-core-monorepo). It requires [craco](https://github.com/dilanx/craco) tool for building react apps that have sources outside src folder. This will cleanup the frontend app a lot because we can move all graphql files and scripts in the shared-types lib and validation will simplify things a lot if added directly as part of the monorepo libs.

## Available Scripts

In the project directory, you can run:

### `npm run dev`

Runs the backend plus the Vite frontend development server.<br>

- Open [http://localhost:4200](http://localhost:4200) to view the GraphQL playground and schema in the browser.
- Open [http://localhost:33000](http://localhost:33000) to view the app in the browser.
- Open [http://localhost:4100](http://localhost:4100) to view the federated (core + scheduler) GraphQL playground and schema in the browser.
- Open [http://localhost:3000](http://localhost:3000) to view the core app in the browser.

### `npm run lint`

Lints TypeScript code and logs if there are any errors.<br>
`npm run lint:fix` should be used if you want to fix all auto-fixable errors and warnings.

## Contribution and release versioning

Please refer to the [Contribution guide](CONTRIBUTING.md) to get information about contributing and versioning.

Happy coding! 👨‍💻

For additional questions reach out to Fredrik Bolmsten (fredrik.bolmsten@ess.eu)
