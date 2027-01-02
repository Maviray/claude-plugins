# Maviray Claude Code plugins

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A [Claude Code](https://code.claude.com/docs/en/overview) plugin marketplace for Maviray's libraries. Its skills teach
Claude Code how to use them in your own project. With them, Claude uses each library's real API, such as the Blazor
components' parameters and theme tokens or the mapper's profiles, instead of hand-writing what the library already does
or guessing at its API.

## Plugins

| Plugin | Library | Skills | What Claude learns |
|---|---|---|---|
| `maviray-material` | [Maviray.Blazor.Components.Material](https://github.com/Maviray/blazor-ui-kit) | `maviray-blazor-components` | Every Mavi* component: parameters, methods, events, data models, keyboard and screen reader behaviour, and usage, so it reaches for the library before writing its own HTML. It also maps each component that 1.0 removed to the one that replaces it. |
| | | `material-css-styling` | Styling with the library's Tailwind 4 theme tokens, including the role colour tokens, and Material Design patterns, instead of raw hex values or stock palette colours. |
| `maviray-grid` | [MaviGrid](https://github.com/Maviray/blazor-ui-kit-pro) (`Maviray.Blazor.Components.Pro.Grid.*`) | `mavi-grid` | Server-paged data grids built from a model class: paging, sorting, filtering, column widths, hidden columns, the toolbar with its grid menu, row menus, links and buttons in cells, selection, the empty, error and loading states, access policies and audit. Install it together with `maviray-material`. |
| `maviray-mapper` | [Maviray.Mapper](https://github.com/Maviray/mapper) (`Maviray.Mapper`, `Maviray.Mapper.DependencyInjection`) | `maviray-mapper` | Object mapping with profiles: `CreateMap`, `ForMember`, `ForCtorParam`, `ForPath`, `MappingConfiguration`, `IObjectMapper` and `services.AddMapper`. It covers the behaviour that differs from AutoMapper, the common mistakes, the errors, and installing from the Maviray feed. |
| `maviray-pdf` | [Maviray.Pdf](https://github.com/Maviray/pdf) (`Maviray.Pdf` and its add-on packages `Maviray.Pdf.*`) | `maviray-pdf` | Creating PDF documents: invoices, letters and reports with tables over several pages, headers and page numbers, fonts, images, links, contents pages, PDF/A and Factur-X or ZUGFeRD e-invoices. It has every public type and member, the common mistakes and errors, the names that differ from QuestPDF's, and installing from the Maviray feed. |

Claude picks a skill when your request matches its description, for example "add a grid of orders", "build a form
with a date picker", "map these entities to DTOs" or "add a PDF download for this invoice". You can also run one directly, for example `/maviray-grid:mavi-grid`.

## Requirements

- Claude Code with plugin support (tested with 2.1.319).
- Git on your `PATH`: Claude Code fetches each plugin from its library's repository.

## Install

### For a team

Commit this to your project's `.claude/settings.json`, keeping only the plugins for the libraries the project uses:

```json
{
  "extraKnownMarketplaces": {
    "maviray": { "source": { "source": "github", "repo": "Maviray/claude-plugins" } }
  },
  "enabledPlugins": {
    "maviray-material@maviray": true,
    "maviray-grid@maviray": true,
    "maviray-mapper@maviray": true,
    "maviray-pdf@maviray": true
  }
}
```

Each developer trusts the folder when Claude Code asks, then installs the plugins once in their clone:

```
claude plugin install maviray-material@maviray --scope project
claude plugin install maviray-grid@maviray --scope project
claude plugin install maviray-mapper@maviray --scope project
claude plugin install maviray-pdf@maviray --scope project
```

### For yourself

In Claude Code:

```
/plugin marketplace add Maviray/claude-plugins
/plugin install maviray-material@maviray
/plugin install maviray-grid@maviray
/plugin install maviray-mapper@maviray
/plugin install maviray-pdf@maviray
```

`claude plugin list` (or `/plugin`) shows what is installed.

## Updates

Each plugin follows its library's `main` branch, which matches the library's latest release. Update the plugins when you
update the library packages, so the skills describe the version you use. To get the newest skills:

```
claude plugin marketplace update maviray
claude plugin update maviray-material@maviray
claude plugin update maviray-grid@maviray
claude plugin update maviray-pdf@maviray
```

## Where the skills live

Each plugin lives in its library's repository, under `plugins/`. Skills change in the same pull request as the API they
describe, so they can't fall behind it. This repository only lists the plugins, in
[.claude-plugin/marketplace.json](.claude-plugin/marketplace.json).

## Contributing

- Report a skill that's wrong or missing something, or improve one, in its library's repository: `plugins/maviray-material`
  in [blazor-ui-kit](https://github.com/Maviray/blazor-ui-kit), `plugins/maviray-grid` in
  [blazor-ui-kit-pro](https://github.com/Maviray/blazor-ui-kit-pro), `plugins/maviray-mapper` in
  [mapper](https://github.com/Maviray/mapper), `plugins/maviray-pdf` in [pdf](https://github.com/Maviray/pdf).
- To add a plugin to the catalog, add an entry to `.claude-plugin/marketplace.json` with a `git-subdir` source pointing
  at the plugin's folder, then run `claude plugin validate .` before opening a pull request.

## License

Free to use, copy, modify and share, including in commercial projects, as long as you credit Maviray by keeping the
copyright notice in copies of this work. The terms are the standard [MIT License](LICENSE).

The plugins' content comes from their libraries' repositories, which set its terms:

- `maviray-material`: MIT, like the Material library.
- `maviray-grid`: the [blazor-ui-kit-pro license](https://github.com/Maviray/blazor-ui-kit-pro/blob/main/LICENSE.txt).
  MaviGrid itself requires a paid license.
- `maviray-mapper`: MIT, like Maviray.Mapper.
- `maviray-pdf`: the [Maviray.Pdf Licence](https://github.com/Maviray/pdf/blob/main/LICENSE). The library is free for
  organisations with annual gross revenue below EUR 1,000,000 and in a few other cases; everyone else needs a
  commercial license.
