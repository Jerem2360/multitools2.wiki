submodule `multitools.functional`:

* `@needs_admin`

    Indicates that a function needs to execute as administrator.

* `@Decorator`

    Make the decorated function a more advanced decorator than builtin ones.
    Decorators created from this can accept arguments on decoration time and receive them properly.

    Example:

    > `@Decorator`
    >
    > `def DllImport(dec, file, flags=0): ...`

    Whatever this decorator does, the advanced decorator functionality allows this:

    > `@DllImport("kernel32.dll", flags=16)`
    >
    > `def LoadLibraryA(*args, **kwargs): ...`

    In this case, the `dec` parameter will receive the decorated `LoadLibraryA` function, while
    the `file` parmeter will receive `"kernel32.dll"`.
