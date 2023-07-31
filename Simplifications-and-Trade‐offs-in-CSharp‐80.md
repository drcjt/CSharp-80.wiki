Here we describe the simplifications and trade-offs introduced in CSharp-80's .NET runtime when compared to the full .NET system.

# Multidimensional Arrays
Although an initial attempt was made to support multidimensional arrays it became evident that this is difficult due to the underlying complexity and memory usage with them. As such, multidimensional arrays are not supported, only [jagged arrays](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/jagged-arrays).

# Generics
Generics are not currently supported in CSharp-80, although there is limited support for generic methods. Adding support for full generic types would be useful as it should unlock the use of Span<T> types which could be very useful in the cpu/memory limited platforms that CSharp-80 targets.