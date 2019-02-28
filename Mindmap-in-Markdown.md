# Object Oriented 

## Chapter 1

### Differences in Procedural and OOP

- Procedural Programming

	- Separates data of a system from the operation

- OOP

	- Data and operations are encapsulated

### Fundamental Concepts

- IO

	- Encapsulation and data hiding

		- Don't reveal all the its attributes and behaviors.
		- An object should only reveal the interfaces that interact with other objects.
		- Interfaces: 

			- Defines the fundamental means of communication between objects.

				- Getter:

					- Method to return the value of the attributes

				- Setter:

					- Method that sets the value of a property.

	- Polymorphism

		-  Polymorphism is the ability (in programming) to present the same interface for differing underlying forms (data types).

			- Stack: 

				- Data structure that is a last-in, first-out system.

	- Inheritance

		- Code Reuse: Write a procedure and use it as many times as you want. 
		- Allows a class to inherit the attributes and methods of another class

			- Super class:

				- Contains all the attributes and behaviors that are common to classes that inherit from it.

			- Sub Class: 

				- An extension of a superclass

		- Abstraction: Doubts

			- Generalisation:  taking a concrete implementation and making it applicable to different, albeit somewhat related, types of data

	- Composition

		- Objects contain other objects

- Objects

	- Memory instance that has atributes, behaviors and state(data).

		- Behaviors:

			- What can an object do

		- Attributes:
		- Data: 

			- State of the Object

- Class:

	- Blueprint for an object

		- Insantiate object, you  use a class as the basis for how the object is made.
		- Attributes:

			- The attributes that will store the state of each object instantiated from that class.

		- Methods:

			- Implements the required behavior of a class

		- Messages:

			- Communication between objects

## Chapter 2

### Constructed classes division

- Interface: 

	- The interface must only has what the user needs to know

- Implementation

	- A change to the implementation should not require a change to the users code.

		- You only care about the return values and that the operations are performed correctly.

	- Example:

		- The interface is always the electric outlet, the implementation could change from a coal power plant to a nuclear power plant without affecting the toaster.

	- Object Persistence:

		- Saving the state of an object so that it can be restored and used at a later time.

	- Standalone application

		- An application that doesnt require to exchange information stored in dbms

- Using abstract thinking when designing interfaces

	- Abstract classes makes then more general and that makes them more usable than a highly concrete interface.
	- Classes can be reused
	- Is easier to use an abstraction than giving exact directions in example to an airport

- Providing the absolute minimal user interface possible

	- It is better to add interfaces, than giving the users too much

- Determining the Users
- Object Behavior
- Environmental Constraints

	- Point out the limitations on what an object can do

- Identifying the public interfaces

	- Make a class diagram that lists possible methods

- Identifying the implementations

	- Subtopic 1

## Chapter 3

### Constructors:

- Initialize the memory allocated when the new keyword is encountered. The code should set the newly created object to its initial, stable, safe state.
- Default Constructor:

	- At least one constructor always exists, the system will provide one by default.

- Providing a constructor

	- Good idea, have nothing in it, and later start adding things to it

- Overloading

	- With method overloading you're calling "the same method", only with different parameters and/or different output.

- Don't have a return type
- How a constructor is inherited

	- 1: The constructor of the class superclass is called. If there is none, the default is called automatically, but you can see the code un bytecodes.
	- 2: Each class attributes of the object is initialized. these are the attributes that are part of the class definition , not the attributes inside the constructor or any other method.
	- 3: The rest of the code in the constructor executes

- Design of the constructors

	- Are used to ensure the application is in a stable state. 

### Error Handling:

- Ignoring the Problem

	- Bad idea, if you dont treat your errors, how would you get a good stable code. 

- Checking for problems and aborting applications

	- Mentioning that an error has occurred and exiting the program, it closes and restarts

- Checking for problems and attempting to recover

	- The problem is detected by the code, and the applications attempts to fix itself. Only in certain situations. 

- Throwing an exception 

	- Exception: 

		- Unexpected events that occur within a system.

	- Using catch and throw
	- How it works

		- 1: The execution of the try block is terminated
		- 2: The catch clauses are checked to determine whether an appropriate catch block for the offending exception was included.
		- 3: If none of the catch clauses handles the exception, it is passed to the next higher-level try block
		- 4: If a catch clause is matched, the statements in the catch clause are executed.
		- 5: Execution then resumes with the statement following the try block

### The importance of scope

- Multiple objects can be instanciated from a single class
- Each of these has an unique identity
- Constructed separately and is allocated its own separate memory
- Methods have three types of attributes:

	- Local Attributes: Are owned by a specified method
	- Object attributes: An attributes must be shared by several methods within the same object.
	- Class Attributes: For two or more objects to share attributes. Is by using static, all objects use the same memory attribute location

- Attributes and methods exist within a particular scope.

### Operator Overloading 

- Allows you to Change the meaning of an operator

### Multiple Inheritance

- A class to inherit from more than one class. Can make it harder but it's kinda good

### Object Operations

- Deep copies:

	- When all the references are followed and new copies are created for all referenced objects.

- Shallow Copies

	- Only copy the reference and not follow the levels

## Chapter 4

### Name of the class

- Important = Identity!
- Descriptive name

### Comments:

- Vital to understanding the function of a class
- Types:

	- /**/ Span more than one line
	- // Everything after it

### Attributes

- Represents the state of the object because the store the information about the object.
- Private

	- A method or variable can be accessed only within the declaring object

- Static 

	- Only one copy of this attribute for all the objects instantiated by this class.

		- Also in methods, indicate there is only one copy of the method for the entire class

	- If an attribute is static, and the class provides a setter for that attribute, any object that invokes the setter will change the single copy. The value will change for all objects.

### Constructors

- The system will not provide a default constructor, if you provide a constructor with arguments.
- Null

	- Represents a value of nothing
	- Identify whether a attribute has been properly initialized.

### Accessors

- You don't want a class A object change or inspect a class B object without object B having control.
- Sometimes referred to as getters and setters

### Methods

- Public Interface Methods

	-  is used to specify a behavior that classes must implement.

- Private Implemetation methods