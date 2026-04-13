ParFlow I/O is currently not structured and desperately could use a design of some kind.

# Key issues:

* Code replication is a problem, many #ifdef and if statements all over
* Input keys are created for every format and variable
* Adding new file format support requires massive amounts of new duplication

# New features desired:

* Should support a more module (class) structure
* Ideally adding new format support should just be implementing a new class for that format
* Should support both disk and in-situ visualization
* User selection of I/O should be simplified.

# Possible features

* Should concept of groups of variables?   
  * Rather than have user specify each variable specifically, group them so I/O could be turned on for "CLM" or other?


# Steve's Initial thoughts

Use a couple of key concepts:

## StateManager Class

The primary purpose of this class is to manage state variables (E.G. velocity, porosity).   The state would be removed from the modules.

Rational:

Over time access to state as moved beyond the modules, causing passing modules and/or moving state to the problem.   Centralizing will make it easier to access and enable an I/O manager to access all state.

Methods:

   // TODO need to figure out how to deal with different state (Vector, Vector2D etc) and what is supported
   // Register state variable
   StateID RegisterVariable(string name, Vector)

   // Accessors.   
   Vector GetVariable(string name)
   Vector GetVariable(StateID id)


## IOManager Class

This class manages which state should be written, at what time intervals and in what format.

   // Register an IO manager.   Makes the new format available for I/O.  Called at initialization based on build options.
   RegisterIOManager(string format, IOManager manager) 

   // Register to write specified state at the interval specified using the format specified.
   // Not a very good name
   RegisterWrite(string stateName, string formatName, TimeInterval interval)

   // Process IO for the current time and return time of next IO.
   // Based on all the registered writes, write output as desired.
   // Returned time is used to constrain time advancement.   Need to work on this to figure out how redo time loop.
   Time ProcessWrite(Time currentTime)
   TimeStep ProcessWrite(TimeStep currentTime)

   // TODO Need to think about reading

## IO Interface

This interface reads/writes state to a specific file format.   Each format type implements for the specific file format.

IO Interfaces are registered with the IOManager.

    // Write a vector
    // need to cover and generalize the existing writers; there are some minor differences
    WriteVector(string stateName, Vector vector)

    // Read a vector

