# Util

- 자주 사용하는 `method`들이 담겨있는 객체

## Static Methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| empty |  | `boolean` |  | * 값이 비어있는지 확인한다. |
|  | arg | `any` | `require` | * 확인할 값 |
| isNumber |  | `boolean` |  | * 값이 숫자인지 확인한다. |
|  | arg | `any` | `require` | * 확인할 값 |
|  | strict | `boolean` | `optional` | * `true`일 경우 `arg`의 `type`도 확인 <br><br> * #default `false` |
| isObject |  | `boolean` |  | * 해당 값이 객체인지 확인 |
|  | arg | `any` | `require` | * 확인할 값 |
| numberFormat |  | `string` \| `null` |  | * 천 단위 마다 그룹화 된 숫자 형식으로 변환한 문자열을 반환 한다. |
|  | num | `number` | `require` | * 변환할 숫자 - `number` 타입이 아닌경우 `null` 반환 |
|  | decimals | `number` | `optional` | * 소숫점 아래 자리 수 - `number` 타입이 아닌경우 `null` 반환 <br><br> * #default `0` |
|  | decimalSeparator | `string` | `optional` | * 소수점 구분자 <br><br> * #default `'.'` |
|  | thousandsSeparator | `string` | `optional` | * 천 단위 구분자 <br><br> * #default `','` |
| strftime |  | `string` |  | * 주어진 포맷에 따라 `Date`객체를 문자열로 변환 |
|  | date | `Date` | `require` | * 변환할 `Date`객체 |
|  | format | `string` | `require` | * 변활할 포맷 문자열 <br><br> * `%a`: 요일을 축약된 이름으로 - Sun, Mon, …, Sat <br><br> * `%A`: 요일을 전체 이름으로 - Sunday, Monday, …, Saturday <br><br> * `%d`: 월중 일(day of the month)을 0으로 채워진 10진수로 - 01, 02, …, 31 <br><br> * `%b`: 월을 축약된 이름으로 - Jan, Feb, …, Dec <br><br> * `%B`: 월을 전체 이름으로 - January, February, …, December <br><br> * `%m`: 월을 0으로 채워진 10진수로 - 01, 02, …, 12 <br><br> * `%y`: 세기가 없는 해(year)를 0으로 채워진 10진수로 - 00, 01, …, 99 <br><br> * `%Y`: 세기가 있는 해(year)를 10진수로 - 0001, 0002, …, 2013, 2014, …, 9998, 9999 <br><br> * `%H`: 시(24시간제)를 0으로 채워진 십진수로 - 00, 01, …, 23 <br><br> * `%I`: 시(12시간제)를 0으로 채워진 십진수로 - 01, 02, …, 12 <br><br> * `%p`: 오전이나 오후에 해당하는 것 - AM, PM <br><br> * `%M`: 분을 0으로 채워진 십진수로 - 00, 01, …, 59 <br><br> * `%S`: 초를 0으로 채워진 10진수로 - 00, 01, …, 59 <br><br> * `%%`: 리터럴 '%' 문자 - % |
| checkdate |  | `boolean` |  | * 유효한 날짜인지 확인 |
|  | year | `number` | `require` | * 년 |
|  | month | `number` | `require` | * 월 |
|  | day | `number` | `require` | * 일 |
| equaldate |  | `boolean` |  | * 같은 날짜인지 비교 |
|  | date1 | `Date` | `require` | * 기준 날짜 |
|  | date2 | `Date` | `optional` | * 비교할 날짜 <br><br> * #default `new Date()` |
| getWeek |  | `string` |  | * Date객체에서 해당 하는 요일을 반환한다. |
|  | date | `Date` | `require` | * 요일을 반환할 `Date` 객체 |
|  | flag | `boolean` | `optional` | * 해당 요일의 약어반환 대한 구분 값 `false`일 경우 약어 반환 <br><br> * #default `true` |
| addDate |  | `Date` |  | * `Date`객체에 `interval`를 더한 값을 반환한다. |
|  | date | `Date` | `require` | * 기준 `Date`객체 |
|  | interval | `dateInterval` | `require` | * `Date`객체에 계산할 `interval` |
| subDate |  | `Date` |  | * `Date`객체에 `interval`를 뺀 값을 반환한다. |
|  | date | `Date` | `require` | * 기준 `Date`객체 |
|  | interval | `dateInterval` | `require` | * `Date`객체에 계산할 `interval` |
| xor |  | `boolean` |  | * xor 비교 |
|  | arg1 | `boolean` | `require` | * 비교할 값 1 |
|  | arg2 | `boolean` | `require` | * 비교할 값 2 |
| formDataToJson |  | `string` |  | * `FormDate`객체에 설정된 값을 `json`문자열로 반환 한다. |
|  | formData | `FormData` | `require` | * `json`문자열로 반환할 `FormData`객체 |
| percentage |  | `number` |  | * 기준 숫자의 백분율 값을 적용했을 경우의 값을 반환한다. |
|  | num | `number` | `require` | * 기준 숫자 |
|  | per | `number` | `require` | * 백분율 |
| ratio |  | `number` |  | * 기준 숫자의 비율 대비 값을 반환한다. |
|  | ratio | `[number, number]` | `require` | * 비율 |
|  | num | `number` | `require` | * 기준 숫자 |
|  | flag | `boolean` | `optional` | * 비율 적용 기준 <br><br> * #default `true` |
| arithmeticSequence |  | `number` |  | * `x` 번째의 항이 `a`이고 공차가 `d`인 등차수열의 `n` 번째 항을 반환 한다. |
|  | a | `number` | `require` | * 기준 항 |
|  | x | `number` | `require` | * 기준 위치 `x > 0`인 정수항 |
|  | d | `number` | `require` | * 공차 |
|  | n | `number` | `require` | * 반환 위치 |
| geometricSequence |  | `number` |  | * `x` 번째의 항이 `a`이고 공비가 `r`인 등비수열의 `n` 번째 항을 반환 한다. |
|  | a | `number` | `require` | * 기준 항 |
|  | x | `number` | `require` | * 기준 위치 `x > 0`인 정수 |
|  | r | `number` | `require` | * 공비 |
|  | n | `number` | `require` | * 반환 위치 |
| decimalAdjust |  | `number` |  | * `value`를 반올림(round), 내림(floor), 올림(ceil) 한 값을 반환한다. |
|  | type | `'round'` \| `'floor'` \| `'ceil'` | `require` | * 구분 기준 `반올림(round)`, `내림(floor)`, `올림(ceil)` |
|  | value | `number` | `require` | * 기준 값 |
|  | exp | `number` | `optional` | * 소숫점 아래 자리 수 <br><br> * #default `0` |
| encodeHtmlEntity |  | `string` |  | * html entity를 인코딩 한다. |
|  | arg | `string` | `require` | * html entity를 인코딩 할 문자열 |
| decodeHtmlEntity |  | `string` |  | * html entity를 디코딩 한다. |
|  | arg | `string` | `require` | * html entity를 디코딩 할 문자열 |
| copy\<T extends Object> |  | `T` |  | * `Object`의 `deepCopy`를 반환 한다. |
|  | arg | `T` \| `null` | `optional` | * `deepCopy`할 `Object` |
| numRange |  | `number[]` |  | * `sNum` \<= `x` \<= `eNum` 범위의 배열을 반환한다. |
|  | sNum | `number` | `require` | * 시작 값 |
|  | eNum | `number` | `require` | * 종료 값 |
| arrayChunk<T> |  | `T[][]` |  | * `size`를 크기로 하는 `chunk`를 담은 배열을 반환한다. |
|  | arr | `T[]` | `require` | * 기준 배열 |
|  | size | `number` | `require` | * `chunk`의 크기 (`size > 0`인 정수) |
| get\<T, R> |  | `R` \| `null` |  | * `value`를 `mapper`로 변환 한 값을 반환한다. |
|  | value | `T` | `require` | * 변환 할 `value` |
|  | mapper | `(value: T) => R \| null` | `require` | * 변환 시 사용할 `mapper` |
| getOrElse\<T, R> |  | `T` \| `R` \| `null` |  | * `value`를 `mapper`로 변환 한 값을 반환한다. |
|  | value | `T` | `require` | * 변환 할 `value` |
|  | def | `T` \| `R` \| `null` | `require` | * 변환 한 값이 `null`일 경우 기본값 |
|  | mapper | `(value: T) => T \| R \| null` | `optional` | * 변환 시 사용할 `mapper` |