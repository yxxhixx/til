# Deep-copy an object

```js
const copy = structuredClone(original);
```

Unlike `JSON.parse(JSON.stringify(x))`, it keeps `Date`, `Map`, `Set`, typed arrays and circular references. It cannot copy functions or DOM nodes.
