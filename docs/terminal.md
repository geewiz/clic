# Terminal Colors and Formatting

CLIC provides terminal formatting through `CLIC.TTY`, built on the AnsiAda library.

## TTY Detection

CLIC automatically detects whether output is a terminal:

```ada
if CLIC.TTY.Is_TTY then
   --  Output goes to a terminal
end if;
```

### Disabling TTY

Force plain output even when a terminal is detected:

```ada
CLIC.TTY.Force_Disable_TTY;
```

## Color Control

### Enabling Colors

```ada
--  Enable if terminal supports colors
CLIC.TTY.Enable_Color (Force => False);

--  Force enable regardless of detection
CLIC.TTY.Enable_Color (Force => True);
```

### Disabling Colors

```ada
CLIC.TTY.Disable_Color;
```

### Checking Color State

```ada
if CLIC.TTY.Color_Enabled then
   --  Colors are active
end if;
```

## Predefined Formats

These functions return the input string wrapped with ANSI codes when colors are enabled, or plain text otherwise:

| Function | Appearance | Use Case |
|----------|------------|----------|
| `Bold` | **Bold** | Emphasis |
| `Dim` | Dimmed | Secondary information |
| `Italic` | *Italic* | Subtle emphasis |
| `Underline` | Underlined | Links, highlights |
| `Emph` | Bold cyan | Positive highlights |
| `OK` | Bold light green | Success indicators |
| `Warn` | Bold yellow | Warnings |
| `Error` | Bold red | Errors |
| `Description` | Light cyan | Descriptions |
| `Version` | Bold magenta | Version numbers |
| `URL` | Bold magenta | URLs (alias for Version) |
| `Terminal` | Amber | Shell commands |

```ada
Put_Line (CLIC.TTY.Error ("Build failed!"));
Put_Line (CLIC.TTY.OK ("All tests passed"));
Put_Line ("Version: " & CLIC.TTY.Version ("1.2.3"));
Put_Line ("Run: " & CLIC.TTY.Terminal ("alr build"));
```

## Semantic Formats

### Info

Prepends an info icon or "Note: " prefix:

```ada
Put_Line (CLIC.TTY.Info ("Remember to commit your changes"));
--  With colors: "ⓘ Remember to commit your changes"
--  Without:     "Note: Remember to commit your changes"
```

### Success

Prepends a checkmark or "Success: " prefix:

```ada
Put_Line (CLIC.TTY.Success ("Build completed"));
--  With colors: "✓ Build completed"
--  Without:     "Success: Build completed"
```

## Custom Formatting

Use `Format` for custom color and style combinations:

```ada
Put_Line (CLIC.TTY.Format
  (Text  => "Custom styled text",
   Fore  => CLIC.TTY.ANSI.Light_Blue,
   Back  => CLIC.TTY.ANSI.Default,
   Style => CLIC.TTY.ANSI.Bright));
```

### Available Colors

Access ANSI colors through `CLIC.TTY.ANSI`:

- `Default`
- `Black`, `Red`, `Green`, `Yellow`, `Blue`, `Magenta`, `Cyan`, `White`
- `Light_Black`, `Light_Red`, `Light_Green`, `Light_Yellow`, `Light_Blue`, `Light_Magenta`, `Light_Cyan`, `Light_White`

### Available Styles

- `Default`
- `Bright` (bold)
- `Dim`
- `Italic`
- `Underline`

## Conditional Text

Show different text based on TTY capability:

```ada
Put_Line (CLIC.TTY.Text_With_Fallback
  (Text     => "→ ",
   Fallback => "-> "));
```

## Integration with Subcommand.Instance

When instantiating `CLIC.Subcommand.Instance`, provide TTY formatting functions for help output:

```ada
package Sub_Cmd is new CLIC.Subcommand.Instance
  (...,
   TTY_Chapter     => CLIC.TTY.Info,
   TTY_Description => CLIC.TTY.Description,
   TTY_Version     => CLIC.TTY.Version,
   TTY_Underline   => CLIC.TTY.Underline,
   TTY_Emph        => CLIC.TTY.Emph);
```

For plain output without formatting, use `CLIC.Subcommand.No_TTY`:

```ada
package Sub_Cmd is new CLIC.Subcommand.Instance
  (...,
   TTY_Chapter     => CLIC.Subcommand.No_TTY,
   TTY_Description => CLIC.Subcommand.No_TTY,
   TTY_Version     => CLIC.Subcommand.No_TTY,
   TTY_Underline   => CLIC.Subcommand.No_TTY,
   TTY_Emph        => CLIC.Subcommand.No_TTY);
```

## Typical Setup

A common pattern for handling `--no-color` and `--no-tty` switches:

```ada
procedure Execute is
begin
   Sub_Cmd.Parse_Global_Switches;

   if No_TTY then
      CLIC.TTY.Force_Disable_TTY;
   end if;

   if not No_Color and then not No_TTY then
      CLIC.TTY.Enable_Color (Force => False);
   end if;

   Sub_Cmd.Execute;
end Execute;
```
