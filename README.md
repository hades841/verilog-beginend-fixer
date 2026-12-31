# Verilog BeginEnd Fixer

**一键为 Verilog / SystemVerilog 补齐 `begin` / `end` 的 VS Code 扩展**

[English](https://github.com/hades841/verilog-beginend-fixer/blob/HEAD/README.en.md) · [中文](https://github.com/hades841/verilog-beginend-fixer/blob/HEAD/README.md)

[![VS Code](https://img.shields.io/badge/VS%20Code-%5E1.80.0-007ACC)](https://github.com/hades841/verilog-beginend-fixer/blob/HEAD/package.json)
[![Issues](https://img.shields.io/github/issues/hades841/verilog-beginend-fixer)](https://github.com/hades841/verilog-beginend-fixer/issues)
[![Stars](https://img.shields.io/github/stars/hades841/verilog-beginend-fixer?style=social)](https://github.com/hades841/verilog-beginend-fixer)

---

按下 `Ctrl+Alt+K`，扩展会为当前文件中的单语句控制结构补齐代码块。**默认通过 Vivado `xvlog` 校验后才更新编辑器。** 没有安装 Vivado 时，可在设置中关闭校验。

## 特性

- **补齐代码块** —— 支持 `always`、`if`、`else if`、`else` 和 `for`，可处理嵌套分支和同行单语句。
- **保留行尾注释** —— 将 `begin` 插在 `//` 之前，注释仍留在原控制语句旁。
- **自动查找依赖** —— 收集嵌套引用的头文件目录，按依赖顺序编译 SystemVerilog 包。
- **保留校验现场** —— 日志记录完整的转换结果、编译命令和 Vivado 输出，方便排查失败原因。

## 转换示例

转换前

```verilog
always @(posedge clk)
    if (!rst_n)
        data <= 0;
    else if (en) // update
        data <= din;
```

转换后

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

## 命令

| 命令 | Windows / Linux | macOS |
| :--- | :--- | :--- |
| `Verilog: Auto add begin-end` | `Ctrl+Alt+K` | `Cmd+Alt+K` |

## 使用方法

1. 安装扩展，在 VS Code 中打开工程根目录，方便扩展查找同级目录中的包。
2. 在设置中搜索 `verilog-helper.vivadoPath`，填写 Vivado 安装目录，例如 `D:\Vivado\2022.2`。如需跳过校验，只需将 `verilog-helper.enableVerilogValidation` 设为 `false`，无需填写路径。
3. 打开 `.v` 或 `.sv` 文件，按快捷键，或从编辑器右键菜单、命令面板中执行 **Verilog: Auto add begin-end**。
4. 检查编辑器中的改动，确认后保存。若校验失败，可从提示中找到日志路径。

> 命令处理当前文件的全部内容。快捷键和右键菜单要求编辑器语言模式为 Verilog 或 SystemVerilog。

## 设置

| 设置项 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `verilog-helper.enableVerilogValidation` | `true` | 启用 Verilog 校验。设为 `false` 时跳过 `xvlog`，直接应用转换结果。 |
| `verilog-helper.vivadoPath` | `""` | Vivado 安装目录或 `xvlog` 可执行文件的完整路径（Windows 下为 `xvlog.bat`） |
| `verilog-helper.vivadoTimeoutMs` | `120000` | 校验超时时间，单位为毫秒，最小值为 `1000` |
| `verilog-helper.vivadoIncludePaths` | `[]` | 额外的头文件搜索目录 |
| `verilog-helper.vivadoPackageFiles` | `[]` | 指定包定义文件，遇到同名包时优先使用 |

> **警告** 设为 `false` 后，扩展会跳过 `xvlog` 校验并直接应用转换结果，可能改变原有代码逻辑。请在保存前检查改动。

关闭校验时，在 `settings.json` 中加入以下设置。扩展会跳过依赖查找，已有的校验日志保持不变。

```json
{
  "verilog-helper.enableVerilogValidation": false
}
```

开启校验时，通常只需填写 `vivadoPath`。如果工程依赖公共头文件或外部包，可参考下面的 `settings.json`，将路径替换为实际位置。

```json
{
  "verilog-helper.enableVerilogValidation": true,
  "verilog-helper.vivadoPath": "D:\\Vivado\\2022.2",
  "verilog-helper.vivadoTimeoutMs": 120000,
  "verilog-helper.vivadoIncludePaths": ["common/include"],
  "verilog-helper.vivadoPackageFiles": ["shared/configPackage.sv"]
}
```

两个列表中的相对路径均以当前文件所属的工作区文件夹为基准。单独打开文件时，以源文件所在目录为基准。

## 工作原理

扩展先在内存中生成转换结果，开启校验时，再收集源文件目录和逐层引用的头文件目录。遇到 `import configPackage::*;` 或 `configPackage::member` 时，扩展会在工作区、源文件目录和头文件目录中查找已保存的 `.sv`、`.v`、`.svh` 和 `.vh` 文件，按包声明定位定义。

`xvlog` 先编译依赖包，再校验转换后的文件。找不到 `xvlog`、校验超时或编译失败时，编辑器内容保持不变。

> `xvlog` 检查语法和语义。逻辑功能是否一致，仍需结合实际工程的宏定义、依赖和仿真结果确认。

## 校验日志

每次校验都会覆盖 `.verilog-helper-logs/vivado-validation.log`。该路径位于工作区文件夹下，单独打开文件时位于源文件目录下。

如果 Vivado 提示找不到包，可在日志中检查包编译顺序、未解析的作用域引用和实际的 `xvlog` 命令。

## 环境要求

- VS Code `^1.80.0`
- 仅在开启校验时需要安装 Vivado，并能运行 `xvlog`

## 开发

```sh
npm ci           # 安装依赖
npm run compile  # 编译 TypeScript
npm test         # 编译并运行代码转换、Vivado 校验和包解析测试
```

## 贡献与反馈

欢迎在 [GitHub](https://github.com/hades841/verilog-beginend-fixer) 提交 Pull Request，通过 [Issues](https://github.com/hades841/verilog-beginend-fixer/issues) 反馈问题，或发邮件至 [1842384443@qq.com](mailto:1842384443@qq.com)。

## 版本记录

参见 [CHANGELOG.md](https://github.com/hades841/verilog-beginend-fixer/blob/HEAD/CHANGELOG.md)。
