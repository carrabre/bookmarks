---
name: create-bookmark
description: Create a complete bookmark proposal for the cpzjunior/bookmarks repository from a URL — extract the page's real content, write equivalent Brazilian Portuguese and English descriptions, choose the folder and topic, and produce ready-to-paste entries for both README files. Use whenever the user wants to add, save, catalog, describe, classify or categorize a link or resource in this repository, or pastes a URL and asks where it belongs — even if they don't say "bookmark". Also covers partial requests such as only describing a link, only classifying it, or checking whether it already exists. Triggers include "adicionar bookmark", "novo link", "classificar esse link", "descrever esse site", "add this to the list".
---

# Create Bookmark

Turn a URL into a reviewable bookmark proposal for this repository: **extract → describe → classify → propose**. The workflow is read-only. It produces text for the user to review; it does not edit the repository.

`CONTRIBUTING.pt-BR.md` is the source of truth for where entries go and how they are written. Read it before classifying or proposing, and follow it where it differs from this file.

## Input

- `url` (required for a full run): an `http`/`https` link.
- Optional: a title or pasted page content when the page cannot be fetched.

Operations — infer from the request, default to the full run:

| Request | Steps to run |
|---|---|
| Add / create / catalog a link (default) | 1 → 2 → 3 → 4 |
| Only extract / summarize a link | 1 |
| Only describe (user supplies title/content) | 2 |
| Only classify (user supplies title/content) | 3 |
| Check whether a link already exists | 3.1 |

If a step needs input the user hasn't given (no URL or no usable content), ask for exactly that and stop.

## Step 1 — Extract

Read the page with an available web or browser tool, or `curl`. From that content only:

- Identify what the resource is: GitHub repository, tool, website, course, list, article or video.
- Determine its title:
  - GitHub repository: `owner/repo`, exactly as in the URL.
  - Article or video: the original, untranslated title, plus its author or channel. For YouTube, `https://www.youtube.com/oembed?format=json&url=<video url>` returns both.
  - Anything else: the resource's official name; trim site-name suffixes like " | Site" when they add nothing.
- For articles and videos, determine the language of the content (Portuguese or English).
- Write a concise factual summary of its purpose. Keep technical names intact; ignore ads, navigation and boilerplate.

If the page cannot be read or is too thin to identify the resource (JavaScript-only page, login wall, blocked bot), stop and ask for the title and a pasted summary. Never infer content from the URL alone or invent details.

## Step 2 — Describe

Write one Brazilian Portuguese description, then translate it to English. Both carry exactly the same information. Follow the description rules in `CONTRIBUTING.pt-BR.md`: one objective sentence, starting with a noun and no article, ending with a period, keeping established English terms such as "open source" and "self-hosted". Do not mix classification advice into the descriptions.

## Step 3 — Classify

1. **Check for duplicates.** Search every `README.md` and `README.pt-BR.md` in the repository, including media subfolders, for the exact URL and for the same resource under another URL (for example a project's GitHub repository and its documentation site). If found, report every location and stop, unless the user wants a duplicate.
2. **Choose the kind of folder.**
   - Something to read, watch or listen to (article, video) → the media folder (`articles/`, `videos/`), then the subfolder named after its subject. Videos must be individual videos, not channels or playlists.
   - Anything else → the subject folder at the repository root, by the resource's primary purpose, not its language or hosting platform.
3. **Find the folder.** Folders are the non-hidden directories containing `README.md` and `README.pt-BR.md`; their purposes are summarized in the tables of the root `README.pt-BR.md`. Read the candidate folder's README files before deciding.
4. **Choose the topic.** Pick the `##` heading in that folder that best fits. Use the exact heading text of each language file.
   - If two folders or topics are similarly plausible, ask the user.
   - If no folder fits, suggest a new kebab-case subject folder with its title in both languages. A new media subfolder must reuse an existing subject folder's name.
   - If a folder fits but no topic does, suggest a new heading in both languages.
   - Never create folders or headings without the user's approval.

## Step 4 — Propose

Return a single proposal in this shape (labels in the user's language):

```text
URL:            <url>
Título:         <title>
Pasta:          <folder path, e.g. security or videos/data>   (or "— nova, ver sugestão")
Tópico:         <PT heading> / <EN heading>                   (or "— novo, ver sugestão")
Justificativa:  <1–3 sentences>

Entrada para <folder>/README.pt-BR.md, sob "<PT heading>":
- [Title](url): Descrição em português.

Entrada para <folder>/README.md, sob "<EN heading>":
- [Title](url): English description.
```

For articles and videos, each entry starts with the language marker and includes the author:

```text
- 🇧🇷 [Título original (Autor)](url): Descrição.
```

Say where the entry goes in alphabetical order within the topic (ignoring case). Omit entry blocks that depend on a new folder or topic the user has not approved yet; give the suggestion and why it fits instead.

## Applying an approved proposal

Only when the user reviews a proposal and explicitly asks to apply it:

- Insert the entry in both language files, in alphabetical position within the topic.
- When creating a folder, add both README files with the language switcher header used by the other folders, and add the folder to the matching table in both root READMEs. For a new media subfolder, also add it to the media folder's index and include the breadcrumb line used by the other subfolders.
- Keep the files' existing line endings.

## Restrictions

- Read-only until the user approves a proposal and asks to apply it.
- Do not generate descriptions from assumptions or invent references, facts or URLs.
- If a later step fails, still show the results of the earlier steps.
