# Lexnur

Free offline dictionaries for Android and iOS: pick monolingual or translation dictionaries, download them once, and look words up without a connection. English, Arabic, French, Japanese and Chinese.

<a href="https://play.google.com/store/apps/details?id=com.lexnur">Get it on Google Play</a> · <a href="https://apps.apple.com/app/id6821428048">Download on the App Store</a> · https://lexnur.com

<table>
  <tr>
    <td><img src="fastlane/screenshots/ios/en-US/1_search-en_iphone69.png" width="200" alt="English search"></td>
    <td><img src="fastlane/screenshots/ios/en-US/3_entry-ar_iphone69.png" width="200" alt="Arabic entry with English definitions"></td>
    <td><img src="fastlane/screenshots/ios/ar-SA/1_search-ar_iphone69.png" width="200" alt="Arabic interface search"></td>
    <td><img src="fastlane/screenshots/ios/en-US/5_library_iphone69.png" width="200" alt="Dictionary library and downloads"></td>
  </tr>
</table>

Dictionary data comes from open sources (Open English WordNet, Wiktionary via Kaikki, and others), each under its own licence (CC BY / CC BY-SA); see [docs/SOURCES.md](docs/SOURCES.md) for sources, licences and attribution.

## Development

Start with [AGENTS.md](AGENTS.md) (layout, setup, worktree rules), then:

- [docs/RELEASING.md](docs/RELEASING.md) — shipping an app update to the stores.
- [pipeline/README.md](pipeline/README.md) — building and publishing dictionary packages.
- [docs/CATALOG.md](docs/CATALOG.md), [docs/SOURCES.md](docs/SOURCES.md), [docs/HOSTING.md](docs/HOSTING.md) — formats, data sources, hosting.

Setup: `mise install && pnpm install && bundle install`; `just --list` shows the commands.

## License

The code is under the [MIT License](LICENSE). The dictionary data is not: each source keeps its own licence, listed in [docs/SOURCES.md](docs/SOURCES.md).
