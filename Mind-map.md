![Class Guidelines](https://i.imgur.com/SWO2GUx.png)
# Class Design Guidelines

## Identifying the Public Interfaces

### Modeling Real-World Systems

- Data and Behavior are both encapsulated into objects that interact with each other.
- Class must have behaviors and data,

### Minimun Public Interface

- Providing the exact interface for the right job.
- Interface: A point where two systems meet and interact. 
- Extending the interface: 

	- A new class can utilize an existing class and create a new claas with an extended interface.

- Hiding the implementation:

	- A class is more useful when the implementation must provide the services that the users needs,but how these services are actually performed should not be made apparent to the user.

### Designing Robust Constructors

- Constructor must put an object into an initial state. 
- Destructor: Must include proper clean-up functions. Like releasing memory that the object acquired. 

	- Memory Leaks: Fails to release memory. The the memory is lost from the entire OS, too much memory consumed means no more memory to allocate

## Designing Error Handling into a class

### Every system will encounter unforeseen problems

### Should never crash, when an error is encountered the system should fix itself, or exit gracefully without losing any data.

### Build objects wit th intent to cooperate

### Objects can be reused in different systems, and code should be written with reuse in mind.

## Designing with maintainability in mind

### Design your code into many ideally manageable pieces.

- Is easier to manage many tiny pieces than a great big one

### Using iteration in the development process

- Create the code in small implements and then build and test it at each step

### Testing the interface

- Stubs: Minimal implemetation of the interface
- tes intrefaces without any code.

## Designing with extesiblity mind

### Add new features

- Simple extending of an existing class

### Making names descriptive

### Providing a way to cpoy and compare objects

### Class Should be responsible for itself

- Shapes know what tot print itslef base on the context of the shape dictates how the system reacts

### Keeping the scope as small as possible

- There are no global variables

### Abstracitn out nonportable code

- Abstracting so you can use the code , isolating the non-portable code in its own class.

*XMind: ZEN - Trial Version*