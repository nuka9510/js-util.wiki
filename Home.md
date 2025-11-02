# @nuka9510/js-util - Wiki

- nuka9510's javascript util

---

## Install

```
npm i @nuka9510/js-util
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/js-util/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/js-util@latest/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/js-util@<specific-version>/dist/js/index.min.js"> </script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/js-util": "https://cdn.jsdelivr.net/npm/@nuka9510/js-util/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/js-util": "https://cdn.jsdelivr.net/npm/@nuka9510/js-util@latest/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/js-util": "https://cdn.jsdelivr.net/npm/@nuka9510/js-util@<specific-version>/dist/esm/index.min.mjs" }
  }
</script>
```

---

## Usage

### js

```javascript
const foo = "";

console.debug(jsUtil.Util.empty(foo));
```

### mjs

```javascript
import { Util } from "@nuka9510/js-util";

const foo = "";

console.debug(Util.empty(foo));
```

### cjs

```javascript
const jsUtil = require('@nuka9510/js-util'),
foo = "";

console.debug(jsUtil.Util.empty(foo));
```

---

## [Classes](https://github.com/nuka9510/js-util/wiki/Classes)

> ### [Util](https://github.com/nuka9510/js-util/wiki/Classes#util)

> - 자주 사용하는 `method`들이 담겨있는 객체

>> #### [Static Methods](https://github.com/nuka9510/js-util/wiki/Classes#static-methods)

---

## [Interfaces](https://github.com/nuka9510/js-util/wiki/Interfaces)

> ### [dateInterval](https://github.com/nuka9510/js-util/wiki/Interfaces#dateinterval)
> - `addDate` 또는 `subDate` `method`에 계산을 위해 사용되는 정보

---

### Example

```
┌── js
│  └── index.mjs
└── view
   └── index.html
```

* js/index.mjs

```javascript
import { Util } from "@nuka9510/js-util";

class Index {
  constructor() {
    this.onValueEmptyCheckClick = this.onValueEmptyCheckClick.bind(this);

    this.init();
  }

  init() {
    document.querySelectorAll('[data-action="value-empty-check-click"]')
            .forEach((...arg) => { arg[0].addEventListener('click', this.onValueEmptyCheckClick); });
  }

  onValueEmptyCheckClick(ev) {
    const value = document.querySelector('[data-name="value"]'),
    result = document.querySelector('[data-name="result"]');

    if (Util.empty(value.value)) {
      result.innerHTML = 'true';
    } else { result.innerHTML = 'false'; }
  }

}

new Index();
```

* view/index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <div data-name="result"></div>
  <div style="display: flex; flex-direction: column;">
    <input type="text" data-name="value">
    <div style="display: flex;">
      <button data-action="value-empty-check-click">value-empty</button>
    </div>
  </div>
</body>
<script type="importmap">
  {
    "imports": { "@nuka9510/js-util": "https://cdn.jsdelivr.net/npm/@nuka9510/js-util/dist/esm/index.min.mjs" }
  }
</script>
<script type="module" src="../js/index.mjs"></script>
</html>
```