Here we describe the simplifications and trade-offs introduced in CSharp-80's .NET runtime when compared to the full .NET system.

# Multidimensional Arrays
Although an initial attempt was made to support multidimensional arrays it became evident that this is difficult due to the underlying complexity and memory usage with them. As such, multidimensional arrays are not supported, only [jagged arrays](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/jagged-arrays).

# Generics
Generics are not currently supported in CSharp-80, although there is limited support for generic methods. Adding support for full generic types would be useful as it should unlock the use of Span<T> types which could be very useful in the cpu/memory limited platforms that CSharp-80 targets.

# Native size types
The native-size types (native int, native unsigned int, O, and &) are a mechanism in the CLI for deferring the choice of a value’s size. These data types exist as CIL types; CSharp-80 maps all of these to int16 as opposed to int32 or int64 in the normal .NET runtimes. This results in types such as IntPtr, UIntPtr, and unsafe pointer types all requiring only 2 bytes.

# Garbage collection
There is no support for garbage collection. Managed objects that require allocation on the heap make use of a simple bump pointer allocator.

# Exceptions
Currently a work in progress and requires the --exceptions option to be set. Exceptions can be be thrown, no support for exception handlers - all exceptions are dealt with as unhandled exceptions and dumped to the console causing the program to terminate.