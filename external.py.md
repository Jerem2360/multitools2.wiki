submodule `multitools.external`:

* `@DllImport(file: str, flags: Flag = ..., funcflags: Flag = ...)`

    Quickly load an external library with custom arg types and return types.

    Arg types and return types are based on the decorated function's annotations. 

    Optional flags can also be passed in.

* `class CType(metaclass=MultiMeta)`

    The base type of the C type hierarchy.

    This class cannot be instantiated and contains base functionality
for its subclasses as folows:

    * class attribute `__c_origin__: type[CData]`

        The ctypes type associated with this type.

    * class attribute `__py_origin__: type`

        The python builtin type associated with this type.

    * class attribute `__instance_type__: type[CInstanceType]`

        The C instance type associated with this type.

    * class attribute `__tpname__: str`

        The C name of the type.

    * class attribute `__tpwords__: list[str]`

        The list of words currently representing the type. Used to format type specifications.

    * class attribute `__extra__: dict[str, Any]`

        Extra data that can be stored into the type.

    * `@classmethod def __new__(cls, *args, **kwargs) -> CInstance`

        Instantiate a new C instance from it's corresponding C type. The `CType` type cannot be instantiated.
C instances are of a seperate python type of their corresponding type for clarity reasons.

    * `@classmethod def __to_py__(cls, instance: CInstanceType) -> object`

        Convert an instance to it's python corresponding value.

    * `@classmethod def __to_c__(cls, instance: CInstanceType) -> CData`

        Convert an instance to it's compatible value for argument passing.

    * `@classmethod def __detail__(cls, *args: Any) -> type[CType]`

        Support for fully implemented generics with runtime type-checking.

    * `@classmethod def __from_c__(cls, c_instance: Optional[CData]) -> CInstanceType`

        Convert a C function's return value to it's corresponding C instance.


    Methods not listed here are either self-explanatory or documented directly in the library code.

* `class CInstanceType(metaclass=MultiMeta)`

    Every `CType` subtype must have a corresponding `CInstanceType` subtype referenced into their `__instance_type__`
attribute. 

    The `CInstanceType` class is by consequence the base class for every C instance type. It stores all the data
specifically related to the instance, and not the type. 
It contains base functionality for it's base classes as follows: