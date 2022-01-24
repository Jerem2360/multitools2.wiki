submodule `multitools.external`:

* `@DllImport(file: str, flags: Flag = ..., funcflags: Flag = ...)`

    Quickly load an external library with custom arg types and return types.

    Arg types and return types are based on the decorated function's annotations. 

    Optional flags can also be passed in.

* `class CType(metaclass=MultiMeta)`

    The base type of the C type hierarchy.

    This class cannot be instantiated and contains base functionality
for its subclasses as folows: