Symphony allows model declarations to be split across files. 

Discovery of the full set of files that comprise a model declaration begins with a single file and proceeds by including all files that are discoverable via `include` declarations.

Declaration order does not matter so it is not necessary to insert the content of a discovered file at the point where it was included. Instead, we need to simply explore all includes to find all files and parse all files as they are, maintaining position information for all parsed elements of the files (file path, row and column) and then combine the declarations from those files into a complete model declaration.

## Includes statements

Include statements have the form:

```symphony
include "FILE_PATH"
```

where FILE_PATH *MUST* be either an absolute path to another file or a relative path to another file, resolved **relative to the file that contains the include declaration**.

All files included in the set of files *MUST* only contain Symphony declarations.

**Should we impose rules on the FILE_PATH format to make sure that models are portable across operating systems? This will be determined based upon testing.**

