Symphony allows model declarations to be split across files.

Discovery of the full set of files that comprise a model declaration begins with a single file and proceeds by including all files that are discoverable via `include` declarations.

## Include declarations

Include declarations have the form:

```symphony
include "FILE_PATH"
```

where FILE_PATH *MUST* be either an absolute path to another file or a relative path to another file, resolved **relative to the file that contains the include declaration**.

All files included in the set of files *MUST* only contain Symphony declarations.

**Should we impose rules on the FILE_PATH format to make sure that models are portable across operating systems?**

