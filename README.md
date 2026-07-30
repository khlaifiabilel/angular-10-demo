# Angular 10 Component Lab

A historical Angular 10 teaching project for experimenting with generated
components, templates, UIkit styling, and component tests. The current `main`
branch contains home, list, login, about, help, and navbar components populated
with static demonstration content.

## What this branch does

- Renders an Angular single-page shell with a navbar and router outlet
- Includes static cards for electronics and development-board examples
- Loads UIkit assets from jsDelivr in `src/index.html`
- Includes generated Jasmine/Karma specs for the components

The router defines six routes: the empty path redirects to `home`, and `home`,
`list`, `about`, `help`, and `login` render their corresponding components.
There is no HTTP service, CRUD API, database, authentication implementation, or
active Firebase configuration on `main`. Earlier README claims about a complete
CRUD application therefore do not describe the checked-in code.

The historical `angular-firebase` branch contains separate experiments and is
not part of the setup documented here.

## Local setup

This project pins Angular CLI 10.2, Angular 10.2.3, TypeScript 4.0, Node type
definitions 12.x, TSLint, Protractor, and other retired tooling. Use an isolated
Node 12 environment for reproduction; do not install it globally or treat it as
a supported stack.

```bash
git clone https://github.com/khlaifiabilel/angular-10-demo.git
cd angular-10-demo
npm ci
npm start
```

Open <http://localhost:4200/>. The page requires network access for the UIkit
CDN and several externally hosted demonstration images.

## Checks

With the historical Node environment and lockfile dependencies installed:

```bash
npm run build
npm test -- --watch=false --browsers=ChromeHeadless
npm run lint
```

Karma tests need a compatible Chrome/Chromium installation. Protractor and
TSLint are end-of-life; the presence of scripts does not imply current support.

## Configuration and secrets

The `src/environments/` files contain only Angular's default `production` flag.
No Firebase project identifiers, API keys, passwords, or backend endpoints are
configured on `main`. The login form is presentation only and does not submit
credentials. Firebase command-line packages are declared but not wired into the
application on this branch.

## Provenance and status

The repository was initialized by `kalifiabillal` on 2020-11-08 using Angular
CLI-generated structure, then developed through the `angular-firebase` branch
and merged into `main`. Generated Angular files retain their framework origin;
the static tutorial content and components are repository-specific additions.

This is an unversioned, obsolete-framework teaching snapshot. It should be
modernized and its external assets reviewed before deployment. There is no
hosted application or maintained release artifact.

## License

No license file is present. The absence of a license means no general permission
to copy, modify, or redistribute the repository's code or content is granted.
Angular, UIkit, and other dependencies retain their respective licenses.
