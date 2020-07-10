The cache simulator consists of 3 main components:

- Parser
- Policy
- Simulator


## Parser

- The parser accepts as input the path to a trace file and returns a Stream of Record objects.
- Each different type of trace file should have its corresponding parser.


### How to add new trace files to the simulator

- Add the trace file in the src/main/resources folder, in the package that corresponds to the appropriate trace parser.
- Go to src/main/java/configuration/Trace and if your trace file has an existing parser, just change the corresponding trace's path. Otherwise, after creating a parser for your trace, add a new Trace inside the Trace enum.


### How to implement a new Parser.

- Every parser must extend the AbstractParserClass.
- If you need the parser to provide more information to the cache policy, you can extend the Record class.


## Policy
You can see how to configure cache policies in the Configuration section below.
A cache policy accepts as an input a Record and returns true if the object requested is present in the cache and false if it's not.


### How to add a new cache policy
In order to add a new cache policy, you need to extend the Policy class. Also, every time the ```isPresentInCache()``` method is called, you need to call the ```checkIsBytes()``` method with the record given as a parameter to the ```isPresentInCache()``` method. This will set the size of the record to 1 in case the size of the cache is in the maximum number of items that can be stored.

### How to keep statistics for a cache policy.
In order to keep statistics for your cache policy, you should use the PolicyStats class. It has some statistics already implemented and you can extend it to keep any kind of statistic you like. You can see an example of how this class is used in the already implemented classes.


## Simulator

- The simulator takes as input a list of policies and a stream of records. For each record that is streamed, it runs every policy.
- In order to make sure the simulator runs smoothly, you need to make sure that the trace you are using is compatible with all the cases as this is not checked by the simulator yet.


## Configuration
You can configure the application by creating/editing the custom.yml file which can be found in the root folder of the project. If such a file does not exist, you can use default.yml as a reference in order to create one.
The configuration file contains the following fields:


- **policies:** This is a list of the policies you wish to simulate. Use the names of the policy classes.
- **cacheSize:** The size of the cache. Each policy will be simulated with the same cache size.
- **sizeInBytes:** True if the size of the cache is given in bytes, false if it's given as a maximum number of items the cache can store.
- **trace:** The name of the Trace you want to use.
- **printResultsToConsole:** Set this to true if you want the results of the simulation to be printed to the console.
- **resultsFilePath:** Select the path where you want the results to be saved. Make sure that the directory you select exists!
- **robinHoodDelta:** delta parameter for the RobinHood cache policy.

Note: The RobinHood cache policy can only be simulated using the RobinHood trace file. If RobinHood is run on another trace file, the program will be forced to terminate. Also, running another policy on the RobinHood trace file will end up giving wrong results as this trace file is intended to be run only with the RobinHood policy.