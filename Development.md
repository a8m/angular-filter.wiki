#Development
* Don't forget about tests.
* If you planning add some feature please create issue before.

Clone the project: <br/>
```bash
$ git clone
$ npm install
$ bower install
```
Run the tests:
```bash
$ grunt test
```
**Deploy:**<br/>
Run the build task, update version before(bower,package)
```bash
$ grunt build
$ git tag v0.*.*
$ git push origin master --tags
```
