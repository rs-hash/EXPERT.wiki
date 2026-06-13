# REDUCE

## 1. FREQUENCY COUNT


```js
Input

 const fruits = [
   "apple",
   "banana",
   "apple",
   "orange",
   "banana",
   "apple"
 ];
```

```js
const result = fruits.reduce((acc, item) => {
    acc[item] = (acc[item] || 0) + 1;
    return acc;
}, {});

```
```js
 OUTPUT
 {
   apple: 3,
   banana: 2,
   orange: 1
 }
```
## 2. GROUP BY

>
```js
INPUT
const users = [
  { id: 1, name: "Alice", department: "Engineering" },
  { id: 2, name: "Bob", department: "Sales" },
  { id: 3, name: "Charlie", department: "Engineering" },
  { id: 4, name: "David", department: "HR" }
];


```

```js
SOLUTION

const grouped = users.reduce((acc, item) => {
  acc[item.department] = acc[item.department] || [];
  acc[item.department].push(item);
  return acc;
}, {});

OR

const grouped = users.reduce((acc, item) => {
  (acc[item.department] ??= []).push(item);
  return acc;
}, {});

```

```js
OUTPUT

{
  Engineering: [
    { id: 1, name: "Alice", department: "Engineering" },
    { id: 3, name: "Charlie", department: "Engineering" }
  ],
  Sales: [
    { id: 2, name: "Bob", department: "Sales" }
  ],
  HR: [
    { id: 4, name: "David", department: "HR" }
  ]
}

```