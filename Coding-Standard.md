# Javascript Coding Standard

**Naming Conventions**

**Variable Name**

In JavaScript Variable names are written as camelCase. Global variables written in 
UPPERCASE. All variable names should start with a letter. In JavaScript should not start 
names with a $ sign.

**Example:** 

coustomersName = "Sadia";

price = 96.50;

**Function Name**

Function name should be written as camelCase.

Example: totalAmount= price + (price * tax);

**Spaces Around Operators**

While coding in JavaScript should give spaces around operators ( = + - * / ), and after commas

Example: let a = b + c;

const myArray = ["Abc", "XYZ", "EFG"];

**Statement Rules**

Every statement should be ended with a semicolon. Should put the opening bracket at 
the end of the first line and should use one space before the opening bracket. Put the 
closing bracket on a new line, without leading spaces. We should use quotes around 
string values, not around numeric values.

**Example:** 

const person = {

 firstName: "Sadia",

 lastName: "Moumita",

 };

**Indentation**

Always should use 2 spaces for indentation of code blocks. Should not use tabs 
(tabulators) for indentation as different editors interpret tabs differently.

**Example:** 

function toCelsius(fahrenheit) {

 return (5 / 9) * (fahrenheit - 32);

 }

# ReactJs Coding Standard

**NAMING CONVENTIONS** 

**COMPONENT NAME**

Component name should be PascalCase. Capitalized in camelCase.
 
Example CustomerAddress

FootballTeam 
 
**FILE NAME**

FILE NAME should be PascalCase.

**Example:**

 IdentityCard.jsx

 CustomerAddress.jsx

**METHODS**

Methods should be in camelCase and should be named for their function.
 
To close over local variables use arrow function.

function ItemList(props) {

 return (

 <ul>

 {props.items.map((item, index) => (

 <Item

 key={item.key}

 onClick={(event) => { doSomethingWith(event, item.name, 

index); }}

 />

 ))}

 </ul>

 );

}

**SPACING**

Include single space in self-closing tag. JSXs curly spaces should not have 
spaces. No multi spacing

**Example** 

<Football />

<student card={baz} />

**PARENTHESIS**

Put JSX tag in parenthesis when they span more than one line.

**Example**

render() {

 return (

 <MyComponent variant="long body" foo="bar">

 <MyChild />

 );

}

**TAGS**

Self-close tags that have no children. If the component has multiple line 
properties, close its tag on a new line.

**Example** 

<Human variant="stuff" />

 <Human

 bar="bar"

 baz="baz"

 />

**PROPS**

camelCase for prop names. PascalCase if the prop value is a react 
component. Remove the value of prop when explicitly true.

**Example**

<Student

 userName="hello"

 phoneNumber={12345678}
 
/>


