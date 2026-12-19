# nix-ast

[![CI](https://github.com/z1-0/nix-ast/actions/workflows/ci.yml/badge.svg)](https://github.com/z1-0/nix-ast/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/BSD--3--Clause-blue?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.7.0-informational?style=flat-square)](CHANGELOG.md)

Parse, inspect, transform, and evaluate Nix ASTs from Nix itself.

```nix
# Double every integer in config.nix and import the result
ast = builtins.head (lib.parse pkgs [ ./config.nix ]);

doubled = lib.traversal.transform (node:
  if lib.syntax.isConstant node && lib.syntax.isInt node.contents
  then lib.syntax.mkInt (node.contents.contents * 2)
  else node
) ast;

config = import (builtins.head (lib.render pkgs [ doubled ]));
```

`nix-ast` exposes the [hnix](https://github.com/haskell-nix/hnix) AST in Nix. Parsing, rendering, and evaluation go through a small Haskell CLI via IFD (Import From Derivation). Construction, pattern matching, conversion, and traversal are pure Nix.

**Links:** [API Reference](https://z1-0.github.io/nix-ast/api/) · [AST Reference](https://z1-0.github.io/nix-ast/ast/) · [CLI Reference](https://z1-0.github.io/nix-ast/cli.html) · [Changelog](CHANGELOG.md)

---

## Features

| Feature                    | Description                                                                            |
| -------------------------- | -------------------------------------------------------------------------------------- |
| **Parse**                  | Parse any Nix expression (file, string, or stdin) into a structured, typed AST         |
| **Render**                 | Convert an AST back to formatted, importable Nix code                                  |
| **Eval**                   | Evaluate ASTs using hnix's evaluator and get the results as JSON values                |
| **toAST**                  | Convert native Nix values (ints, strings, lists, attrsets) to AST nodes (pure, no IFD) |
| **fromAST**                | Convert an AST back to a native Nix value, the inverse of `toAST` (pure, no IFD)       |
| **Pattern Matching**       | Type-safe tag-based dispatch with `match ast { Tag = handler; _ = fallback; }`         |
| **Traversal**              | Recursive `transform`, `rewrite`, `universe`, `children`/`rebuild`, and `contexts`     |
| **Validated Constructors** | All `mk*` builders check argument types at runtime and throw descriptive errors        |
| **CLI Tool**               | `nix-ast eval` / `nix-ast parse` / `nix-ast render` for shell/pipe workflows           |

---

## Quick Start

Add `nix-ast` to your flake inputs:

```nix
inputs.nix-ast.url = "github:z1-0/nix-ast";
```

The library provides three API groups via `inputs.nix-ast.lib`:

| API                                      | Description                                   |
| ---------------------------------------- | --------------------------------------------- |
| `lib.parse` `lib.render` `lib.eval`      | IFD-based: bridge to hnix's parser/evaluator  |
| `lib.toAST` `lib.fromAST`                | Pure Nix: convert between Nix values and ASTs |
| `lib.match` `lib.syntax` `lib.traversal` | Work with AST nodes after construction        |

```nix
# Parse -> Transform -> Render
asts = lib.parse pkgs [./config.nix];
transformed = lib.traversal.transform (node:
  if lib.syntax.isConstant node && lib.syntax.isInt node.contents
  then lib.syntax.mkInt (node.contents.contents * 2)
  else node
) (builtins.head asts);
outPaths = lib.render pkgs [transformed];
config = import (builtins.head outPaths);

# Parse -> Evaluate (skip rendering)
result = lib.eval pkgs asts;
```

```nix
# Build an AST in pure Nix and convert it to a value
lib.fromAST (lib.syntax.mkSet false [
  (lib.syntax.mkNamedVar [ (lib.syntax.mkStaticKey "x") ] (lib.syntax.mkInt 1))
])
# => { x = 1; }
```

> [!NOTE]
> `parse`, `render`, and `eval` use IFD. They work in `nix build` and `nix eval`, not in restricted modes like `nix-instantiate --eval`.

### CLI

```bash
# Parse files from stdin (JSON array of paths)
echo '["./a.nix", "./b.nix"]' | nix-ast parse > asts.json

# Render AST back to Nix
nix-ast render --json '{"tag":"Constant","contents":{"tag":"Int","contents":42}}'

# Render batch to output directory
nix-ast render < asts.json --out-dir ./out

# Evaluate AST using hnix
nix-ast eval --json '{"tag":"Constant","contents":{"tag":"Int","contents":42}}'

# Pipe workflow: parse -> eval
cat paths.json | nix-ast parse | nix-ast eval
```

When stdin is a TTY and no direct flag is given, the CLI prints the subcommand help instead of hanging.

## Architecture

```mermaid
flowchart LR
    Nix[Nix code] --> API[lib.parse / render / eval]
    API --> CLI[nix-ast CLI, Haskell]
    CLI --> HNIX[hnix parser and evaluator]
    Nix --> Pure[toAST / fromAST / match / syntax / traversal]
```

`parse`/`render`/`eval` run the Haskell binary inside a derivation. `toAST`/`fromAST`/`match`/`syntax`/`traversal` run in pure Nix on the AST values.

## Installation

Use `nix run github:z1-0/nix-ast -- <command>` for the CLI, or add the flake input above for the library.

> [!TIP]
> Use the [Cachix](https://z1-0.cachix.org) cache to skip building from source. The binary is built against a **patched hnix 0.17**, so nixpkgs' cache can't substitute it.

```bash
cachix use z1-0
```

Or add it to your NixOS/home-manager config:

```nix
nix.settings = {
  substituters = [ "https://z1-0.cachix.org" ];
  trusted-public-keys = [ "z1-0.cachix.org-1:FS7lPgL0StRBOPrlu0RgdCL7LafUI23+U6Iivdw5QK8=" ];
};
```

## Limits

- `parse`/`render`/`eval` need IFD; restricted evaluation modes reject them.
- `fromAST` returns paths as strings, rejects recursive sets and plain `inherit` without a scope, and only interpolates `Str` nodes or plain text.
- `toAST` cannot convert functions or derivations.
- `eval` only returns JSON-serializable values.

## Learn more

- **[API Reference](https://z1-0.github.io/nix-ast/api/)**: parse, render, eval, construct, match, and traverse AST nodes
  - [Core Functions](https://z1-0.github.io/nix-ast/api/core-functions.html): `parse`, `render`, `eval`, `toAST`, `fromAST`
  - [Pattern Matching](https://z1-0.github.io/nix-ast/api/match.html): tag-based dispatch on node types
  - [Syntax](https://z1-0.github.io/nix-ast/api/syntax.html): runtime-validated constructors and predicates
  - [Traversal](https://z1-0.github.io/nix-ast/api/traversal.html): children, rebuild, transform, universe
- **[AST Reference](https://z1-0.github.io/nix-ast/ast/)**: every node type with fields, JSON representation, and examples
  - [Expr](https://z1-0.github.io/nix-ast/ast/expr/): 18 expression constructors
  - [Atom](https://z1-0.github.io/nix-ast/ast/atom/): primitive constants (Bool, Int, Float, Null, Uri)
  - [Binding](https://z1-0.github.io/nix-ast/ast/binding/): Inherit, NamedVar
  - [KeyName](https://z1-0.github.io/nix-ast/ast/key-name/): StaticKey, DynamicKey
  - [Params](https://z1-0.github.io/nix-ast/ast/params/): Param, ParamSet
  - [String](https://z1-0.github.io/nix-ast/ast/string/): DoubleQuoted, Indented
  - [Antiquoted](https://z1-0.github.io/nix-ast/ast/antiquoted/): Plain, Antiquoted, EscapedNewline
- **[CLI Reference](https://z1-0.github.io/nix-ast/cli.html)**: `nix-ast eval` / `nix-ast parse` / `nix-ast render`
