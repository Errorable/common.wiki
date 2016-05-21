Welcome to the common wiki!

npm install --save errorable
npm install --save errorable-common

```js
var errorable = require('errorable');
var common = require('errorable-common');
var generator = new Generator(common, 'zh-CN');
var errors = generator.errors;

throw errors.Failed.

```