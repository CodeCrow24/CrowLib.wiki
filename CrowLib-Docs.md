# CrowLib Documentation
***
## _ArrayUtil class methods_

### **arrayPrint**
The 'arrayPrint' method is used to print the items in an array with one space separation and on the same line.  
Example:  
`char[] array = {'H', 'E', 'L', 'L', 'O'};`  create an array of characters.  
  
`ArrayUtil utility = new ArrayUtil();` create an ArrayUtil object.  
  
`utility.arrayPrint(array);`  use arrayPrint method.  
  
output will be:  
`H E L L O`  
  
***
### **arrayAdd** 
The 'arrayAdd' method is used to add items into an already existing array.  
Example  
`char[] array = {'H', 'E', 'L', 'L'};` create array of chars.  
  
`ArrayUtil utility = new ArrayUtil();`  create ArrayUtil object.  
  
`utility.arrayPrint(array);` print array with output:  
`H E L L`  
  
`array = utility.arrayAdd(array, 'O');`  add 'O' to array.  
  
`utility.arrayPrint(array);` print array again.  
  
output will be:  
`H E L L O`  
  
***  
### **arrayIn**
The 'arrayIn' method is used to check for a value in an array.  
Example:  
`char[] array = {'H', 'E', 'L', 'L', 'O'};` create char array.  
  
`ArrayUtil utility = new ArrayUtil();` create ArrayUtil object.  
  
`System.out.println(utility.arrayIn(array, 'X'));` check if 'X' exists in array.  
  
output will be:  
`false`  
  
***  
### **arrayClear** 
The 'arrayClear' method is used to remove any duplicate values from an array.  
Example:  
`char[] array = {'H', 'E', 'L', 'L', 'O'};` create char array.  
  
`ArrayUtil utility = new ArrayUtil;`  create ArrayUtil object  
  
`array = utility.arrayClear(array);`  clear array using the arrayClear method  
  
`System.out.println(array);` print array  
  
output will be:  
`Helo`

***

### **arraySort**
The 'arraySort' is used to sort an array (obviously). It sorts either numerically or alphabetically depending on the type of the array.  
Example:
`int[] array = [1, 3, 2, 7, 4, 6, 5];` create array  
  
`ArrayUtil utility = new ArrayUtil;`  create ArrayUtil object    
  
`array = utility.arraySort(array);` sort array  
  
`System.out.println(array);` print sorted array
  
output will be:  
`[1, 2, 3, 4, 5, 6, 7]`
  

  




