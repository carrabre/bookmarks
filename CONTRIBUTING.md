| 🇺🇸 [en](CONTRIBUTING.md) | 🇧🇷 [pt-BR](CONTRIBUTING.pt-BR.md) |
|---|---|

# Contributing

Contributions are welcome! The goal of this repository is to gather useful, relevant links that deserve to be discovered.

## Criteria

- Prioritize useful and less obvious resources.
- Include only public and accessible links.
- Avoid generic websites, social networks, and widely known services.
- Use the most appropriate folder and topic for each resource.
- Avoid duplicate entries: check whether the link already exists in any folder before adding it.

## Where to add

1. **Media:** if the resource is something to read, watch, or listen to (an article or video), use the media folder (`articles`, `videos`) and, inside it, the subject subfolder. For videos, include only individual videos, not channels or playlists.
2. **Subjects:** any other resource (tool, repository, website, course, or list) goes in the subject folder at the root, according to its primary purpose rather than the language or platform it is built with.
3. **Topic:** within the folder, choose the topic (`##`) that best describes the resource.

If no existing folder or topic fits, create a new one, keeping the same names in both languages. A new media subfolder must use the name of an existing subject folder. When creating a folder, add it to the matching table in the root READMEs.

## Format

Each folder has two files with the same links, in the same position:

- `README.pt-BR.md`: description in Brazilian Portuguese (canonical version).
- `README.md`: description in English.

Tools, repositories, websites, courses, and lists:

```markdown
- [Name](https://example.com/): Description.
```

Media (articles and videos), with the content's language and author:

```markdown
- 🇺🇸 [Original Title (Author)](https://example.com/): Description.
```

### Rules

| Item | Standard |
|---|---|
| GitHub repository title | `owner/repo`, as it appears in the URL. |
| Other resource titles | The resource's official name. |
| Media title | The original, untranslated title, followed by the author or channel in parentheses. |
| Media language | 🇧🇷 for Portuguese and 🇺🇸 for English, at the start of the line, in both files. |
| Description | One objective sentence about the resource's usefulness, starting with a noun and no article ("Collection of…", not "A collection of…") and ending with a period. |
| Technical terms | Keep established English terms in Portuguese descriptions, such as "open source" and "self-hosted". |
| Equivalence | The Portuguese and English descriptions must carry exactly the same information. |
| Order | Alphabetical within each topic, ignoring case. |

## How to contribute

1. Fork the repository.
2. Create a branch for your contribution.
3. Add the resource to both files in the chosen folder.
4. Open a Pull Request with a brief description of the change.

## License

By contributing, you agree that your contribution will be made available under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
