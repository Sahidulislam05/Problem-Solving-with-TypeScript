## The Power of Generics in TypeScript

Imagine you want to create a function that works with numbers. Later, you need the same function for strings. Usually, you would have to write two functions. But with Generics, you can write one function that works for any data structure.

Generics act like **type variables.** They allow us to build reusable components that stay strictly typed. This means we don't lose the benefits of TypeScript even when we don't know the exact data type beforehand.

Example:

#### TypeScript 

function getFirstItem<T>(items: T[]): T {

return items[0];

}

const num = getFirstItem([10, 20, 30]); // Works with numbers

const str = getFirstItem(["Apple", "Orange"]); // Works with strings

In this code, <T> is a placeholder. When we pass an array of numbers, T becomes a number. This makes our functions flexible and safe at the same time.
