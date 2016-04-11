### Class Design 
* A class or interface should have a single purpose (AV1000)
* An interface should be small and focused (AV1003)
* Use an interface to decouple classes from each other (AV1005)
* Don’t hide inherited members with the new keyword (AV1010)
* It should be possible to treat a derived object as if it were a base class object (AV1011)
* Don’t refer to derived classes from the base class (AV1013)
* Avoid exposing the objects an object depends on (AV1014)
* Avoid bidirectional dependencies (AV1020)
* Classes should have state and behavior (AV1025)

### **Member Design**
* Allow properties to be set in any order (AV1100)
* Don't use mutual exclusive properties (AV1110)
* A method or property should do only one thing (AV1115)
* Don't expose stateful objects through static members (AV1125)
* Return an IEnumerable<T> or ICollection<T> instead of a concrete collection class (AV1130)
* Properties, methods and arguments representing strings or collections should never be null (AV1135)
* Define parameters as specific as possible (AV1137)

### **Miscellaneous Design**
* Throw exceptions rather than returning status values (AV1200)
* Provide a rich and meaningful exception message text (AV1202)
* Don’t swallow errors by catching generic exceptions (AV1210)
* Always check an event handler delegate for null (AV1220)
* Properly handle exceptions in asynchronous code (AV1215)
* Use a protected virtual method to raise each event (AV1225)
* Don’t pass null as the sender parameter when raising an event (AV1235)
* Use generic constraints if applicable (AV1240)
* Evaluate the result of a LINQ expression before returning it (AV1250)

### **Maintainability**
*  Methods should not exceed 7 statements (AV1500)
*  Make all members private and types internal by default (AV1501)
*  Avoid conditions with double negatives (AV1502)
*  Don’t use "magic numbers" (AV1515)
*  Only use var when the type is very obvious (AV1520)  Declare and initialize variables as late as possible (AV1521)
*  Favor Object and Collection Initializers over separate statements (AV1523)
*  Don’t make explicit comparisons to true or false (AV1525)
*  Don’t change a loop variable inside a for or foreach loop (AV1530)
*  Avoid nested loops (AV1532
*  Always add a block after keywords such if, else, while, for, foreach and case (AV1535)
*  Always add a default block after the last case in a switch statement (AV1536)
*  Finish every if-else-if statement with an else-part (AV1537)
*  Be reluctant with multiple return statements (AV1540)  Don’t use if-else statements instead of a simple (conditional)         assignment (AV1545)
*  Encapsulate complex expressions in a method or property (AV1547)
*  Call the most overloaded method from other overloads (AV1551)
*  Only use optional arguments to replace overloads (AV1553)
*  Avoid using named arguments (AV1555)
*  Don’t allow methods and constructors with more than three parameters (AV1561)
*  Don’t use ref or out parameters (AV1562)
*  Avoid methods that take a bool flag (AV1564)
*  Always check the result of an as operation (AV1570)  Don’t comment-out code (AV1575)

### **Framework Guidelines**
*  Use C# type aliases instead of the types from the System namespace (AV2201)
*  Build with the highest warning level (AV2210)
*  Use Lambda expressions instead of delegates (AV2221)  Only use the dynamic keyword when talking to a dynamic object (AV2230)
*  Favor async/await over the Task (AV2235)


---
+ www.csharpcodingguidelines.com
+ www.dennisdoomen.net
+ www.avivasolutions.nl