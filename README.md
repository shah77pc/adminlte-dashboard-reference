# AdminLTE 3 dashboard source reference

This repository is a copy of **AdminLTE 3**, a responsive administration template built on Bootstrap and JavaScript. The original project is by [ColorlibHQ / AdminLTE.io](https://github.com/ColorlibHQ/AdminLTE); the [MIT license](LICENSE) credits ColorlibHQ. This repository is a reference copy of that upstream source, not a new dashboard product or a claim of original authorship.

![AdminLTE 3 upstream dashboard demo rendered from the checked-in index.html](docs/adminlte-upstream-demo.png)

*Upstream demo captured locally from this repository's static `index.html`. Its cards and charts contain template sample data.*

## What the code contains

AdminLTE supplies a reusable page shell, components, sample screens, JavaScript behaviors, styles, and a large set of front-end plugins. The checked-in package is version `3.1.0-pre` according to `package.json`. It includes both editable source and prebuilt assets:

- `build/scss` contains Sass source. `build/js` contains JavaScript source. Build configuration and npm helpers live beside them.
- `dist/css` and `dist/js` contain compiled styles and scripts; `dist/img` contains distributed imagery.
- `pages` and the root `index.html` and `starter.html` demonstrate layouts, widgets, and plugin integration.
- `plugins` contains bundled third-party libraries such as DataTables, Select2, Chart.js, and Summernote. Their own licenses and version requirements should be consulted before reuse.
- `docs` contains the original Jekyll documentation. The prior upstream README is preserved in [`docs/UPSTREAM_README.md`](docs/UPSTREAM_README.md).

The typical page flow is HTML markup plus Bootstrap and AdminLTE styles, with AdminLTE JavaScript and page-specific plugins adding interface behavior. The example pages demonstrate the composition; this repository does not contain a back-end service or production data system.

## Browse the examples

The repository already includes compiled assets. Open [`index.html`](index.html) or [`starter.html`](starter.html) in a browser for a static inspection. Some demo pages or plugins may expect a local web server or external resources. To serve the folder locally with an available HTTP server, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. This serves only the checked-in static files.

## Build and checks

`package.json` defines separate CSS and JavaScript pipelines. `npm run css` compiles Sass, adds prefixes, and minifies CSS; `npm run js` compiles and minifies JavaScript. `npm run production` runs compilation and plugin preparation. `npm run dev` watches source files and synchronizes the example pages. `npm test` runs lint and production compilation rather than application behavior tests.

```bash
npm install
npm run production
npm test
```

These are the upstream commands, not a verified result on a current machine. This is a legacy pre-release snapshot with older build dependencies, so a modern Node.js runtime may require compatibility work. The prebuilt `dist` assets provide a way to inspect the template without rebuilding it.

## Source map

| Path | Role |
| --- | --- |
| [`build/scss`](build/scss) | Editable Sass theme and component styles |
| [`build/js`](build/js) | Editable JavaScript behaviors |
| [`dist`](dist) | Compiled CSS, JavaScript, and images |
| [`pages`](pages) | Example interfaces and plugin demos |
| [`plugins`](plugins) | Bundled third-party front-end libraries |
| [`docs`](docs) | Upstream documentation and preserved README |

## Scope and attribution

The source, examples, and documentation are preserved for study and reference. No custom application, deployment, or original feature additions are established by this copy. Follow the [upstream documentation](https://adminlte.io/docs/3.0/) and the individual plugin licenses for production use. The upstream README and the repository's original copyright notice remain available here.
