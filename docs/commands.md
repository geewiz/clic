# Commands

## Command Interface

Every command implements `CLIC.Subcommand.Command`. The interface requires these primitives:

| Primitive | Purpose |
|-----------|---------|
| `Name` | Command identifier (used on command line) |
| `Switch_Parsing` | How to parse switches |
| `Execute` | Command implementation |
| `Long_Description` | Detailed help text |
| `Short_Description` | One-line summary |
| `Usage_Custom_Parameters` | Custom usage suffix |

Optional:
| Primitive | Purpose |
|-----------|---------|
| `Setup_Switches` | Define command-specific switches |

## Command Names

Command names must match the `Identifier` subtype: alphanumeric characters plus `-`, `.`, and `_`.

```ada
subtype Identifier is String
  with Predicate => (for all C of Identifier
                     => C in 'a' .. 'z' | 'A' .. 'Z' |
                             '0' .. '9' | '-' | '.' | '_');
```

## Registration

Commands are registered with the subcommand instance:

```ada
Sub_Cmd.Register (new My_Command.Instance);
```

### Command Groups

Commands can be organized into groups:

```ada
Sub_Cmd.Register ("build", new Build_Command.Instance);
Sub_Cmd.Register ("build", new Clean_Command.Instance);
Sub_Cmd.Register ("test", new Test_Run.Instance);
```

## Built-in Help Command

CLIC provides a built-in help command:

```ada
Sub_Cmd.Register (new Sub_Cmd.Builtin_Help);
```

This enables:
- `my_app help` - List all commands
- `my_app help <command>` - Show command help
- `my_app help commands` - List all commands
- `my_app help topics` - List all help topics

## Help Topics

Help topics provide documentation accessible via `help <topic>`:

```ada
--  my_app-topics-example.ads
with AAA.Strings;
with CLIC.Subcommand;

package My_App.Topics.Example is
   type Instance is new CLIC.Subcommand.Help_Topic with null record;

   overriding function Name (This : Instance) return CLIC.Subcommand.Identifier
   is ("workflows");

   overriding function Title (This : Instance) return String
   is ("Common Workflows");

   overriding function Content (This : Instance) return AAA.Strings.Vector
   is (AAA.Strings.Empty_Vector
       .Append ("This topic describes common workflows...")
       .Append ("Each string in the vector is a paragraph."));
end My_App.Topics.Example;
```

Register help topics the same way as commands:

```ada
Sub_Cmd.Register (new My_App.Topics.Example.Instance);
```

## Aliases

Aliases map a name to a command with predefined arguments:

```ada
Sub_Cmd.Set_Alias ("ci", AAA.Strings.Empty_Vector
                          .Append ("build")
                          .Append ("--check"));
```

### Loading Aliases from Configuration

Aliases can be loaded from a TOML configuration:

```ada
Sub_Cmd.Load_Aliases (Config_DB, Root_Key => "alias");
```

With a configuration file:

```toml
[alias]
ci = "build --check"
ls = "list --all"
```

## Execution Flow

1. `Parse_Global_Switches` (optional) - Process global switches before command dispatch
2. `Execute` - Parse command line and run the matched command

```ada
procedure Execute is
begin
   Sub_Cmd.Parse_Global_Switches;

   --  React to global switches here (e.g., configure colors)

   Sub_Cmd.Execute;
end Execute;
```
