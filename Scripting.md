When you use as3shebang
=======================

```as3
#!/usr/bin/as3shebang -- 

import shell.*;
trace( "hello world" );
trace( "args:" + Program.argv );
```

usage:  
`$ ./myscript` and `$ ./myscript one two 1 2`


Alternative One
===============

```as3
#!
':' //; exec "$(which as3shebang)" -- "$0" "$@"

import shell.*;
trace( "hello world" );
trace( "args:" + Program.argv );
```

usage:  
`$ ./myscript` and `$ ./myscript one two 1 2`


Alternative Two
===============

```as3
':' //; exec "$(which redshell)" "$0" -- "$@"

import shell.*;
trace( "hello world" );
trace( "args:" + Program.argv );
```

usage:  
`$ ./myscript` and `$ ./myscript one two 1 2`