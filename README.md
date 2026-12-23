<div align="center">

# pike-introspect

**Ask [Pike](https://pike.lysator.liu.se/) what it knows** — look up modules, classes, functions and where they are defined, from Pike code or as JSON.

[![Release](https://img.shields.io/github/v/release/TheSmuks/pike-introspect?label=release&color=0066b8)](https://github.com/TheSmuks/pike-introspect/releases/latest)
[![CI](https://github.com/TheSmuks/pike-introspect/actions/workflows/ci.yml/badge.svg)](https://github.com/TheSmuks/pike-introspect/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/TheSmuks/pike-introspect/blob/main/LICENSE)

[Install](#install) · [Quick start](#quick-start) · [Functions](#functions) · [For AI agents](#for-ai-coding-agents) · [Contributing](./CONTRIBUTING.md)

</div>

---

## What it gives you

- **Answers from the running Pike.** You see what your installation really has, not what a manual says.
- **Source locations.** Find the file and line where a class or function is defined.
- **Inheritance included.** See what a class inherits and which methods come from its parents.
- **JSON when you want it.** Feed the results to editors, scripts and AI agents.

The [Pike Language Server](https://github.com/TheSmuks/pike-language-server) uses it to look up library symbols.

## Install

Install it with [pmp](https://github.com/TheSmuks/pmp), the Pike package manager, from your project folder:

```bash
pmp init     # only if the project has no pike.json yet
pmp install "github.com/TheSmuks/pike-introspect#v0.2.0"
```

Keep the `#v0.2.0`. An older tag is named `v1.0.0`, so without a version pmp picks that one, and it lacks source locations and `resolve_symbol`.

You need Pike 8.0.

## Quick start

Save this as `lookup.pike`:

```pike
import Introspect;

int main() {
  mapping file = describe_program(Stdio.File);
  write("Stdio.File has %d methods\n", sizeof(file->methods));

  mapping hit = resolve_symbol("Stdio.read_file");
  write("%s is a %s, line %d of %s\n",
        hit->name, hit->kind, hit->source_line, hit->source_file);
  return 0;
}
```

Run it with the project's modules on the path:

```bash
pmp run lookup.pike
```

```text
Stdio.File has 83 methods
Stdio.read_file is a function, line 2483 of /usr/local/pike/8.0.1116/lib/modules/Stdio.pmod/module.pmod
```

For a quick question, skip the file:

```bash
pike -M modules -e 'import Introspect; write("%O\n", search_symbols("Buffer"));'
```

## Functions

`import Introspect;` makes all of these available.

| You want to | Use |
|---|---|
| List modules | `list_modules()`, `list_stdlib_modules()` |
| See what a module contains | `describe_module(name)`, `list_programs(module)`, `list_functions(module)`, `list_constants(module)` |
| Find one symbol and its source | `resolve_symbol(name)` |
| Search by part of a name | `search_symbols(text)`, `search_programs(text)`, `search_functions(text)` |
| Inspect a class, function, object or value | `describe_program(program)`, `describe_function(function)`, `describe_object(object)`, `describe(value)` |
| Get JSON | `json_search(text)`, `json_module(name)`, `json_program(path)`, `json_function(path)` |

The [API reference](./skills/pike-introspection/references/introspection-api.md) describes each function and what it returns.

Searches cover the top-level modules. A nested module such as `Protocols.HTTP` is not found by searching, so use `describe_module("Protocols.HTTP")`.

## For AI coding agents

The repository includes a skill that teaches a coding agent to look up Pike's API instead of guessing:

```bash
npx skills add TheSmuks/pike-introspect
```

## Part of the Pike tooling family

| Project | What it does |
|---|---|
| [Pike Language Server](https://github.com/TheSmuks/pike-language-server) | Editor support for Pike in VS Code, Neovim, Helix and other LSP clients |
| [pike-fmt](https://github.com/TheSmuks/pike-fmt) | Code formatter for the command line and CI |
| [tree-sitter-pike](https://github.com/TheSmuks/tree-sitter-pike) | Fast, error-tolerant Pike parser |
| [pmp](https://github.com/TheSmuks/pmp) | Package manager for Pike modules |
| [PUnit](https://github.com/TheSmuks/punit-tests) | Unit-test framework |
| [pike-introspect](https://github.com/TheSmuks/pike-introspect) | Look up modules, classes and functions at runtime |

## Links

[Changelog](./CHANGELOG.md) · [Architecture](./ARCHITECTURE.md) · [Contributing](./CONTRIBUTING.md) · [Report an issue](https://github.com/TheSmuks/pike-introspect/issues) · [MIT License](./LICENSE)
