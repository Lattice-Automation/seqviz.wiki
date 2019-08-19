The testing environment is run with [Create React App](https://github.com/facebook/create-react-app).

## Development Files

### `public/index.html`

Place any `HTML` input fields, DOM nodes, etc. here.

### `src/index.css`

Place any styles for the test here.

### `src/index.jsx`

Initialize the viewer from the `Viewer` object here. Because you are accessing the `Viewer` constructor directly you will need to have values for all `viewerOptions`. Reference the sample code already present.

## Scripts

## `install`

Use `npm install` to install all library dependencies locally. This is required to run the development environment.

## `start`

Use `npm start` or `npm run start` to spin up your development environment.

Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

If something is already running on your port 3000 Create React App will ask if you want to run the demo on the next port up (3001 and then 3002, etc.). In those cases, you can view the demo at the specified port.

The page will reload if you make edits.

You will also see any lint errors in the console.

## `build`

Use `npm run build` to rebuild the library after making changes. Remember to change the version in the `package.json` before building.

Webpack will consolidate the library into a single browser-ready minified script.

You can see the results in `/dist` labeled as <!-- pkg-file(cmd:) -->`seqviz.min.js`<!-- /pkg-file -->

During the build process, Create React App may complain if you have some of the Javascript requirements used by demos installed globally or in some other place accessible to the demo code. Simply follow the Create React App instructions and create a `.env` file in the demo root folder and add `SKIP_PREFLIGHT_CHECK=true`.

## `execXML`

This script is used to propagate information to the `.md` files. It is included in the `npm run build` script but you can run it separately with `node execXML.js ${file}`.

## `test`

Create React App uses [jest](https://jestjs.io/) for testing. You can run all existing tests with `npm run test`.

## `release` **Maintainers only**

Use `npm run release` to upload the latest build to the Lattice CDN S3 storage. You will need `Python`, `pip`, and `awscli` installed on your computer. For more information about the release process and release related npm scripts see the [Release Process](https://github.com/Lattice-Automation/seqviz/wiki/Release-Process) wiki page.