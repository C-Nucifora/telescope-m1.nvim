# telescope-m1.nvim

[Telescope](https://github.com/nvim-telescope/telescope.nvim) extension for [M1 script](https://github.com/C-Nucifora/m1-tools). Adds pickers for:

- **Workspace symbols** — fuzzy-search all channels, parameters, enums and functions in the loaded project
- **Component browser** — browse the project's component tree as an indented hierarchy
- **Call rates** — browse the project's execution rates and the scripts scheduled at each
- **Lint rules** — preview a rule's full `m1-lint --explain` rationale in-editor, open its docs, yank its code, or ignore it

The symbol and component pickers are powered by `m1-lsp`'s `workspace/symbol` —
the component browser presents the *same* data the toolchain builds from
`Project.m1prj`, so it never drifts from the project. The lint-rule list is kept
in sync with `m1-lint` (see [Staying in sync](#staying-in-sync)).

## Requirements

- Neovim ≥ 0.10
- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) 0.1.8, compatible with Neovim 0.10. Newer Telescope versions require newer Neovim releases.
- [m1-lsp](https://github.com/C-Nucifora/m1-lsp) running in the workspace (symbol/component pickers)
- Recommended: [nvim-m1](https://github.com/C-Nucifora/nvim-m1) — sets up `m1-lsp` and shares the
  canonical client name so the pickers find it automatically. Works with any
  setup that runs `m1-lsp`, but nvim-m1 is the turn-key path.

## Installation

```lua
-- lazy.nvim
{
  "C-Nucifora/telescope-m1.nvim",
  dependencies = {
    { "nvim-telescope/telescope.nvim", tag = "0.1.8" },
    "C-Nucifora/nvim-m1", -- recommended: starts m1-lsp + shares the client name
  },
  config = function()
    require("telescope").load_extension("m1")
  end,
}
```

## Usage

```lua
-- Workspace symbol picker
require("telescope").extensions.m1.workspace_symbols()

-- ...sliced server-side by an m1-lsp `workspace/symbol` facet: pass
-- `type` / `security` / `tag` / `rate` (and free-text `query`) and they reach
-- the LSP as `type:enum security:Tune …`, just like VS Code's symbol box.
require("telescope").extensions.m1.workspace_symbols({ type = "enum" })
require("telescope").extensions.m1.workspace_symbols({ security = "Tune" })
require("telescope").extensions.m1.workspace_symbols({ tag = "Engine" })
-- Multiword tags require an m1-lsp with quoted facet support.
require("telescope").extensions.m1.workspace_symbols({ tag = "Cooling Fan", query = "temperature" })
require("telescope").extensions.m1.workspace_symbols({ rate = "100Hz" })

-- Project component browser
require("telescope").extensions.m1.components()

-- Call-rate browser
require("telescope").extensions.m1.call_rates()

-- Lint rule picker
require("telescope").extensions.m1.lint_rules()

-- Typecheck T-code catalogue
require("telescope").extensions.m1.typecheck_rules()
```

Or via command palette:
```
:Telescope m1 workspace_symbols
:Telescope m1 workspace_symbols type=enum security=Tune
:Telescope m1 components
:Telescope m1 lint_rules
:Telescope m1 typecheck_rules
:Telescope m1 call_rates
```

### Picker mappings

| Picker | Key | Action |
| --- | --- | --- |
| workspace_symbols / components | `<CR>` | jump to the symbol's definition |
| components | `<C-f>` | (functions) jump to the backing script |
| components | `<C-s>` / `<C-t>` / `<C-u>` | set the entry's security / storage type / display unit (via nvim-m1 + m1-project) |
| components | `<C-r>` / `<C-d>` | rename / delete the component (via nvim-m1 + m1-project; delete confirms first) |
| components | `<C-q>` | set the entry's physical quantity (via nvim-m1 + m1-project) |
| components | `<C-e>` | edit another attribute — pick from validation / format / decimal places / display range / add tag / remove tag (via nvim-m1 + m1-project) |
| call_rates | `<CR>` | browse the scripts scheduled at the picked rate |
| call_rates | `<C-a>` | assign a script to the picked rate |
| lint_rules | preview | the rule's full `m1-lint --explain` rationale (no browser needed) |
| lint_rules | `<CR>` | open the rule's documentation |
| lint_rules | `<C-y>` | yank the rule code (e.g. `L004`) |
| lint_rules | `<C-i>` | append the code to the project's `.m1lint.toml` ignore list |
| typecheck_rules | `<CR>` | open the m1-typecheck rule documentation |
| typecheck_rules | `<C-y>` | yank the T-code (e.g. `T031`) |

## Staying in sync

This extension deliberately avoids re-implementing what the toolchain already
owns, so new M1 features show up here without code changes:

- **Symbols & components** come from `m1-lsp` (`workspace/symbol`). There is no
  separate `.m1prj` parser to fall out of date.
- **The lint-rule catalogue** is sourced from `m1-lint`: a test runs
  `m1-lint --rules --format json` and fails if `lua/telescope-m1/rules.lua`
  drifts from the binary (codes, names, fixability).
- **The rule-rationale preview** is sourced from `m1-lint --explain <code>` at
  runtime, so the in-editor "why" stays in lock-step with the binary too; with
  no `m1-lint` resolvable it degrades to the static one-line summary.
- **The LSP client name** is read from `nvim-m1` when present, so the two plugins
  can never disagree about which client to talk to.

## Development

```sh
scripts/test.sh   # headless plenary-busted suite
```

Tests use synthetic fixtures only — no project data is checked in.

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).

## Trademark

Independent, community-built open-source tooling for the MoTeC® M1 script
language. Not affiliated with, authorised, or endorsed by MoTeC Pty Ltd.
"MoTeC" and "M1" are trademarks of MoTeC Pty Ltd.

Component pickers use the M1 client attached to the buffer that opened them.
Multiple attached M1 clients are reported as ambiguous. Symbols, detail queries
and edits retain the originating project if you switch buffers while a picker or
prompt is open. Project editing and call-rate pickers require a `nvim-m1` version
with `project.bind_project`; older versions receive an update message before an
edit can run.
