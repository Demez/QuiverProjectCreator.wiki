Base scripts define all the Command Line Conditionals, Definitions, Projects, and Project Groups available to use

Along with any Macros or Conditionals that will be included in every Project

The default.vgc file is checked each time PyQPC is run, which must be in the same location

***

### Command Line Conditionals:

These are conditionals you can enable on the command line with `/name`

```
cmd_conditionals
{
    FOO
    BAR
}
```

***

### Configurations:

These are configurations that will be defined as a macro set to 1 when parsing the project

```
configurations
{
    Debug
    Release
}
```

example use:
```
macro "CONFIG" "Debug" [$DEBUG]
macro "CONFIG" "Release" [$RELEASE]
```

***

### Projects

Project Blocks define paths to project scripts, and you can have multiple paths in one block, usually with conditionals

Creating a block:
```
project "Project Name"
{
    "path/to/one/project_script.qpc"
    "path/to/other/project_script.qpc"   [$WINDOWS]
}
```

***

### Project Groups

Project Group Blocks define a groups of projects you may want to use

Creating a block:
```
group "Group Name"
{
    "Project Name"
    "Foo"
    "Bar"
}
```

You can also add multiple names onto a project group block to be used in any group matching that name

So this:
```
group "GroupOne"
{
    "Project Name"
    "Foo"
    "Bar"
}

group "GroupOne" "GroupTwo"
{
    "SomeOtherProject"
    "YetAnotherProject"
    "Baz"
}
```

Would result in all projects from GroupTwo to join into GroupOne, like this:
```
group "GroupOne"
{
    "Project Name"
    "Foo"
    "Bar"
    "SomeOtherProject"
    "YetAnotherProject"
    "Baz"
}

group "GroupTwo"
{
    "SomeOtherProject"
    "YetAnotherProject"
    "Baz"
}
```

You can also add projects into folders in groups for ides/editors, useful for big projects
```
group "GroupOne"
{
    "Project Name"
    "Foo"
    "Bar"

    folder "Example"
    {
        "SomeOtherProject"
        "YetAnotherProject"
        "Baz"
    }
}
```