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

* `def external(library: str, function: str, flags=0) -> CFuncPtr`
   
   Load a function from an external library. This function is a shortcut for the 'Library' class.
   
   example:

   > `from multitools import system`
   >
   > `printf = system.external("msvcrt.dll", "printf")`
   > 
   > `printf(b"Hello World!")`

* namespace `SecretCtypes`
   
   Namespace containing some unreachable types of the ctypes module.
   
   * `class CData`

      The base class for all ctypes types.

   * `class PyCFuncPtrType(type)`

      meta type for C function pointers

   * `class CFuncPtr(CData, metaclass=PyCFuncPtrType)`

      Function pointer. This class is used to call functions from external libraries.

* `def is_an_admin() -> bool`
   
   Return whether the current process is running as administrator.

* `def runas_admin(file: str, *args: str, flags: int = 0) -> int`
   
   Execute the provided file as administrator, given the provided arguments.
   Launches the windows UAC (User Account Control) to ask user for the permissions.

   Returns the return value of the corresponding system call 'kernel32.ShellExecuteW()'. 
   
   Tip: if return value is greater than 32, this function has succeeded.

   _For more info, see [`ShellExecuteW()`](https://docs.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shellexecutew) from the Windows API._
