- release action uses [release-it](https://github.com/webpro/release-it)
- release command: `npm run publish`

## check before release
- install `release-it`
  - `npm install -g release-it`
- check is master branch
- check is newer version in `package.json`


## release process (automated with `npm run publish`)
- check preconditions
	- check is `master` branch
	- check is version number newer
- build
	- build react-webviewer
	- build demo
	- rename demo bundle file to `${version}.index.js`
- release to npm
- update demo page
	- checkout `gh-pages` branch
	- bring `index.html`, built js files from master branch
	- commit and push
	- checkout `master` branch
