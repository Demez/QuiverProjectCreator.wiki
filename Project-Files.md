Files are added with the files block.

Example:
```
files
{
	folder "foo"
	{
		"bar.cpp"
		"bar.h"
	}
	
	"baz.cpp"
}
```
Folders are only used in IDE's for organization, you can have as many sub folders as you want.

To remove a file, use `-` before it, like this: `- "foo.cpp"`

***

You can have as many files in a single line as you want.

```
files
{
	folder "foo"
	{
		"bar.cpp" "bar.h"
	}
	
	"baz.cpp" \
	"baz.h"
}
```
The `\` connects the items across multiple lines.

***

You can also set compiler options for a specific file like this:
```
files
{
	"foo.cpp"
	{
		configuration
		{
			compiler
			{
				precompiled_header "create"
				precompiled_header_file "foo.h"
				precompiled_header_out_file "foo.pch"
			}
		}
	}
	
	"bar.cpp"
	{
		configuration
		{
			compiler
			{
				precompiled_header "use"
				precompiled_header_file "foo.h"
			}
		}
	}
}
```
(I don't like this that much, might remove the need to write configration and compiler.)