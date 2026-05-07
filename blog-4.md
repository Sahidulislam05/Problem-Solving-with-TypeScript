## Understanding the Four Pillars of OOP

**Object-Oriented Programming (OOP)** helps us manage large projects without getting lost in the code. In TypeScript, we use four main pillars to handle complex logic.

**Inheritance:** This allows a new class to use the properties and methods of an existing class. For example, a Student class can inherit from a Person class to reuse name and age logic.

**Polymorphism:** This means "many forms." It allows different classes to have the same method name but perform different actions.

**Abstraction:** This helps us hide complex details and show only the important parts. We use abstract classes or interfaces to define a simple structure for complex systems.

**Encapsulation:** This is like a protective shield. It keeps the data inside a class private so that no one can change it from outside by mistake. We use keywords like private and public for this.

Example of Inheritance:

**TypeScript** 

class Animal {
eat() { console.log("Eating..."); }
}

class Dog extends Animal {

bark() { console.log("Woof!"); }

}

By using these pillars, developers can reduce complexity and make their software easier to grow.
