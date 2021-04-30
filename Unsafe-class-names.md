While `@ecomfe/class-names-loader` converts a stylesheet to a function, it also assigns all class names as a property of this function, so you can use it like:

```jsx
import c from './index.less';

// Both are valid
<div className={c.foo} />
<div className={c('foo') />
```

There is one corner case, JavaScript has predefined `Function.prototype` properties like `name`, `length`, `callee`, `arguments`, etc. These properties are configurable in ES2015 so we try to override them via `Object.defineProperty`, but in some early browsers like Android <= 5, they are not configurable and `Object.defineProperty` fails there.

In this case, `c.name` does not reflects the actual class name of `.name` in stylesheets, we have a warning in console like:

```
Unable to assign class name "name" to function, change your class name or avoid use .name from exported object of stylesheets.
```

You can either change this class name to avoid preserved ones or to just use `c('name')`.