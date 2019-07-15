Base scripts define all the Command Line Conditionals, Definitions, Projects, and Project Groups available to use

Along with any Macros or Conditionals that will be included in every Project

The default.vgc file is checked each time PyQPC is run, which must be in the same location

***

### Command Line Conditionals:

These are conditionals you can enable on the command line with `/name`

```
$CommandLineConditionals
{
    FOO
    BAR
}
```

***

### Definitions

This sets the path for the Definitions file, which define the options used in the $Configuration block in project scripts.

```
$Definitions "path/to/definitions/file.def"
```

***

### Projects

Project Blocks define paths to project scripts, and you can have multiple paths in one block, usually with conditionals

Creating a block:
```
$Project "Project Name"
{
    "path/to/one/project_script.vpc"
    "path/to/other/project_script.vpc"   [$WINDOWS]
}
```

***

### Project Groups

Project Group Blocks define a groups of projects you may want to use

Creating a block:
```
$Group "Group Name"
{
    "Project Name"
    "Foo"
    "Bar"
}
```

You can also add multiple names onto a project group block to be used in any group matching that name

So this:
```
$Group "GroupOne"
{
    "Project Name"
    "Foo"
    "Bar"
}

$Group "GroupOne" "GroupTwo"
{
    "SomeOtherProject"
    "YetAnotherProject"
    "Baz"
}
```

Would result in all projects from GroupTwo to join into GroupOne, like this:
```
$Group "GroupOne"
{
    "Project Name"
    "Foo"
    "Bar"
    "SomeOtherProject"
    "YetAnotherProject"
    "Baz"
}

$Group "GroupTwo"
{
    "SomeOtherProject"
    "YetAnotherProject"
    "Baz"
}
```