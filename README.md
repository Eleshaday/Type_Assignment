## AI Experts Assignment (JS/TS)

This repository contains a small TypeScript project plus a focused test suite around an `HttpClient` that manages OAuth2 tokens.

The project is intentionally minimal so it can be run locally or inside Docker in a CI-style environment.

### Running tests locally

- **Install dependencies**

  ```bash
  npm install
  ```

- **Run the tests**

  ```bash
  npm test
  ```

The test suite is implemented with `vitest` and exercises the `HttpClient` OAuth2 behavior, including the regression test for the fixed bug.

### Running tests with Docker

You can run the same test suite in a clean, reproducible Docker environment.

- **Build the Docker image**

  ```bash
  docker build -t ai-software-engineer-assignment-ts .
  ```

- **Run the tests inside the container**

  ```bash
  docker run --rm ai-software-engineer-assignment-ts
  ```

The provided `Dockerfile`:

- uses the official `node:18-slim` base image,
- installs dependencies from the pinned `package.json`,
- copies the project source,
- and runs `npm test` as the default container command.

