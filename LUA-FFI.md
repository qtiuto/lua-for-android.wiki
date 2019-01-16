The project is originally from https://github.com/facebookarchive/luaffifb ,and I copy it from https://github.com/dibyendumajumdar/ravi-ffi .
You can get some tutorial from the [luajit ffi page](http://luajit.org/ext_ffi.html).

The source of this project is [here](https://github.com/qtiuto/lua-for-android/tree/master/luaffi).

But there's still some change from the original lua ffi library:
 
1. From lua 5.3, int64 result is return as an integer from c call except for uintptr type.
2. A lua number ,when pass as a vararg, is firstly seen as an integer if it's equal to an integer then a floating point value. To pass a new integer floating point value in variadic argument passing, use ffi.new .
3. ffi.i64 and ffi.u64 is no longer available since lua 5.3 .
4. libgcc is not available on Android.
5. cData array can be iterate by ipairs or pairs and it's length can be retrieved by # operator now.
6. ffi.metatype should be called once you change any metafield of the metatable for the ctype.Note that the metatable won't be kept by the type.I use another table to store metafields.
7. several bugs are fixed.

Some known bugs:

1. null pointer in c/c++ is not equal to nil in lua.
1. complex number must be declared by ffi.new or ffi.cast.
1. directly pass integer lower than 0x100000000 as int64 integer in variadic argument passing in 32bit platform is not supported, cause it's resolved as int32 type.
