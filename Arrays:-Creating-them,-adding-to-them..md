##Arrays: Creating them.  Adding to them.  A tutorial.
According to the Mozilla Developers Network (MDN): "The JavaScript Array object is a global object that is used in the construction of arrays; which are high-level, list-like objects."

So when we want to create and manipulate lists of different values in JavaScript, there is a good chance we want to use an array to do that.

####Creating an empty array
In JavaScript, an array is denoted by values wrapped in square braces, like so `[]`.  In fact, an empty array is denoted by two square brackets together: `[]`.  To create an empty array, you declare a variable by inputting `var` and declare the variable/array's name by adding a space after `var` and typing in the name, like so `var exampleArray`.  Then you set `var exampleArray` equivalent to `[]` using the equals sign `=`, like so:
`var exampleArray = []`.

Congratulations!  You have created an empty array!

####Adding to an Array manually
Creating an empty array is helpful, but generally you are going to want to add values to that array.    Arrays can store multiple types of data (integers, strings, objects, etc.).  But for the purpose of this tutorial, I am going to go over how to add strings.  There are many ways to do this.  The easiest way is to simply add string values to your array when you create it.  This is done by adding a string (which is a series of characters wrapped in quotes) inside the square brackets `[]`, following it with a comma, then inputting another string in the same fashion until you have created your array, like so:
`var exampleArray = ["example1", "example2", "example3", "example4"]`

Congratulations, you have created an array with multiple values!

####Adding to an array procedurally
Adding values to an array when you create it is helpful, but not always optimal.  There may come a time when you want to add values to an array after you've already created it.  There are many ways to do this, and as you become more familiar with arrays, you will learn many of them.  I will show you one here in which you create a function that employs a `push()` function to 'push' values to an array.  Once you have created your array `exampleArray`, like so: 
`var exampleArray = ["example1", "example2", "example3", "example4"]`
Underneath is you will create a separately named function named something like `addToMyArray`.  To do this, you will first declare a new function by inputting `function`, then inputting the desired name of the function `function addToExampleArray`, then entering the type of value you are expecting in parentheses after the name `function addToExampleArray(input)`, then adding a set of curly braces after the parentheses `function addToExampleArray(input){}`, then inside those curly braces declare the array you want to add to (`exampleArray` in this case) and then input `.push(input)`.  Your final function should look like this:

    function addToExampleArray(input){
     exampleArray.push(input)}

Once you have that function created, you can then call that function by inputting `addToExampleArray()` and putting the value you would like to add to the array inside the parentheses.  So, if you would like to add the string `"example5"` to `exampleArray`, you would input:
`addToExampleArray("example5")`
At which point, the value of `exampleArray` would change from `["example1", "example2", "example3", "example4"]` to `["example1", "example2", "example3", "example4", "example5"]`.

Now you can procedurally add values to your array whenever you'd like using a function!

####Overview of code learned
Declare an Array:  

`var exampleArray = []`  

Add to an Array: 

`var exampleArray = ["example1", "example2", "example3", "example4"]`  

Create a function to add to the array:  

    function addToExampleArray(input){
    exampleArray.push(input)
    }

Use the function you've created to add to your array:  

`addToExampleArray("example5")`  
