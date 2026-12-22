# Synx syntax highlighting

Open a `.synx` file to highlight it with your editor's theme. The same
TextMate rules support `synx` and `synx-reject` code fences in the Markdown
source editor in VS Code and compatible hosts.

[Download all formats](https://github.com/Synext-Solution/synx-highlighting/releases/tag/v0.0.0) · [Checksums](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/SHA256SUMS)

## Choose an editor

| Editor | Installation |
| --- | --- |
| VS Code, Cursor, VSCodium and compatible editors | Download [the VSIX](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synx-highlighting-0.0.0.vsix) and choose **Extensions → Install from VSIX…**. |
| IntelliJ IDEA and other JetBrains IDEs with TextMate Bundles | Extract [Synx.tmbundle.zip](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx.tmbundle.zip). In **Settings → Editor → TextMate Bundles**, add the extracted `Synx.tmbundle` directory. |
| TextMate | Extract [Synx.tmbundle.zip](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx.tmbundle.zip) and open the bundle. |
| Eclipse with TM4E | Open **Preferences → TextMate → Grammar → Add** and choose [Synx.tmLanguage](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx.tmLanguage). Match `*.synx`, select the workspace default for those files and reopen the editor. |
| Sublime Text 4 | Save [Synx.sublime-package](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx.sublime-package) in **Installed Packages**. For Package Control, use **Add Repository** with [this repository URL](https://raw.githubusercontent.com/Synext-Solution/synx-highlighting/main/package-control.json) and install **Synx**. |
| Visual Studio on Windows | Extract [Synx-Visual-Studio.zip](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx-Visual-Studio.zip) into `%USERPROFILE%\.vs\Extensions` and reopen the source file. |
| Notepad++ | Download [the user-defined language](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx-NotepadPlusPlus.xml), select **Language → User Defined Language → Define your language → Import**, and restart the editor. |
| Kate and KWrite | Save [the syntax definition](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synx-kate.xml) in `~/.local/share/org.kde.syntax-highlighting/syntax/` on Linux or `%LOCALAPPDATA%\org.kde.syntax-highlighting\syntax\` on Windows. Restart the editor. |
| GNOME Text Editor and other GtkSourceView editors | Save [synx.lang](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synx.lang) in `~/.local/share/gtksourceview-5/language-specs/` or `~/.local/share/gtksourceview-4/language-specs/` for version 4. Restart the editor. |
| Micro | Save [synx.yaml](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synx.yaml) in the `syntax` directory of your Micro configuration, usually `~/.config/micro/syntax/`. |
| GNU nano | Download [synx.nanorc](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synx.nanorc) and run `nano --rcfile synx.nanorc` from the download directory. For regular use, add an `include` line with its quoted absolute path to your nanorc file. |

The VSIX contains declarative rules only. It provides syntax highlighting
in source editors. Markdown preview and semantic language services are
separate host features. Use one Synx grammar per editor.

## Documents and terminals

| Host | Installation |
| --- | --- |
| Pandoc | Download [synx-kate.xml](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synx-kate.xml) and pass `--syntax-definition=synx-kate.xml` when converting Markdown with `synx` fences. |
| Typst | Download [Synx.sublime-syntax](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx.sublime-syntax) and supply its path to the `syntaxes` parameter of `raw`. Use `synx` as the language tag. |
| bat | Put [Synx.sublime-syntax](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx.sublime-syntax) in the `syntaxes` subdirectory of the folder printed by `bat --config-dir`, then run `bat cache --build`. |

Editors choose colors from their themes. Available token categories vary
by host. Notepad++ uses a fixed palette and can miss character literals,
numeric separators and a final keyword without a delimiter. Its strings
do not distinguish embedded expressions. GNU nano and Micro approximate
nested comments and interpolation. Nano highlights strings on one line
and can carry a block comment marker inside a line comment onto later lines.
Sublime syntax uses bounded lookahead for deeply nested generic paths
and contract bindings.

## Shiki and TextMate hosts

Use the [Synx JSON grammar](https://raw.githubusercontent.com/Synext-Solution/synx-highlighting/v0.0.0/syntaxes/synx.tmLanguage.json)
for `source.synx` or the [XML grammar](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/Synx.tmLanguage).
The [Markdown injection](https://raw.githubusercontent.com/Synext-Solution/synx-highlighting/v0.0.0/syntaxes/markdown.tmLanguage.json)
targets `text.html.markdown` and requires the source grammar.
The [versioned CDN URL](https://cdn.jsdelivr.net/gh/Synext-Solution/synx-highlighting@v0.0.0/syntaxes/synx.tmLanguage.json)
serves the same JSON for web applications.

The [npm archive](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synext-solution-synx-grammar-0.0.0.tgz)
contains JSON data with no runtime dependencies. Install it directly with
`npm install https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synext-solution-synx-grammar-0.0.0.tgz`.
Load the JSON exported by `@synext-solution/synx-grammar` as a Shiki
language. The `/markdown` export contains the injection grammar.

## License

The highlighting rules and accompanying metadata in this distribution
are available under the [MIT License](https://github.com/Synext-Solution/synx-highlighting/blob/v0.0.0/LICENSE).
