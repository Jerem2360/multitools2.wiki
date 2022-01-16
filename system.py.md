submodule `multitools.system`:

* `class Library(metaclass=MultiMeta)`

   A class representing loaded external libraries.

   Supports files such as .lib or Standard .dll files.

   To load a library, use `msvcrt = Library.load("msvcrt.dll", flags=flags)`

   Once your library is loaded, you can reference and call it's functions using `printf = msvcrt.getfunc(function, flags=flags)`
   where 'function' is either the function name (`str`) or it's ordinal (`int`). This will return a callable associated with the corresponding
   function.

   **Be aware that no type checking is done and calling those functions could cause many weird problems
   if not correctly done.**

   When finished with the library, make sure to `msvcrt.free()` it from memory to avoid memory leaks.

   You can also initialize this class with an integer handle, but this is very advanced and not recommended.

   For a more handy implementation of this feature, see the '[external.Library](https://github.com/Jerem2360/multitools2/wiki/external.py)' class.

   Here is the complete example:

   > `from multitools import system`
   > 
   > `msvcrt = system.Library.load("msvcrt.dll")`
   > 
   > `printf = msvcrt.getfunc("printf")`
   > 
   > `printf(b"Hello")`
   > 
   > `msvcrt.free()`
