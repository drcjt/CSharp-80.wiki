CSharp-80 uses a custom base class library as the AOT compiler is not sufficiently advanced to be able to compile the normal .NET class libraries from the dotnet/runtime repo.

# How to use custom base class library

TODO - put details on csproj changes required here.

# Deciding what goes into the custom base class library 
The key idea here is that any source code compilable against the CSharp-80 class libraries should also compile against .NET unchanged. To achieve this nothing should be added to CSharp-80 class library that is not part of the public API in .NET.

Note that this principle like all good rules has been broken in a few places currently although this has normally been due to lack of capabilities in the ahead of time compiler.

# Pay for what you use
Since we are using an ahead of time compiler then at compile time we can deduce what code in the custom base class library is required so you only pay, in terms of memory space, for the parts of the class library that your programs use. This is great as the custom base class library can continue to grow without major concern for the limitations of the target platform.