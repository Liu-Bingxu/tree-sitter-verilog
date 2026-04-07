# tree-sitter-verilog (个人维护分支)

本仓库是 [tree-sitter/tree-sitter-verilog](https://github.com/tree-sitter/tree-sitter-verilog) 的一个个人维护分支，主要用于配合我的 VS Code 插件 [vscode-verilog-full](https://github.com/Liu-Bingxu/vscode-verilog-systemverilog) 进行语法解析的定制和修复。

## 与原仓库的主要区别

- 修正了多维数组索引的解析（如 `sig[idx1][idx2]`）
- 支持带参数的宏调用（如 ``macro(argument)`）

## 安装 tree-sitter CLI

要编译此解析器，你需要安装 tree-sitter 命令行工具。

### 方法一：使用 cargo（推荐）

1. 安装 Rust 工具链（如果尚未安装）：
```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   source "$HOME/.cargo/env"
```

2. 使用 cargo 安装 tree-sitter-cli：
```bash
   cargo install tree-sitter-cli
```

### 方法二：使用 npm（如果遇到 GLIBC 问题，请使用方法一）

```bash
   npm install -g tree-sitter-cli
```

## 编译 WASM

在仓库根目录执行以下命令：

```bash
   tree-sitter generate
   tree-sitter build --wasm
```

生成的 `tree-sitter-verilog.wasm` 文件将出现在当前目录，可直接用于 Web 环境或 VS Code 插件。

## 在项目中使用

### Node.js 项目

```javascript
   const Parser = require('tree-sitter');
   const Verilog = require('tree-sitter-verilog');
   const parser = new Parser();
   parser.setLanguage(Verilog);
   const tree = parser.parse('module top; endmodule');
```

### VS Code 插件中加载 WASM

```typescript
   import Parser from 'web-tree-sitter';
   await Parser.init();
   const wasmPath = path.join(__dirname, 'path/to/tree-sitter-verilog.wasm');
   const language = await Parser.Language.load(wasmPath);
   const parser = new Parser();
   parser.setLanguage(language);
```

## 验证修改是否生效

你可以使用以下命令快速测试一段 Verilog 代码的解析结果：

```bash
   echo 'module test; endmodule' | tree-sitter parse
```

如果解析成功，会输出语法树。

## 与上游同步

本分支不定期从上游合并更新。如需获取最新上游代码，请执行：

```bash
   git remote add upstream https://github.com/tree-sitter/tree-sitter-verilog.git
   git fetch upstream
   git merge upstream/master
```

## 许可证

[MIT](LICENSE)

[![CI][ci]](https://github.com/tree-sitter/tree-sitter-verilog/actions/workflows/ci.yml)
[![discord][discord]](https://discord.gg/w7nTvsVJhm)
[![matrix][matrix]](https://matrix.to/#/#tree-sitter-chat:matrix.org)
[![crates][crates]](https://crates.io/crates/tree-sitter-verilog)
[![npm][npm]](https://www.npmjs.com/package/tree-sitter-verilog)

# tree-sitter-verilog

SystemVerilog grammar for [tree-sitter](https://github.com/tree-sitter/tree-sitter).

## References

- https://en.wikipedia.org/wiki/Verilog
- http://tree-sitter.github.io/tree-sitter/creating-parsers

## Install

```
npm i tree-sitter-verilog
```

## Test

SystemVerilog Test Suite report: https://symbiflow.github.io/sv-tests

[ci]: https://img.shields.io/github/actions/workflow/status/tree-sitter/tree-sitter-verilog/ci.yml?logo=github&label=CI
[discord]: https://img.shields.io/discord/1063097320771698699?logo=discord&label=discord
[matrix]: https://img.shields.io/matrix/tree-sitter-chat%3Amatrix.org?logo=matrix&label=matrix
[npm]: https://img.shields.io/npm/v/tree-sitter-verilog?logo=npm
[crates]: https://img.shields.io/crates/v/tree-sitter-verilog?logo=rust
