# Synx syntax highlighting

[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=synext-solution.synx-highlighting) · [npm](https://www.npmjs.com/package/@synext-solution/synx-grammar) · [Editor downloads](https://github.com/Synext-Solution/synx-highlighting/releases/tag/v0.0.0) · [Checksums](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/SHA256SUMS)

Highlight `.synx` files and fenced Synx blocks in Markdown. The grammar
distinguishes declarations, calls, types, literals, comments and expressions
inside strings. Your editor or renderer supplies the colors.

## VS Code and Markdown

Install **Synx Code and Markdown** from the Marketplace or run

```sh
code --install-extension synext-solution.synx-highlighting
```

Open a `.synx` file. If the status bar says **Plain Text**, choose **Synx**
from the language mode picker. For Markdown, use a language label on the
opening fence.

````markdown
```synx
// Place Synx source here.
```
````

`synx-reject` uses the same colors for intentionally invalid snippets.
The extension highlights the Markdown **source editor**. Each preview,
documentation site or repository viewer needs its own renderer support.
Use one Synx grammar per editor to avoid conflicting registrations.

## Shiki and web documentation

This example uses Node.js 24. Install the [grammar package](https://www.npmjs.com/package/@synext-solution/synx-grammar)
alongside Shiki. The grammar contains JSON data and has no runtime dependencies.

```sh
npm install @synext-solution/synx-grammar shiki
```

Save this example as `highlight.mjs`. Run `node highlight.mjs input.synx > output.html`
to render a file. For a documentation site, reuse the highlighter across pages.

```js
import { readFile } from 'node:fs/promises'
import { createHighlighter } from 'shiki'
import synx from '@synext-solution/synx-grammar' with { type: 'json' }

const source = await readFile(process.argv[2], 'utf8')
const theme = 'github-dark'
const highlighter = await createHighlighter({ langs: [synx], themes: [theme] })
try {
  console.log(highlighter.codeToHtml(source, { lang: synx.name, theme }))
} finally {
  highlighter.dispose()
}
```

| Import | Content |
| --- | --- |
| `@synext-solution/synx-grammar` | TextMate grammar for `source.synx`, with the `synx-reject` alias |
| `@synext-solution/synx-grammar/markdown` | Injection grammar for TextMate hosts using `text.html.markdown` |
| `@synext-solution/synx-grammar/configuration` | Comment markers, brackets and auto-closing pairs |

For a Markdown renderer, pass the body of each `synx` or `synx-reject` fence
to Shiki. A TextMate host can instead load the [source grammar](https://raw.githubusercontent.com/Synext-Solution/synx-highlighting/v0.0.0/syntaxes/synx.tmLanguage.json)
and the [Markdown injection](https://raw.githubusercontent.com/Synext-Solution/synx-highlighting/v0.0.0/syntaxes/markdown.tmLanguage.json) together.
The [versioned CDN](https://cdn.jsdelivr.net/gh/Synext-Solution/synx-highlighting@v0.0.0/syntaxes/synx.tmLanguage.json) serves the same source
grammar. The [npm tarball](https://github.com/Synext-Solution/synx-highlighting/releases/download/v0.0.0/synext-solution-synx-grammar-0.0.0.tgz)
is available for offline installation.

## More editors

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

The VSIX contains only declarative rules, editor configuration and package
metadata. It has no executable entry point or language server.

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

## License

The highlighting rules and accompanying metadata in this distribution
are available under the [MIT License](https://github.com/Synext-Solution/synx-highlighting/blob/v0.0.0/LICENSE).
