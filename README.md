# Plumlang for Sublime Text

Syntax highlighting, comment toggling, indentation and a build system for
[Plumlang](https://plum.elixpo.com) `.plum` files in Sublime Text 4. Code
intelligence (errors as you type, hover, go to definition, rename,
completion, formatting) comes from the `plum lsp` language server through
the [LSP](https://packagecontrol.io/packages/LSP) package; see below.

The syntax highlights nested `#[ ... ]#` block comments, `##` doc
comments, strings with `{interpolation}` and `{value:format}` specs
(including strings inside interpolations and widths from an expression,
`{name:<{width}}`), `"""` strings, raw strings `r"..."` and `r"""..."""`,
`step` after a range (`99..=0 step -1`; elsewhere it is a name), the
names a tuple is taken apart into (`plant (q, r) = ...`), and every number
form, a tuple's item by number included (`pair.0`; `nested.0.1` is two
items, not a float). It works with any color scheme.

## Install

With [Package Control](https://packagecontrol.io): **Package Control:
Install Package**, then **Plumlang**.

By hand: clone this repository into your `Packages` folder
(**Preferences > Browse Packages...**) as `Plumlang`:

```
git clone https://github.com/plumlang/sublime-plum.git Plumlang
```

For running, checking and formatting you need the `plum` binary on your
`PATH`; see [the install guide](https://plum.elixpo.com).

## Build system

**Tools > Build System > Plumlang**, then `Ctrl+B` (`Cmd+B` on macOS).
`Ctrl+Shift+B` picks a variant:

| Variant | Runs |
|---|---|
| Plumlang | `plum run FILE` |
| Plumlang - Check | `plum check FILE`: every error, without running |
| Plumlang - Test | `plum test` in the project folder |
| Plumlang - Format | `plum fmt FILE`, in place |

Errors in the build output are linked: `F4` jumps to the next one.

## Language server

1. Install the **LSP** package with Package Control.
2. Open **Preferences > Package Settings > LSP > Settings** and add a
   `plum` client:

```jsonc
{
  "clients": {
    "plum": {
      "enabled": true,
      "command": ["plum", "lsp"],
      "selector": "source.plum"
    }
  }
}
```

If `plum` isn't on the `PATH` Sublime Text sees, give its full path in
`command`. Open a `.plum` file; the status bar shows `plum` when the
server is running. To format on save, add `"lsp_format_on_save": true` to
the LSP settings, or run **LSP: Format File** from the command palette.

The server gives diagnostics, hover, go to definition, references, rename,
completion, formatting and semantic tokens; see
[the language server guide](https://github.com/plumlang/plumlang/blob/main/docs/lsp.md).

## Settings

The package leaves indentation preferences to your Sublime Text settings.
To configure them specifically for Plumlang, open a `.plum` file and use
**Preferences > Settings - Syntax Specific**. `plum fmt` uses four spaces.

## Develop

`tests/` holds Sublime Text syntax tests: `syntax_test_plum.plum` checks
the scopes of each construct, and `syntax_test_sample.plum` is the shared
highlighting sample from
[plumlang/plumlang](https://github.com/plumlang/plumlang/tree/main/tests/highlight),
checked for invalid scopes. Run them with **Tools > Build** in a test file
(with this package installed as `Plumlang`); CI runs them on every push.

## License

Apache-2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE), which reserves
the Plumlang name and marks.
