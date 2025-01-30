* **JavaScript Objects:**

#### **1. What is an Object?**  
In JavaScript, an **object** is a collection of related data and functionality. These data points are stored as **properties**, and functionalities are defined as **methods**.

#### **2. Real-Life Analogy**  
Think of an object as something you see in real life. For example, a **car** is an object that has:  
- **Properties (characteristics)** → name, model, weight, color  
- **Methods (actions it can perform)** → start, drive, brake, stop  
![image](https://github.com/user-attachments/assets/0e312a5d-0c31-4946-8ee0-b70495c0eca6)

---

### **3. Creating a JavaScript Object**  
We can define an object using **object literals** `{}`.

```javascript
// Creating a car object
let car = {
    name: "Fiat",
    model: "500",
    weight: "850kg",
    color: "white",

    // Object Methods
    start: function () {
        console.log("The car has started.");
    },
    drive: function () {
        console.log("The car is moving.");
    },
    brake: function () {
        console.log("The car is slowing down.");
    },
    stop: function () {
        console.log("The car has stopped.");
    }
};

// Accessing object properties
console.log(car.name);   // Output: Fiat
console.log(car.color);  // Output: white

// Calling object methods
car.start();  // Output: The car has started.
car.drive();  // Output: The car is moving.
```

---

### **4. Object Properties and Methods**  
- **Properties** store values (data).  
- **Methods** store functions (actions).  

#### **Accessing Object Properties**
You can access object properties in two ways:  
1. **Dot notation** → `car.name`  
2. **Bracket notation** → `car["name"]`  

Example:
```javascript
console.log(car.name);    // Fiat
console.log(car["color"]); // white
```

#### **Calling Object Methods**
Methods are functions inside an object. You call them using **dot notation** with parentheses `()`.

Example:
```javascript
car.start();  // The car has started.
car.stop();   // The car has stopped.
```

---

### **5. Another Example: Person Object**
Here’s an example of a `person` object with properties and methods.

```javascript
let person = {
    firstName: "John",
    lastName: "Doe",
    age: 30,
    nationality: "American",
    
    // Method to return full name
    fullName: function() {
        return this.firstName + " " + this.lastName;
    },

    // Method to check if the person is an adult
    isAdult: function() {
        return this.age >= 18;
    }
};

console.log(person.fullName()); // Output: John Doe
console.log(person.isAdult());  // Output: true
```

---

### **6. Why Use Objects?**
- **Organized data:** Groups related data together.
- **Reusable:** Methods can be used multiple times.
- **Encapsulation:** Keeps related data and functions together.

Would you like me to add exercises or more advanced examples like **constructor functions** or **classes**? 😊
