# Getting Started with CLIC

CLIC (Command Line Interface Components) is a library for building command-line applications with git-style subcommands.

## Installation

Add CLIC to your Alire project:

```sh
alr with clic
```

## Minimal Application

A CLIC application requires four components:

1. A main procedure
2. A commands package that instantiates `CLIC.Subcommand.Instance`
3. At least one command implementation
4. Command registration

### Main Procedure

```ada
--  my_app.adb
with My_App.Commands;

procedure My_App is
begin
   My_App.Commands.Execute;
end My_App;
```

### Commands Package

The commands package instantiates `CLIC.Subcommand.Instance` with your application's settings:

```ada
--  my_app-commands.ads
private with Ada.Text_IO;
private with GNAT.OS_Lib;
private with CLIC.Subcommand.Instance;
private with CLIC.TTY;

package My_App.Commands is
   procedure Execute;
private
   procedure Set_Global_Switches
     (Config : in out CLIC.Subcommand.Switches_Configuration) is null;

   package Sub_Cmd is new CLIC.Subcommand.Instance
     (Main_Command_Name   => "my_app",
      Version             => "1.0.0",
      Set_Global_Switches => Set_Global_Switches,
      Put                 => Ada.Text_IO.Put,
      Put_Line            => Ada.Text_IO.Put_Line,
      Put_Error           => Ada.Text_IO.Put_Line,
      Error_Exit          => GNAT.OS_Lib.OS_Exit,
      TTY_Chapter         => CLIC.TTY.Info,
      TTY_Description     => CLIC.TTY.Description,
      TTY_Version         => CLIC.TTY.Version,
      TTY_Underline       => CLIC.TTY.Underline,
      TTY_Emph            => CLIC.TTY.Emph);
end My_App.Commands;
```

```ada
--  my_app-commands.adb
with My_App.Commands.Hello;

package body My_App.Commands is
   procedure Execute is
   begin
      Sub_Cmd.Execute;
   end Execute;
begin
   Sub_Cmd.Register (new Sub_Cmd.Builtin_Help);
   Sub_Cmd.Register (new My_App.Commands.Hello.Instance);
end My_App.Commands;
```

### A Simple Command

```ada
--  my_app-commands-hello.ads
with AAA.Strings;
with CLIC.Subcommand;

package My_App.Commands.Hello is
   type Instance is new CLIC.Subcommand.Command with null record;

   overriding function Name (Cmd : Instance) return CLIC.Subcommand.Identifier
   is ("hello");

   overriding function Switch_Parsing (Cmd : Instance)
     return CLIC.Subcommand.Switch_Parsing_Kind
   is (CLIC.Subcommand.Parse_All);

   overriding procedure Execute
     (Cmd : in out Instance; Args : AAA.Strings.Vector);

   overriding function Long_Description (Cmd : Instance)
     return AAA.Strings.Vector
   is (AAA.Strings.Empty_Vector.Append ("Prints a greeting."));

   overriding function Short_Description (Cmd : Instance) return String
   is ("Print a greeting");

   overriding function Usage_Custom_Parameters (Cmd : Instance) return String
   is ("");
end My_App.Commands.Hello;
```

```ada
--  my_app-commands-hello.adb
with Ada.Text_IO;

package body My_App.Commands.Hello is
   overriding procedure Execute
     (Cmd : in out Instance; Args : AAA.Strings.Vector)
   is
      pragma Unreferenced (Cmd);
   begin
      Ada.Text_IO.Put_Line ("Hello, World!");
   end Execute;
end My_App.Commands.Hello;
```

## Running the Application

```sh
$ my_app hello
Hello, World!

$ my_app help
USAGE
   my_app [global options] <command> [command options] [<arguments>]

COMMANDS
   hello   Print a greeting
   help    Shows help on the given command/topic

GLOBAL OPTIONS
   (none defined)
```

## Next Steps

- [Commands](commands.md) - Command interface, groups, and help topics
- [Switches](switches.md) - Boolean, string, and integer switches
- [Configuration](configuration.md) - TOML-based configuration management
- [Terminal](terminal.md) - Colors and formatting
- [User Input](user-input.md) - Interactive prompts
