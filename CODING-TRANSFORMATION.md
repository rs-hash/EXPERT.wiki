# 1. REDUCE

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

## 3. INDEX BY
```js
INPUT

const users = [
  { id: 101, name: "Alice" },
  { id: 205, name: "Bob" },
  { id: 309, name: "Charlie" }
];
```

```js
SOLUTION
const indexedUsers = users.reduce((acc, item) => {
  acc[item.id] = item;
  return acc;
}, {});
```

```js
OUTPUT
{
  101: { id: 101, name: "Alice" },
  205: { id: 205, name: "Bob" },
  309: { id: 309, name: "Charlie" }
}
```

## 4. AGGREGATE
```js
INPUT
const orders = [
  { customer: "Alice", amount: 100 },
  { customer: "Bob", amount: 50 },
  { customer: "Alice", amount: 75 },
  { customer: "Bob", amount: 25 },
  { customer: "Charlie", amount: 200 }
];
```

```js
SOLUTION
const result = orders.reduce((acc, item) => {
    acc[item.customer] = (acc[item.customer] || 0) + item.amount;
    return acc;
}, {});
```


```js
OUTPUT
{
  Alice: 175,
  Bob: 75,
  Charlie: 200
}

```

# 2. FLATTEN

## 1. Example 1
```js
INPUT
const arr = [
  [1, 2],
  [3],
  [4, 5]
];
```

```js
SOLUTION

const result = arr.reduce((acc, item) => {
    if (Array.isArray(item)) {
        acc.push(...item);
    }
    return acc;
}, []);

```

```js
OUTPUT
[1, 2, 3, 4, 5]
```

## 2. Example 2
```js
const categories = [
  {
    name: "Electronics",
    products: ["Phone", "Laptop"]
  },
  {
    name: "Books",
    products: ["JS", "React"]
  },
  {
    name: "Clothes",
    products: ["Shirt"]
  }
];
```

```js
const result = categories.reduce((acc, item) => {
    if (Array.isArray(item.products)) {
        acc.push(...item.products);
    }
    return acc;
}, []);
```

```js
[
  "Phone",
  "Laptop",
  "JS",
  "React",
  "Shirt"
]
```
## 3. RECURSIVE FLATTENING
```js
INPUT
const tree = {
  value: 1,
  children: [
    { value: 2, children: [] },
    { value: 3, children: [] }
  ]
};
```
```js
SOLUTION
let flatten = (node) => {
    let result = [node.value];

    for (const child of node.children) {
        result.push(...flatten(child));
    }

    return result;
};
```
```js
OUTPUT
[1, 2, 3]
```
## 4. Flatten a Tree Structure into an Array of Full Paths

```js
INPUT
const tree = {
  name: "src",
  children: [
    {
      name: "components",
      children: [
        {
          name: "Button",
          children: []
        },
        {
          name: "Modal",
          children: []
        }
      ]
    },
    {
      name: "hooks",
      children: [
        {
          name: "useFetch",
          children: []
        },
        {
          name: "useAuth",
          children: []
        }
      ]
    },
    {
      name: "utils",
      children: []
    }
  ]
};

```

```js
SOLUTION
const buildPath = (node, parentPath = "") => {
  // Build the current node's full path
  const currentPath = parentPath
    ? `${parentPath}/${node.name}`
    : node.name;

  // Include the current path
  let result = [currentPath];

  // Recursively process all children
  for (const child of node.children) {
    result.push(...buildPath(child, currentPath));
  }

  return result;
};

console.log(buildPath(tree));
```

```js
OUTPUT
[
  "src",
  "src/components",
  "src/components/Button",
  "src/components/Modal",
  "src/hooks",
  "src/hooks/useFetch",
  "src/hooks/useAuth",
  "src/utils"
]
```
# BUILD 
## 1. Build Tree (Array → Tree)
```js
const arr = [
  { id: 1, name: "CEO", parentId: null },
  { id: 2, name: "CTO", parentId: 1 },
  { id: 3, name: "CFO", parentId: 1 },
  { id: 4, name: "Engineering Manager", parentId: 2 },
  { id: 5, name: "Developer", parentId: 4 }
];
```
```js
function buildTree(arr) {

  const nodeMap = arr.reduce((acc, item) => {
    acc[item.id] = {
      ...item,
      children: []
    };

    return acc;
  }, {});

  const roots = [];

  for (const item of arr) {

    if (item.parentId === null) {
      roots.push(nodeMap[item.id]);
    } else {
      nodeMap[item.parentId]
        .children
        .push(nodeMap[item.id]);
    }

  }

  return roots;
}
```
```js
CEO
├── CTO
│     └── Engineering Manager
│              └── Developer
└── CFO

[
  {
    id: 1,
    name: "CEO",
    parentId: null,
    children: [
      {
        id: 2,
        name: "CTO",
        parentId: 1,
        children: [
          {
            id: 4,
            name: "Engineering Manager",
            parentId: 2,
            children: [
              {
                id: 5,
                name: "Developer",
                parentId: 4,
                children: []
              }
            ]
          }
        ]
      },
      {
        id: 3,
        name: "CFO",
        parentId: 1,
        children: []
      }
    ]
  }
]
```