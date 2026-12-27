# App Catalogue Legacy

A community adaptation of [App Catalogue v1.0.0](https://github.com/OpusLearning/tizenbrew-catalogue/tree/v1.0.0) for TizenBrew 2.0.5 on older Samsung TVs. The original MIT license and third-party credits are included.

## Use on the TV

In TizenBrew, choose the box icon, then **Add GitHub Module**. Enter the repository owner's GitHub username followed by `/tizenbrew-catalogue-legacy@main`. Finish typing and return to TizenBrew Home. Choose **App Catalogue Legacy**. Use the arrows, OK and Back. Both editions can coexist. The two versions share a local helper port, so fully close TizenBrew between editions.

## Browse on a computer

Download `index.html` and open it locally. Select a title to see its details and the exact text to type into Module Manager. The offline view does not connect to the TV. Standalone packages require a separate installation.

## Changes

The page uses a single HTML file, ES5 syntax and a flex layout. It removes the dependency on URLSearchParams, CSS custom properties, Grid and modern scrolling options. An on-screen startup error replaces a blank screen when a script fails. The optional helper listens only on the TV's loopback interface and checks the origin of launch requests.

The app list is a snapshot from the original project. Upstream testing on Tizen 6.5 does not establish support for individual apps on Tizen 3.0. Browser compatibility tests are not a substitute for testing on each TV model.
