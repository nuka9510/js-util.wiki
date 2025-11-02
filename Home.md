# @nuka9510/js-util - Wiki

- nuka9510's javascript util

---

## Install

```
npm i @nuka9510/js-util
```

```
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/js-util/dist/js/index.min.js"> </script>
```

```
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/js-util@latest/dist/js/index.min.js"> </script>
```

```
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/js-util@<specific-version>/dist/js/index.min.js"> </script>
```

```
<script type="importmap">
  {
    "imports": { "@nuka9510/js-util": "https://cdn.jsdelivr.net/npm/@nuka9510/js-util/dist/esm/index.min.mjs" }
  }
</script>
```

```
<script type="importmap">
  {
    "imports": { "@nuka9510/js-util": "https://cdn.jsdelivr.net/npm/@nuka9510/js-util@latest/dist/esm/index.min.mjs" }
  }
</script>
```

```
<script type="importmap">
  {
    "imports": { "@nuka9510/js-util": "https://cdn.jsdelivr.net/npm/@nuka9510/js-util@<specific-version>/dist/esm/index.min.mjs" }
  }
</script>
```

---

## Usage

### js

```
const foo = "";

console.debug(jsUtil.Util.empty(foo));
```

### mjs

```
import { Util } from "@nuka9510/js-util";

const foo = "";

console.debug(Util.empty(foo));
```

### cjs

```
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
