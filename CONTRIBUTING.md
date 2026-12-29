# Contributing

Thanks for helping make this guide better. Small fixes are welcome, and you do not need to ask before sending one.

## What you can send

| Change | How |
| --- | --- |
| Typo, broken link, or unclear sentence | Open a pull request directly. |
| A wrong or outdated command | Open a pull request. Say which Git version you tested on. |
| A new recipe in [Short recipes](README.md#short-recipes) | Open a pull request directly. |
| A missing command or flag | Open a pull request, or open an issue first if you are unsure where it belongs. |
| A translation | Comment on the issue for your language so two people do not do the same work. See [Translations](#translations). |
| A new section or a reorganization | Open an issue first so we can agree on the shape. |

## How the guide is written

The guide is for people who are new to Git. Please match the style that is already there.

- **Plain English.** Use short sentences. Explain a Git word the first time it appears, or link to [Words Git keeps using](README.md#words-git-keeps-using).
- **One heading per command**, written as `` ### `git stash` ``, inside the numbered section it belongs to.
- **One sentence** under the heading that says what the command is for.
- **Examples in a `bash` code block.** Put a short `# comment` after a line when the flag is not obvious.
- **The same placeholders as the rest of the guide:** `<branch>`, `<hash>`, `path/to/file`.
- **Warn about data loss.** If a command can delete work or rewrite history, add a `> [!WARNING]` note that says what is lost.
- **Test every command** before you add it. The guide targets Git 2.50. If a command needs a newer or older version, say so.
- If you add a section, add it to the **Contents** table too.

## Sending a pull request

1. Fork the repository and create a branch named after the change, for example `fix/stash-typo` or `add/sparse-checkout`.
2. Make one change per pull request. Two unrelated fixes are easier to review as two pull requests.
3. Fill in the pull request template. For a command, say how you tested it and on which Git version (`git version`).
4. Check the rendered page on GitHub to make sure tables, links, and code blocks look right.

## Translations

Translations live in the `translations/` folder, one file per language, named `README.<code>.md` (for example `README.hi.md` or `README.es.md`).

- Translate the explanations. Leave commands, flags, file names, and code blocks in English. You can translate the `# comments`.
- Keep the same headings, order, and tables as the English `README.md`, so the two stay easy to compare.
- Write it yourself or review it carefully. Raw machine translation is not accepted.
- You can send a translation in parts. Start with "How Git thinks" through "Short recipes", and say in the pull request which sections it covers.
- At the top of the file, note the date of the English version you translated from.
- In your first pull request, replace your language's Google Translate link at the top of the English `README.md` with a link to your file.

## Reporting a problem

[Open an issue](https://github.com/BhawaniSingh029/git-commands-common-to-advanced/issues) with the section name, the command, what the guide says, and what Git actually did. Include your Git version and operating system.

## License

By contributing, you agree that your contribution is released under the [MIT License](LICENSE).
