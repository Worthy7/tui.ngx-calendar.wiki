How to distribute with NPM


login to npm `npm login` then


in the projects/ngx-tui-calendar folder `npm version <version>` (this updates npm version first)

in the main folder `npm version <version>` (this updates git AND IT MAKES A COMMIT)

`yarn run ng build ngx-tui-calendar --prod` (build a nice package for npm)

`cd dist/ngx-tui-calendar` (go into this folder and publish)

`npm publish`
