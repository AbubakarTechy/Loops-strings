# JavaScript Loops and Strings

## Loop patterns
```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}

const names = ["Ali", "Sara", "Zain"];
for (const name of names) {
  console.log(name.toUpperCase());
}
```

## String methods to practise
- `trim()` removes surrounding whitespace.
- `toLowerCase()` and `toUpperCase()` change letter case.
- `includes()` checks for a substring.
- `slice(start, end)` extracts part of a string.
- `split()` converts a string into an array.

Challenge: count the vowels in a sentence without using a regular expression.