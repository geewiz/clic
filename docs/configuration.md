# Configuration

CLIC provides TOML-based configuration management through `CLIC.Config`.

## Configuration Instance

Create a configuration instance to hold key-value pairs:

```ada
Config_DB : CLIC.Config.Instance;
```

## Loading Configuration

Load configuration from TOML files using `CLIC.Config.Load`:

```ada
with CLIC.Config.Load;

CLIC.Config.Load.From_TOML
  (Config_DB,
   Origin => "global",
   Path   => "/etc/my_app/config.toml");

CLIC.Config.Load.From_TOML
  (Config_DB,
   Origin => "local",
   Path   => "config.toml");
```

The `Origin` parameter identifies where a value came from (useful for debugging and `--list` output).

Later loads override earlier values for the same key.

## Configuration Keys

Keys use dot notation for hierarchical organization:

```toml
[user]
name = "Alice"
email = "alice@example.com"

[build]
jobs = 4
verbose = true
```

Keys must satisfy `Is_Valid_Config_Key`:
- Alphanumeric plus `-`, `.`, `_`
- Cannot start or end with `-`, `.`, `_`
- Cannot contain `..`

## Reading Values

### Check if Defined

```ada
if Config_DB.Defined ("user.name") then
   --  Key exists
end if;
```

### Type-Safe Getters

Each getter returns the default if the key is missing or has the wrong type:

```ada
Name : constant String :=
  Config_DB.Get ("user.name", Default => "anonymous");

Jobs : constant TOML.Any_Integer :=
  Config_DB.Get ("build.jobs", Default => 1);

Verbose : constant Boolean :=
  Config_DB.Get ("build.verbose", Default => False);

Threshold : constant TOML.Any_Float :=
  Config_DB.Get ("analysis.threshold", Default => 0.5);
```

### String Representation

Get any value as a string:

```ada
Value_Str : constant String :=
  Config_DB.Get_As_String ("build.jobs", Default => "1");
```

## Value Origin

Track where a configuration value was loaded from:

```ada
Origin : constant String := Config_DB.Origin ("user.name");
--  Returns "global", "local", or "" if not defined
```

## Listing Configuration

Use `CLIC.Config.Info` to list configuration:

```ada
with CLIC.Config.Info;

--  List all keys and values
for Line of CLIC.Config.Info.List (Config_DB) loop
   Put_Line (Line);
end loop;

--  List with origin information
for Line of CLIC.Config.Info.List (Config_DB, Show_Origin => True) loop
   Put_Line (Line);
end loop;

--  Filter by regex pattern
for Line of CLIC.Config.Info.List (Config_DB, Filter => "user\..*") loop
   Put_Line (Line);
end loop;

--  List only keys
for Key of CLIC.Config.Info.List_Keys (Config_DB) loop
   Put_Line (Key);
end loop;
```

## Editing Configuration

Use `CLIC.Config.Edit` to modify configuration files:

```ada
with CLIC.Config.Edit;

--  Set a value (string parsed as TOML)
Success : Boolean :=
  CLIC.Config.Edit.Set
    (Path  => "config.toml",
     Key   => "user.name",
     Value => """Alice""");  --  TOML string syntax

--  Unset a value
Success :=
  CLIC.Config.Edit.Unset
    (Path  => "config.toml",
     Key   => "user.name");

--  Quiet mode (no error messages)
Success :=
  CLIC.Config.Edit.Unset
    (Path  => "config.toml",
     Key   => "user.name",
     Quiet => True);
```

### Typed Setters

For type-safe setting, instantiate `Set_Typed`:

```ada
function Set_Boolean is new CLIC.Config.Edit.Set_Typed
  (Value_Type => Boolean,
   TOML_Type  => TOML.TOML_Boolean,
   Image      => Boolean'Image);

Success := Set_Boolean ("config.toml", "build.verbose", True);
```

## Validation

Validate values during import with a `Check_Import` function:

```ada
function Check_Config (Key : CLIC.Config.Config_Key;
                       Value : TOML.TOML_Value)
                       return Boolean
is
begin
   if Key = "user.email" and then Value.Kind = TOML.TOML_String then
      return AAA.Strings.Contains (Value.As_String, "@");
   end if;
   return True;
end Check_Config;

CLIC.Config.Load.From_TOML
  (Config_DB,
   Origin => "local",
   Path   => "config.toml",
   Check  => Check_Config'Access);
```

Invalid values are skipped with an error message.

## Direct TOML Import

Import from a TOML table directly:

```ada
Config_DB.Import
  (Table  => TOML_Table,
   Origin => "environment",
   Check  => null);
```

## Clearing Configuration

Remove all configuration:

```ada
Config_DB.Clear;
```
