Deletes a global node and its descendants.

```javascript
    jsm.kill(global, subscripts, callback);
```

#### Arguments

* `global`

The MUMPS global name from which to delete data.

* `subscripts`

An ECMAScript array indicating the subscript level at which to delete data from `global`. 

* `callback`

The callback to be called when the data is deleted. Per Node.js conventions, this callback function takes two arguments, *err* and *data*. 