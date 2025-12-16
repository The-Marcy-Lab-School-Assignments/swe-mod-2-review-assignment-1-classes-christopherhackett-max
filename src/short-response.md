# Short Response

## Question 1

For each scenario, identify whether the relationship is **inheritance** or **composition**, and provide a brief explanation.

For example, a `Song` and a `MediaItem` have an inheritance relationship because "a song is a type of media item". Meanwhile a team and player have a composition relationship because "a team has many players".

1. A `Car` class and an `Engine` class, where a car contains an engine
2. A `Dog` class and an `Animal` class, where a dog is a type of animal
3. A `Classroom` class and a `Student` class, where a classroom contains multiple students
4. A `Rectangle` class and a `Shape` class, where a rectangle is a type of shape
5. A `Computer` class and a `CPU` class, where a computer contains a CPU
6. A `Manager` class and an `Employee` class, where a manager is a type of employee

### Response 1

1. A `Car` and an `Engine` have a composition relationship because a car has one engine
2. A `Dog` and an `Animal` have an inheritence relationship because a dog is a type of animal
3. A `Classroom` and a `Student` have a composition relationship because a classroom holds more than one student
4. A `Rectange` and a `Shape` have an inheritence relationship because a rectange is a type of shape
5. A `Computer` and a `CPU` have a composition relationship because a computer uses one CPU
6. A `Manager` and an `Employee` have an inheritence relationship because a manager is a type of employee

---

## Question 2

In Problem 1, you are asked to implement a `Song`, `Podcast`, and `Audiobook` classes that all extend the `MediaItem` base class. Each class has their own `play()` method. This demonstrates **polymorphism**.

In your own words, explain what polymorphism means and why it is useful. Use the `MediaItem` example from this assignment to support your explanation.

### Response 2

**Polymorphism** is when different classes have different results to same method call. It makes your code reuseable and easily adaptable to different situations. `MediaItem` is a **parent class** of `Song`, `Podcast`, and `AudioBook`. Each subclass **inherits** the `play()` method from `MediaItem` and **overrides** it, making it fit the purpose of each class. The `play()` method for `AudioBook` adds it's `author` and `narrator` properites, while `Song` adds it's artist.

---

## Question 3

In JavaScript classes, properties and methods can be either **instance-level** or **static**.

a) What is the difference between an instance property and a static property?

b) Give an example of when you would want to use a static property or method instead of an instance property or method.

### Response 3

a) An **instance property** is a property that belongs to **each individual instance** of the class. While a **static property** is a property that belongs to the **class** itself.

b) 
```js
class User {
  static userCount = 0
  
  constructor(name) {
    this.name = name
    User.userCount++
  }
  
  static getTotalUsers() {
    return User.userCount
  }
  
  greet() { 
    return `Hello, I'm ${this.name}`
  }
}
```

In this example I am using a **static** property (`userCount`) to keep track of all user instances. This property needs to be static because it is dealing with the **class as a whole**, not **each individual instance**. This the same for static and instance methods as well.