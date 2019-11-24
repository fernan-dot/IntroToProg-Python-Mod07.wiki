3.1	Importing Pickle Module: The very first thing we do is pickling which allows us to store complex data into a file.
![](https://github.com/fernan-dot/IntroToProg-Python-Mod07/blob/master/2019-11-23%2016_35_39-Start.jpg)
Program Code
3.2	Exception Handling: Out next step here is to basically check for input errors in case the user types any erroneous or invalid information. Notice how we are being explicit about asking for the age in a numeric format. We are “trying” by asking the user for his/her age and evaluate the input as an Integer. We are using “except” command to treat anything different and handle it as invalid. 
![](https://github.com/fernan-dot/IntroToProg-Python-Mod07/blob/master/2019-11-23%2016_39_20-Start.jpg) 
Program Code
Here’s is an example of what would happen when the user enters the “age” as strings:
 ![](https://github.com/fernan-dot/IntroToProg-Python-Mod07/blob/master/2019-11-23%2016_56_19-Cortana.jpg)
Program Being Executed
3.3	Evaluating correct inputs: If the users enters the “age” as Integers then the program spits out the information entered as follows:
 ![](https://github.com/fernan-dot/IntroToProg-Python-Mod07/blob/master/2019-11-23%2016_57_05-Cortana.jpg)
Program Being Executed
3.3.1	“Dumping”: This saves pickled version of the data by storing it or “dumping” it to the named “AppData.dat” binary file. Notice how we employ the “wb” term for writing and replacing all contents; not to append. 
 ![](https://github.com/fernan-dot/IntroToProg-Python-Mod07/blob/master/2019-11-23%2017_15_40-Cortana.jpg)
Program Code
3.3.2	“Loading”: This extracts or “unpickles” the data by reading it or “loading” it from file named “AppData.dat”:
 ![](https://github.com/fernan-dot/IntroToProg-Python-Mod07/blob/master/2019-11-23%2017_29_23-Cortana.jpg)
Program Code
