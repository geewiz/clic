# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CLIC (Command Line Interface Components) is a reusable Ada library for building command-line applications with a git-like subcommand interface. It provides command parsing, configuration management (TOML-based), TTY formatting, and interactive user input.

## Build Commands

```bash
alr build                    # Build the library
cd example && alr build      # Build the example application
```

The project uses Alire (Ada Library Repository) as its package manager and GPRBUILD as its build system.

## Architecture

### Core Components (in `/src/`)

- **CLIC.Command_Line** - High-level command-line parsing (imported from GNAT FSF)
- **CLIC.Subcommand** - Defines `Command` and `Help_Topic` interfaces; `Switches_Configuration` wrapper around GNAT.Command_Line
- **CLIC.Subcommand.Instance** - Generic package for creating parser instances with customizable output callbacks
- **CLIC.TTY** - Terminal control using AnsiAda (colors, formatting, TTY detection)
- **CLIC.Config** - Configuration management with TOML backend, dot-notation keys, and origin tracking
- **CLIC.User_Input** - Interactive prompts (yes/no, multi-choice, validated input)

### Key Design Patterns

1. **Interface-based commands**: Commands implement the abstract `Command` interface
2. **Generic instantiation**: `CLIC.Subcommand.Instance` is instantiated with custom callbacks for output, errors, and TTY formatting
3. **Switch parsing modes**: `Parse_All`, `Before_Double_Dash`, `All_As_Args`

### Adding a New Command

1. Create a package extending `CLIC.Subcommand.Command`
2. Implement required primitives: `Name`, `Execute`, `Short_Description`
3. Optionally override: `Setup_Switches`, `Long_Description`, `Usage_Custom_Parameters`, `Switch_Parsing`
4. Register with the subcommand instance

## Dependencies

- `aaa` - String utilities
- `simple_logging` - Logging framework
- `ansiada` - ANSI color/formatting
- `ada_toml` - TOML parser

## Testing

The project uses functional testing via the example application in `/example/`. Run the example to verify behavior after changes.

## Code Style

- UTF-8 encoding throughout (compiler flag `-gnatW8`)
- Preelaboratable interfaces for compile-time instantiation
- Type predicates for validation (e.g., `Valid_Key`, `Valid_Command_Identifier`)
