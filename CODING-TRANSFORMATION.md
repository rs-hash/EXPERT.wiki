# REDUCE

## 1. FREQUENCY COUNT



Input

> const fruits = [
>   "apple",
>   "banana",
>   "apple",
>   "orange",
>   "banana",
>   "apple"
> ];

> {
>   apple: 3,
>   banana: 2,
>   orange: 1
> }

```js
const result = fruits.reduce((acc, item) => {
    acc[item] = (acc[item] || 0) + 1;
    return acc;
}, {});

```

