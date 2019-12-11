this class using an ArrayList<function> to represent the functions and illustrate them using StdDraw library.
this class using the following methods :
* This class implements Collections<function> using the ArrayList.

* ###  void initFromFile(String)
     Read from a given file and add to the ArrayList.
* ###  void saveToFile(String)
     Write the function in the ArrayList to a file using toString() method.
* ###  drawFunctions(int, int, Range, Range, int)
     Illustrate the functions in the ArrayList using StdDraw library.
     Create a standard draw window using height and width parameters, between given ranges and resolution.
     Illustrate each of the ArrayList elements calculating the value at some points within the given range.
* ###  drawFunctions(String)
     Illustrate the functions have been initiated from a JSON file.
     Read parameters from JSON file and use drawFunctions with the given parameters.