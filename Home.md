This is a wiki of the basic functions of mem.dll.




**Module**


-The class to create an instance of in your code:

`Module example = new Module();`



**Module.init(Process target)**


-Attaches to the target application
-You must always run this before using the other functions


E.g.: 
```
Process p = Process.GetProcessById(1234);
example.init(p);
```



**Module.write(IntPtr address, string typeofvalue, string value)**


-The function that writes to the specified address.
-The types of values are: string, int, double, float

E.g.: `example.write(0x0000F, "int", "9999");`



**Module.getadr(IntPtr address, int[] offsets)**


-This function takes the address and adds the offsets to it.
-It then returns the calculated address.

E.g.:

```
int[] offsets = {0xFFF,0x140};
example.getadr(process.MainModule.BaseAddress + 0x0000FF, offsets);
```

Hope this helps.