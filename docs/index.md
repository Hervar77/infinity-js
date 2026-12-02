# INFINITY.JS V3 Documentation

Welcome to the INFINITY.JS documentation. Here, we will provide you with an introduction of how to set up a development environment for your own INFINITY.JS project, give an overview of the key concepts of the runtime and provide a complete API reference with a description of the runtime's namespaces, functions and constants.

!!! info "Documentation Version"
    This documentation is for **INFINITY.JS V3**. You can check your runtime version using:
    ```typescript
    console.info('Version: ' + infinity.version);
    ```
    See [infinity.version](api/infinity.md#infinity.version_property) for details.

## Quick Start

- **[Quick Reference Card](quick-reference.md)** - Concise reference for common operations, patterns, and syntax
- **[Getting Started](getting-started/index.md)** - Set up your development environment and create your first project
- **[Troubleshooting](troubleshooting.md)** - Solutions for common issues and problems

## Downloads

You can find the INFINITY.JS releases on [GitHub](https://github.com/Hervar77/infinity-js/releases). Each release contains the archive `infinity.zip` with the runtime binaries, examples, type definitions (`infinity.d.ts`) and the Visual Studio Code extension.

INFINITY.JS runs on **Windows x64** and **Linux x64** (Ubuntu 24.04 LTS or newer, glibc 2.38 or newer).

The Visual Studio Code extension for debugging INFINITY.JS programs is developed on [GitHub](https://github.com/Hervar77/infinity-vscode-extension), see [Debugging](getting-started/debugging.md).

## Bug reports

Should you encounter bugs in the runtime, please report them in the [issue tracker](https://github.com/Hervar77/infinity-js/issues).

## Getting Started

In the [Getting Started](getting-started/index.md) guide, we will describe how to set up the INFINITY.JS runtime, a basic project structure and an IDE with code completion and debugging support. We will also describe how to bundle your project with INFINITY.JS to create a complete release package of your project.

## Concepts

The [Concepts](concepts/index.md) section explains the general architecture and key concepts of the INFINITY.JS runtime.

## Example

In the [Example](example/index.md) section, you can find a basic example of how to build your own server with API services, database access, authentication and session management.

## API Reference

The [API Reference](api/index.md) contains a description of all the namespaces, functions and constants of the INFINITY.JS runtime.
