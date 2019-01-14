The project is originally from https://github.com/facebookarchive/luaffifb ,and I copy it from https://github.com/dibyendumajumdar/ravi-ffi .
You can get some tutorial from the [luajit ffi page](http://luajit.org/ext_ffi.html).

But there's still some change from the original one. 
1. From lua 53, int64 type is return as a integer from c call.
2. A lua number ,when pass as a vararg, is firstly seen as an integer if it's equal to an integer then a floating point value. To pass a new integer floating point value in variadic argument passing, use ffi.new .
3. ffi.i64 and ffi.u64 is on longer not available since lua 5.3 .
4. libgcc is not available on Android.
5. cData array can be iterate by ipairs or pairs and it's length can be retrieved by # operator now.
6. several bugs are fixed.

