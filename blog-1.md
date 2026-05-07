## Why Any is Risky and Unknown is Safer in TypeScript

TypeScript is famous for its "Type Safety." But sometimes, developers use the `any` type to make things easy. This is actually a bad habit. Using `any` is called a "type safety hole" because it tells TypeScript to stop checking the code. If you use any, you can do anything with a variable, and TypeScript will not give any error even if the code is wrong.

Actually, unknown is a much better choice for unpredictable data. When a variable is unknown, TypeScript says, "I don't know what this is yet, so I won't let you use it until you check its type." This is like a locked door that needs a key.

To open this door, we use a concept called "type narrowing." This means checking the type of a variable before using it.

Example:

TypeScript

let data: unknown = "Hello World";

if (typeof data === "string") {

// Now TypeScript knows 'data' is a string.

console.log(data.toUpperCase());

}

Using `unknown` with type narrowing makes the code safe and prevents many common bugs.
