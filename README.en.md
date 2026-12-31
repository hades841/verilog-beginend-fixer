# Verilog BeginEnd Fixer

**Add `begin` / `end` blocks to Verilog and SystemVerilog in VS Code with one shortcut.**

[English](https://github.com/hades841/verilog-beginend-fixer/blob/HEAD/README.en.md) · [中文](https://github.com/hades841/verilog-beginend-fixer/blob/HEAD/README.md)

[![VS Code](https://img.shields.io/badge/VS%20Code-%5E1.80.0-007ACC)](https://github.com/hades841/verilog-beginend-fixer/blob/HEAD/package.json)
[![Issues](https://img.shields.io/github/issues/hades841/verilog-beginend-fixer)](https://github.com/hades841/verilog-beginend-fixer/issues)
[![Stars](https://img.shields.io/github/stars/hades841/verilog-beginend-fixer?style=social)](https://github.com/hades841/verilog-beginend-fixer)

---

Press `Ctrl+Alt+K` to wrap single statements in the active file. **By default, the extension updates the editor only after Vivado `xvlog` validates the result.** You can disable validation to work without Vivado.

## Features

- **Wrap control statements** — Handle `always`, `if`, `else if`, `else`, and `for`, including nested branches and inline statements.
- **Keep comments in place** — Insert `begin` before a trailing `//` comment.
- **Find dependencies** — Collect nested include directories and compile SystemVerilog packages in dependency order.
- **Inspect failures** — Review the full transformed source, compiler command, and Vivado output in one log.

## Example

Before

```verilog
always @(posedge clk)
    if (!rst_n)
        data <= 0;
    else if (en) // update
        data <= din;
```

After

```verilog
always @(posedge clk) begin
    if (!rst_n) begin
        data <= 0;
    end
    else if (en) begin // update
        data <= din;
    end
end
```

## Command

| Command | Windows / Linux | macOS |
| :--- | :--- | :--- |
| `Verilog: Auto add begin-end` | `Ctrl+Alt+K` | `Cmd+Alt+K` |

## Usage

1. Install the extension and open the project root in VS Code so the extension can find packages in sibling directories.
2. Search Settings for `verilog-helper.vivadoPath` and enter your Vivado installation directory, such as `D:\Vivado\2022.2`. To skip validation, set `verilog-helper.enableVerilogValidation` to `false` instead.
3. Open a `.v` or `.sv` file. Use the shortcut or run **Verilog: Auto add begin-end** from the editor context menu or Command Palette.
4. Review the changes and save the file. If validation fails, the error message includes the log path.

> The command processes the entire active file. The shortcut and context menu require Verilog or SystemVerilog language mode.

## Settings

| Setting | Default | Description |
| :--- | :--- | :--- |
| `verilog-helper.enableVerilogValidation` | `true` | Validate with `xvlog` before applying edits. Set to `false` to skip validation. |
| `verilog-helper.vivadoPath` | `""` | Vivado installation directory or full path to `xvlog` (`xvlog.bat` on Windows) |
| `verilog-helper.vivadoTimeoutMs` | `120000` | Validation timeout in milliseconds, minimum `1000` |
| `verilog-helper.vivadoIncludePaths` | `[]` | Additional include directories |
| `verilog-helper.vivadoPackageFiles` | `[]` | Package files to use for external dependencies or duplicate package names |

> **Warning** Setting this option to `false` applies edits without `xvlog` validation. The changes may alter the original logic. Review the edits before saving.

To disable validation, add this setting to `settings.json`. The extension skips dependency discovery and leaves any existing validation log unchanged.

```json
{
  "verilog-helper.enableVerilogValidation": false
}
```

With validation enabled, start with `vivadoPath`. If your project uses shared headers or external packages, adapt these example paths in `settings.json`.

```json
{
  "verilog-helper.enableVerilogValidation": true,
  "verilog-helper.vivadoPath": "D:\\Vivado\\2022.2",
  "verilog-helper.vivadoTimeoutMs": 120000,
  "verilog-helper.vivadoIncludePaths": ["common/include"],
  "verilog-helper.vivadoPackageFiles": ["shared/configPackage.sv"]
}
```

Relative paths in both lists resolve from the workspace folder containing the active file, or from the source directory for standalone files.

## How it works

The extension builds the transformed source in memory and, when validation is enabled, collects the source directory and nested include directories. For references such as `import configPackage::*;` or `configPackage::member`, it searches saved `.sv`, `.v`, `.svh`, and `.vh` files in the workspace, source directory, and include directories for matching package declarations.

`xvlog` compiles the required packages before checking the transformed file. If the executable is missing, validation times out, or compilation fails, the editor stays unchanged.

> `xvlog` checks syntax and semantics. Verify functional behavior through simulation with your project's macros and dependencies.

## Validation log

Each validation overwrites `.verilog-helper-logs/vivado-validation.log` in the workspace folder or, for standalone files, the source directory.

For missing packages, check the package compilation order, unresolved scope references, and actual `xvlog` invocation in the log.

## Requirements

- VS Code `^1.80.0`
- Vivado with a working `xvlog` executable (only when validation is enabled)

## Development

```sh
npm ci           # Install dependencies
npm run compile  # Compile TypeScript
npm test         # Compile and test conversion, Vivado validation, and package resolution
```

## Contributions and feedback

Submit a pull request on [GitHub](https://github.com/hades841/verilog-beginend-fixer), report a problem in [Issues](https://github.com/hades841/verilog-beginend-fixer/issues), or email [1842384443@qq.com](mailto:1842384443@qq.com).

## Release notes

See [CHANGELOG.md](https://github.com/hades841/verilog-beginend-fixer/blob/HEAD/CHANGELOG.md).
