## Keeping Code DRY with Pick and Omit

In programming, there is a golden rule called DRY (Don't Repeat Yourself). If we write the same code again and again, it becomes hard to manage. In TypeScript, we often have a **Master Interface** with many properties. But sometimes, we only need a few parts of it.

Instead of creating new interfaces and copying data, we can use Pick and Omit utility types.

Pick: This tool allows us to select only the specific properties we need from a master interface.
Omit: This tool allows us to take everything from a master interface except a few specific properties.

 

Example:

#### TypeScript :

interface User {
id: number;
name: string;
email: string;
password: string;
}

// Using Omit to hide password for safety

type PublicUser = Omit<User, "password">; [cite: 1]

// Using Pick to get only the name and email.

type UserContact = Pick<User, "name" | "email">;

These tools create **slices** of our master interface. This way, we reuse our code and keep it clean and DRY.
