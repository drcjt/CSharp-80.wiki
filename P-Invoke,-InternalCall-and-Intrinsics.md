# Overview
P/Invoke and InternalCall are two mechanisms to support calling unmanaged code from managed code.
Intrinsics are methods that can have their implementation replaced by the CSharp-80 compiler - this might be either by generated IL or by native code.

# P/Invoke
P/Invoke is a technology that allows you to access functions in unmanaged code. In the context of CSharp-80 this means you can call native Z80 assembly code. Note that only the older dllimport approach is supported and not the newer LibraryImport Attribute. Typically you declare the method and annotate it with the DllImport attribute. Only the EntryPoint field of the attribute is used and this defines the name of the Z80 assembly method to be invoked.

Here is an example in the System.Private.CorLib library used in CSharp-80:

```
[DllImport(Libraries.Runtime, EntryPoint = "WRITE")]
public static unsafe extern void WriteConsole(Int32 ch);
```

The EntryPoint in this example, WRITE, refers to the name of the assembly code routine that can be found in the CSharp-80 runtime for the TRS-80 platform [here](https://github.com/drcjt/CSharp-80/blob/main/ILCompiler/Runtime/TRS80/write.asm). Note that this particular assembly code routine has different Z80 code for the different platforms CSharp-80 supports - see [here](https://github.com/drcjt/CSharp-80/blob/main/ILCompiler/Runtime/ZXSpectrum/write.asm) for the ZX-Spectrum version. Currently this method is not implemented for the CP/M platform

If the method does not require different Z80 assembly code per platform then the code can reside in the main [runtime folder](https://github.com/drcjt/CSharp-80/tree/main/ILCompiler/Runtime).

Parameters are passed to the Z80 code on the stack in reverse order.

Given that the target platforms do not support a concept of dynamic link library, dll, then currently the dllName in the DllImportAttribute constructor is ignored. However, in the future CSharp-80 may be enhanced to use the dllName to perhaps refer to a filename that will contain the Z80 Assembly code allowing users to provide native method implementations without modifying CSharp-80. The System.Runtime.InteropServices.Libraries.Runtime string has been created as a placeholder to pass in as the dllName but it doesn't really matter what string is used for dllName currently.

# InternalCall methods
These are parts of the runtime that are implemented using native Z80 assembly code. If the method has both the InternalCall and RuntimeImport attributes then the name specified in the RuntimeImport attribute is used as the name of the Z80 assembly code routine to be invoked.

Here is an example from the System.GC class which wraps this [Z80 code](https://github.com/drcjt/CSharp-80/blob/main/ILCompiler/Runtime/GCGetTotalMemory.asm) to determine the size of the heap
```
[MethodImpl(MethodImplOptions.InternalCall)]
[RuntimeImport("GCGetTotalMemory")]
public static extern int GetTotalMemory();
```

By definition an internal call is implemented internally with the Common Language Runtime which is why there is no option to supply a dllName. This is what sets InternalCall apart from P/Invoke, however, CSharp-80's P/Invoke support doesn't use the dllName and so both calling mechanisms are currently very similar. In the future it is likely that P/Invoke support will be enhanced to allow reference to z80 code outside of the CSharp-80 runtime.

When deciding whether to use P/Invoke or Internal calls choose the mechanism depending on if the implementation of the method is internal to the CLR runtime or not. 

# Intrinsic methods
These are marked with the Intrinsic attribute and are implemented by the CSharp-80 compiler inserting virtual IL in place of the call to the method. An example of intrinsics are the methods in the Unsafe class which are turned into IL via the [UnsafeIntrinsics](https://github.com/drcjt/CSharp-80/blob/main/ILCompiler/IL/Stubs/UnsafeIntrinsics.cs) class.

This is the definition of the Internal.Runtime.CompilerServices.Unsafe.SizeOf<T>() method:

```
[Intrinsic]
public static int SizeOf<T>()
{
    throw new Exception();

    // sizeof !!0
    // ret
}
```

Note here how the method has code unlike the previous examples for P/Invoke and InternalCall. This code is replaced by the CSharp-80 compiler as part of the compilation process.

