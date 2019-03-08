

Cython debugging for TileDB-Py
- Debugging on Linux
  - Cython provides a cython-aware gdb frontend, cygdb:
    - https://cython.readthedocs.io/en/latest/src/userguide/debugging.html
  - However, gdb/cygdb are only practically useful on Linux, because gdb does not work well on newer versions of 
macOS.

- Debugging on macOS
  -  It is reasonably practical to single-step debug small sections of the Cython-generated C++ code. Some familiarity with the CPython object model is very helpful here.
  - The Cython option `Cython.Compiler.Options.``emit_code_comments` controls whether Cython emits a copy of the source code into the output C++ file; this is on by default and should be enabled for debugging. Each line of C++ code will be preceded by a commented-out version of the source Cython code.
  - In order to see all of the python code corresponding to C++ code while single-stepping, it is recommended to increase the lldb code-listing verbosity:
    
    ```      
    (lldb) settings set stop-line-count-before 8
    ```
  


Misc debugging
- Defining the following function will allow most tests to be copy-pasted into the REPL from `test_libtiledb.py`, and run directly:
    
    ```
    >>> import tiledb, numpy as np
    >>> self = lambda: None; self.path = lambda x: os.path.join("/tmp", x)
    >>> [paste non-indented test block, and run]
    ```
