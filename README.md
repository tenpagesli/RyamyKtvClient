# RyamyKtvClient

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 20.3.1.

## Set up dev environment:
- [Download node.js (v22.19.0 TLS)](https://nodejs.org/en/download)
- install typescript: 
```
npm i -g typescript
```
- Verify version: 
```
node -v # Should print "v22.19.0".
npm -v # Should print "10.9.3". ("npm install -g npm@10.9.3" if not)
tsc -v # Should print "5.9.2"
```

- Install Angular:
```
npm i -g @angular/cli
```

- Verify version:
```
ng v
``` 

- New Angular project:
  - ng new AngularPlayground20
  - choose "SASS(SCSS)"
  - choose y for "serverSide Rendering"
  - choose y for "zoneless"
  - choose a for AI selections.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
