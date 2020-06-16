### Array
* Accessing items from an Array [Angel, Brian, Charlie] [x]
<br /> x represent the number of the data you want to access.
<br /> Remember that array begins with 0 not 1

* Storing an Array into Variable
<br />var name = [Angel, Brian, Charlie]
<br />Accessing the array can be done by name[x]

### Commenting
* // This is a single line comment
* /* This is a multiple
line comment*/
* Use Cmd + / to automatically create a comment 

### Connecting Multiple button to one @IBAction
* Using tag

### Dictionary 
* var dict = ["Brewery" : "a place where beer is made"]
<br />Brewery = Key, a place where beer is made = value
* Dictionary can be String : String or String : Int
<br /> We can set by var dict : [String : Int] = ["Angela" : 1234, "Bill" : 5678]

To Retrieve from the Dictionary
* dict["Angela"]

To add element to Dictionary
* dict["Charlie"] = [098]

### Functions with input
* Input sometimes called as parameter.
<br />Example: 
<br />`func getMilk(bottles: Int){`
<br />`    var cost = bottles * 1.5`
<br />`}`

* Calling the function
<br />Example: 
<br />`getMilk(bottles: 2)`
<br />bottles = parameter
<br />2 = argument

### Naming Conventions
* camelCase
* kebab-case
* snake_case

### Print Statement
* print(Something to Print)
* Use \() to implement a code in a text.

### Protocol
* Defining the Protocol
<br />`protocol MyProtocol {`
<br /> `  //Define requirements`
<br />`}`
<br />

* Adopting the protocol
<br />`struct MyStruct: MyProtocol {}`
<br /> `       MyClass: My Protocol{}`

### Range Operator
* a...b Closed Range
* a..<b Half Open Range
* ...b One Side Range

### String Interpolation
* print("Text \(2+3) Text")

### Struct
* create by type struct NameOfStruct { }
<br /> Example :
<br /> struct Town {
<br />       let name = "Angelaland"
<br />       var citizens = ["Angela", "Jack Bauer"]
<br />       var resources = ["Grain": 100, "Ore": 42, "Wool": 75]
<br /> }

### 5 step approach to solve any programming problem
1. Google
What i want my app to do + which programming language + which resource
2. Stack Overview
3. Implement
4. Docs
Check Apple Documentation
5. Customise

### Networking
1. Create a URL
2. Create a URLSession
3. Give URLSession a task
4. Start the task