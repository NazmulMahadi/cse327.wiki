# **Naming Convention**
## **Variable name**
•	Use meaningful names <br>
•	we use camelCase for variable names.<br>
•	All names start with a letter.<br>
•	Global variables will be written in UPPERCASE.<br>
•	Do not start names with a $ sign. It will put you in conflict with many JavaScript library names.<br><br>
        Example:  sumOfTheMoney,<br>
                  listOfBooks.

##  **Constant Name**
•	Constant name will follow uppercase with underscores between separated words.<br><br>
         Example:  PI, <br>
         CONSTANT_VELOCITY

## **Method Name:**
Method name should in camelCase.<br><br>
Example: <br>
let number = '23.32';<br>
let result = parseInt(number);<br><br>

console.log(result); // 23<br> <br>
Here, the parseInt() method of Number object is used to convert numeric string value to an integer value.

## **Class Name:**
Class names should normally use the Pascal Casing method.<br>
EXAMPLE:<br>
class MyAge:<br>
....x = 23


## **Object Rules**
General rules for object definitions:<br>
* Place the opening bracket on the same line as the object name.
* Use colon plus one space between each property and its value.
* Use quotes around string values, not around numeric values.
* Do not add a comma after the last property-value pair.
* Place the closing bracket on a new line, without leading spaces.
* Always end an object definition with a semicolon.<br><br>
Example:<br>
const person = {<br>
..firstName: "John",<br>
..lastName: "Doe",<br>
..age: 50,<br>
..eyeColor: "blue"<br>
};

## **Package and Module Names:**
Package or module name should in lower case. For multiple words use underscores between them.<br><br>

#  **Layout convention**<br>
## **Line Length:**
All line should be less than 100 characters


## **Indentation:**
Use 2 spaces per indentation level.<br>
show(parameters,<br>
..aligned,<br> 
..one,<br>
..after,<br>
..another) <br>
{<br>
  // ...<br>
}


## Statement Rules
General rules for simple statements:<br>

Always end a simple statement with a semicolon.

## **Spaces Around Operators**
Always put spaces around operators ( = + - * / ), and after commas:<br><br>

Examples:<br>
let x = y + z;<br>
const myArray = ["Volvo", "Saab", "Fiat"];





