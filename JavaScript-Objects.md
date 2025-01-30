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

### **JavaScript Object Properties: Explanation and Examples**  

#### **1. What are Object Properties?**  
In JavaScript, an **object** is an **unordered collection** of **key-value pairs** called **properties**.  
- **Keys (Property Names)** → Strings that identify the property.  
- **Values** → Any type of data (string, number, boolean, object, function, etc.).  

Example:  
```javascript
let person = {
    name: "Alice",
    age: 25,
    country: "USA"
};
```

---

### **2. Accessing Object Properties**  
You can access properties using **three methods**:  

#### **1. Dot Notation (`.`)**
```javascript
console.log(person.name);  // Output: Alice
console.log(person.age);   // Output: 25
```

#### **2. Bracket Notation (`["property"]`)**
```javascript
console.log(person["name"]);  // Output: Alice
console.log(person["age"]);   // Output: 25
```

#### **3. Using Variables (`objectName[expression]`)**
If the property name is stored in a variable, use **bracket notation**:
```javascript
let key = "country";
console.log(person[key]);  // Output: USA
```

---

### **3. Modifying Object Properties**
You can **change** the value of a property:
```javascript
person.age = 30;  
console.log(person.age);  // Output: 30
```

You can also **add new properties** dynamically:
```javascript
person.city = "New York";
console.log(person.city);  // Output: New York
```

---

### **4. Deleting Object Properties**
You can remove a property using the `delete` keyword:
```javascript
delete person.city;
console.log(person.city);  // Output: undefined
```

---

### **5. Checking if a Property Exists**
Use the `in` operator to check if a property exists in an object:
```javascript
console.log("age" in person);   // Output: true
console.log("city" in person);  // Output: false
```

Use `hasOwnProperty()` for a safer check:
```javascript
console.log(person.hasOwnProperty("name")); // Output: true
console.log(person.hasOwnProperty("city")); // Output: false
```

---

### **6. Looping Through Object Properties**
Use a `for...in` loop to iterate over an object's properties:
```javascript
for (let key in person) {
    console.log(key + ": " + person[key]);
}
```
**Output:**
```
name: Alice
age: 30
country: USA
```

### **Activity: Working with JavaScript Objects**  

#### **Objective:**  
Students will practice creating, modifying, accessing, and deleting properties of JavaScript objects.

---

### **Instructions:**
1. **Create an Object:**  
   - Create an object named `student` with the following properties:
     - `firstName` (string)
     - `lastName` (string)
     - `age` (number)
     - `grade` (string)
     - `subjects` (array of subjects)
  
2. **Access Properties:**  
   - Print the `firstName` and `grade` properties using **dot notation**.
   - Print the `age` property using **bracket notation**.
   - Use a **variable** to access the `subjects` property.

3. **Modify Properties:**  
   - Change the student's `grade` to a new value.
   - Add a new property `email` to the object.

4. **Delete a Property:**  
   - Remove the `age` property from the object.

5. **Loop Through Properties:**  
   - Use a `for...in` loop to print all property names and values.

---

### **Example Output (Expected Behavior)**
```javascript
let student = {
    firstName: "John",
    lastName: "Doe",
    age: 20,
    grade: "B",
    subjects: ["Math", "Science", "English"]
};

// Accessing properties
console.log(student.firstName);    // Output: John
console.log(student["grade"]);     // Output: B

let key = "subjects";
console.log(student[key]);         // Output: ["Math", "Science", "English"]

// Modifying properties
student.grade = "A";
student.email = "john.doe@example.com";

console.log(student.grade);        // Output: A
console.log(student.email);        // Output: john.doe@example.com"

// Deleting a property
delete student.age;
console.log(student.age);          // Output: undefined

// Loop through object properties
for (let prop in student) {
    console.log(prop + ": " + student[prop]);
}
```

---
