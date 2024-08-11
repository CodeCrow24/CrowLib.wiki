# CrowLib - The Crow Library
### Table of Contents
- How to Use
- ArrayUtil Class
- Loader Class


***


### How to Use
- first download zip
- then unpack the zip
- you can delete the 'test' files (they are meant for testing the package during development)
- put the 'CrowLib' folder in your project directory
- paste this in your code to import all classes of CrowLib: `import crowLib.*;`


***


### ArrayUtil Class
The ArrayUtil class is a class with different methods to more easily work with Arrays in base Java. Event though the ArrayList class has more and better methods and functionality, this is just one of the classes of a Library that I make for Training my coding skills. It contains the following methods:
* **_arrayPrint_** - Prints the Array with one space between each entry.
* **_arrayAdd_** - Adds the specified value to the end of the array.
* **_arrayClear_** - Removes duplicate entries from an Array.
* **_arrayIn_**  - Checks if the specified value is in the specified array.
* **_arraySort_** - Sorts the array either numerically or alphabetically.

These are all supported Data types:
- Int
- Long
- Short
- Byte
- String
- Boolean
- Double
- Character


***


### Loader Class
The Loader class can be used to create Loading Bars and Spinning Loaders of different styles.

Methods:
* **_Loader_** - Sets what type it can be.
* **_loadBar_** - Updates the loader's visuals.
* **_getCompletion_** - Returns the completion (in percent).
* **_setCompletion_** - Sets the completion (in percent).
* **_startBar_** - Initializes Loading Bar, with specified title.
* **_startSpinner_** Initializes Spinner, with specified title.
* **_setSpinnerType_** - Sets the Spinners Visuals.
* **_setCustom_** - Sets the visuals to any ascii symbols.

Possible Spinner types:
* spinner - Rotating line. 1. frame: '/' last frame: '|'
* dots - Appearing Dots: 1. frame: ' ' last frame: '...'

Possible Loading Bars:
* dot - "|||||....."
* line - "═════-----"
* bar - "█████░░░░░"
* custom - defined by programmer
* default - "▓▓▓▓▓»»»»»"