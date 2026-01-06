# User Input

CLIC provides interactive prompts through `CLIC.User_Input`.

## Non-Interactive Mode

The global `Not_Interactive` flag controls whether prompts wait for user input or use defaults:

```ada
CLIC.User_Input.Not_Interactive := True;  --  Use defaults, don't prompt
```

Typically controlled via a global switch:

```ada
CLIC.Subcommand.Define_Switch
  (Config,
   CLIC.User_Input.Not_Interactive'Access,
   "-n", "--non-interactive",
   Help => "Assume default answers for all prompts");
```

## Yes/No/Always Questions

### Answer Types

```ada
type Answer_Kind is (Yes, No, Always);
```

### Basic Query

```ada
Answer : CLIC.User_Input.Answer_Kind;

Answer := CLIC.User_Input.Query
  (Question => "Do you want to continue?",
   Valid    => (Yes => True, No => True, Always => False),
   Default  => Yes);

case Answer is
   when Yes    => --  User confirmed
   when No     => --  User declined
   when Always => --  User chose "always" (if enabled)
end case;
```

The `Valid` array controls which answers are accepted:

```ada
--  Yes/No only
Valid => (Yes | No => True, Always => False)

--  All three options
Valid => (others => True)

--  Yes/Always (no "No" option)
Valid => (Yes | Always => True, No => False)
```

## Multiple Choice

Present a numbered list of choices:

```ada
Choices : constant AAA.Strings.Vector :=
  AAA.Strings.Empty_Vector
    .Append ("Option A")
    .Append ("Option B")
    .Append ("Option C");

Selection : Positive;

Selection := CLIC.User_Input.Query_Multi
  (Question  => "Select an option:",
   Choices   => Choices,
   Page_Size => 10);

--  Selection is 1-based index into Choices
Put_Line ("You selected: " & Choices (Selection));
```

### Paging

When `Choices.Length > Page_Size`, the list is paginated with navigation options. `Page_Size` must be between 2 and 35.

In non-interactive mode, returns 1 (first choice).

## String Input

Prompt for a string with optional validation:

```ada
function Is_Valid_Email (Str : String) return Boolean is
begin
   return AAA.Strings.Contains (Str, "@");
end Is_Valid_Email;

Email : constant String :=
  CLIC.User_Input.Query_String
    (Question   => "Enter your email:",
     Default    => "user@example.com",
     Validation => Is_Valid_Email'Access);
```

If `Validation` is `null`, any input is accepted.

The `Default` value must pass validation (enforced by precondition).

In non-interactive mode, returns `Default` without prompting.

## Validated Input with Confirmation

For complex input that requires confirmation:

```ada
function Default_Answer (User_Input : String)
  return CLIC.User_Input.Answer_Kind
is
begin
   return (if User_Input'Length > 0 then Yes else No);
end Default_Answer;

function Is_Valid (User_Input : String) return Boolean is
begin
   return User_Input'Length <= 100;
end Is_Valid;

Result : CLIC.User_Input.Answer_With_Input :=
  CLIC.User_Input.Validated_Input
    (Question => "Enter a description:",
     Prompt   => "> ",
     Valid    => (Yes | No => True, Always => False),
     Default  => Default_Answer'Access,
     Confirm  => "Is this correct?",
     Is_Valid => Is_Valid'Access);

--  Result.Input contains the validated string
--  Result.Answer is Yes, No, or Always
```

## Continue or Abort

Pause execution until the user presses Enter or Ctrl-C:

```ada
CLIC.User_Input.Continue_Or_Abort;
```

In non-interactive mode, logs a trace message and continues.

## User Interrupt

When the user closes stdin (Ctrl-D), `User_Interrupt` is raised:

```ada
begin
   Answer := CLIC.User_Input.Query (...);
exception
   when CLIC.User_Input.User_Interrupt =>
      Put_Line ("Input cancelled");
      GNAT.OS_Lib.OS_Exit (1);
end;
```

## Answer Display

Convert an answer to its display string:

```ada
Put_Line ("Default: " & CLIC.User_Input.Img (Yes));
--  Output: "Default: Yes"
```
