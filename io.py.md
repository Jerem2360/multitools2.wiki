submodule `multitools.io`:

* `class Stream(Generic[_T], metaclass=MultiMeta)`
   
   The base abstract class for all stream types.

* `class OStream(Stream, metaclass=MultiMeta)`

   Base abstract class for writable streams that support the `write(data: _T, **kwargs) -> int` method.

* `class IStream(Stream, metaclass=MultiMeta)`

   Base abstract class for readable streams that support the `read(size: int, **kwargs) -> _T` method and the `readline(**kwargs) -> _T` method.

* `class TextOutput(OStream[str], metaclass=MultiMeta)`

   Represents a text stream pointing to the provided `StrBuffer` object. Only supports writing.

* `class TextInput(IStream[str], metaclass=MultiMeta)`

   Represents a text stream pointing to the provided `StrBuffer` object. Only supports reading.

* `class TextIO(TextInput, TextOutput, metaclass=MultiMeta)`

   A text stream that supports both reading and writing.

* `class BytesOutput(OStream[bytes], metaclass=MultiMeta)`

   Represents a bytes stream pointing to the provided `BytesBuffer` object. Only supports writing.

* `class BytesInput(IStream[bytes], metaclass=MultiMeta)`

   Represents a bytes stream pointing to the provided `BytesBuffer` object. Only supports reading.

* `class BytesIO(BytesInput, BytesOutput, metaclass=MultiMeta)`

   A bytes stream that supports both reading and writing.

* `class FileOutput(OStream[str], metaclass=MultiMeta)`
   
   A stream pointing to a specific `FileBuffer` object. Only supports writing.

   file-specific fields:

   * `fileno: str` The integer file descriptor associated with the file.

   * `open: bool` Whether the file is open or not.

* `class FileInput(IStream[str], metaclass=MultiMeta)`

   A stream pointing to a specific `FileBuffer` object. Only supports reading.

   Same fields as `FileOutput`.

* `class FileIO(FileInput, FileOutput, metaclass=MultiMeta)`

   A combination of `FileInput` and `FileOutput`. Fields are not duplicated.

* `class Buffer(Generic[_T], metaclass=MultiMeta)`
  
   Base abstract class for all stream buffers.

* Classes `StrBuffer` and `BytesBuffer` are used by `Stream` objects for IO operations and store their own data.

* Class `FileBuffer` is also used by `Stream` objects but the provided file is passed to them for IO operations.  
   signatures:

   * `FileBuffer(fdescr: int, closefd: bool = None, encoding: str = sys.getdefaultencoding()) -> FileBuffer object`

   * `FileBuffer(fpath: str, closefd: bool = None, encoding: str = sys.getdefaultencoding()) -> FileBuffer object`

   File-specific fields:
   
   * `closed: bool` Whether the file is closed or not.

   * `fd: int` The underlying file descriptor.

   * `encoding: str` The encoding in which to encode and decode during IO operations. Defaults to [`sys.getdefaultencoding()`](https://docs.python.org/3/library/sys.html)

