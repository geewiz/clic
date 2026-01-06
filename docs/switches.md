# Switches

Switches like `--verbose` or `-d 2` are defined using `Define_Switch` in either `Set_Global_Switches` (for global switches) or a command's `Setup_Switches` (for command-specific switches).

## Switch Types

### Boolean Switches

Store `True` when the switch is present:

```ada
type Instance is new CLIC.Subcommand.Command with record
   Verbose : aliased Boolean := False;
end record;

overriding procedure Setup_Switches
  (Cmd    : in out Instance;
   Config : in out CLIC.Subcommand.Switches_Configuration)
is
begin
   CLIC.Subcommand.Define_Switch
     (Config,
      Cmd.Verbose'Access,
      "-v", "--verbose",
      Help => "Enable verbose output");
end Setup_Switches;
```

The `Value` parameter controls what value is stored (default `True`):

```ada
CLIC.Subcommand.Define_Switch
  (Config,
   Cmd.Quiet'Access,
   "-q", "--quiet",
   Help  => "Suppress output",
   Value => True);  --  Quiet becomes True when -q is used
```

### String Switches

Store a string value:

```ada
type Instance is new CLIC.Subcommand.Command with record
   Output_File : aliased GNAT.Strings.String_Access;
end record;

overriding procedure Setup_Switches
  (Cmd    : in out Instance;
   Config : in out CLIC.Subcommand.Switches_Configuration)
is
begin
   CLIC.Subcommand.Define_Switch
     (Config,
      Cmd.Output_File'Access,
      "-o=", "--output=",
      Help     => "Output file path",
      Argument => "FILE");
end Setup_Switches;
```

The `=` suffix indicates the switch requires a value. Usage: `-o file.txt` or `--output=file.txt`.

### Integer Switches

Store an integer value:

```ada
type Instance is new CLIC.Subcommand.Command with record
   Jobs : aliased Integer := 1;
end record;

overriding procedure Setup_Switches
  (Cmd    : in out Instance;
   Config : in out CLIC.Subcommand.Switches_Configuration)
is
begin
   CLIC.Subcommand.Define_Switch
     (Config,
      Cmd.Jobs'Access,
      "-j:", "--jobs:",
      Help     => "Number of parallel jobs",
      Initial  => 1,    --  Value when switch not used
      Default  => 4,    --  Value when switch used without argument
      Argument => "N");
end Setup_Switches;
```

The `:` suffix indicates an optional argument. Usage:
- `-j` uses `Default` (4)
- `-j8` or `--jobs=8` uses the specified value

### Callback Switches

Invoke a callback when the switch is encountered:

```ada
procedure Handle_Include (Switch, Value : String) is
begin
   Include_Paths.Append (Value);
end Handle_Include;

CLIC.Subcommand.Define_Switch
  (Config,
   Handle_Include'Access,
   "-I=", "--include=",
   Help     => "Add include path (can be repeated)",
   Argument => "PATH");
```

### Switches Without Storage

Define a switch that only appears in help:

```ada
CLIC.Subcommand.Define_Switch
  (Config,
   Switch      => "-d",
   Long_Switch => "--debug",
   Help        => "Enable debug mode",
   Argument    => "LEVEL");
```

Use `CLIC.Command_Line.Getopt` to parse these manually.

## Switch Syntax

| Format | Meaning |
|--------|---------|
| `-x` | Short switch |
| `--long` | Long switch |
| `-x=`, `--long=` | Requires argument |
| `-x:`, `--long:` | Optional argument |

## Global Switches

Global switches are available to all commands. Define them in `Set_Global_Switches`:

```ada
Help_Switch : aliased Boolean := False;
No_Color    : aliased Boolean := False;

procedure Set_Global_Switches
  (Config : in out CLIC.Subcommand.Switches_Configuration)
is
begin
   CLIC.Subcommand.Define_Switch
     (Config,
      Help_Switch'Access,
      "-h", "--help",
      Help => "Display help");

   CLIC.Subcommand.Define_Switch
     (Config,
      No_Color'Access,
      Long_Switch => "--no-color",
      Help        => "Disable colored output");
end Set_Global_Switches;
```

### Suppressing Global Switches in Help

Set `Global_Options_In_subcommand_help` to `False` when instantiating to hide global switches from command-specific help:

```ada
package Sub_Cmd is new CLIC.Subcommand.Instance
  (...,
   Global_Options_In_subcommand_help => False);
```

## Switch Parsing Modes

Each command specifies how its arguments are parsed via `Switch_Parsing`:

### Parse_All

All arguments are parsed for switches (default behavior):

```ada
overriding function Switch_Parsing (Cmd : Instance)
  return CLIC.Subcommand.Switch_Parsing_Kind
is (CLIC.Subcommand.Parse_All);
```

### Before_Double_Dash

Switches are parsed only before `--`. Everything after `--` is passed as arguments:

```ada
is (CLIC.Subcommand.Before_Double_Dash);
```

Example: `my_app run --verbose -- --not-a-switch arg1`
- `--verbose` is parsed as a switch
- `--not-a-switch` and `arg1` are passed in `Args`

### All_As_Args

No switch parsing. Everything is passed as arguments:

```ada
is (CLIC.Subcommand.All_As_Args);
```

Useful for commands that wrap other tools or need raw arguments.

## Checking Global Switches

To check if a switch was defined as global:

```ada
if Sub_Cmd.Is_Global_Switch ("--help") then
   --  It's a global switch
end if;
```
