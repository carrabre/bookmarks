---
name: search-bookmarks
description: Search the cpzjunior/bookmarks collection and answer with matching entries — by need ("a self-hosted analytics tool"), subject, name, author, media type (videos, articles) or content language. Use whenever the user asks what the repository has about something, wants a recommendation from their saved links, or asks to find, list or browse bookmarks — even if they don't say "bookmark" or "search". Triggers include "procurar bookmark", "o que eu tenho sobre", "tem algum link de", "vídeos sobre", "find in my bookmarks", "what do I have for", "list the videos about".
---

# Search Bookmarks

Answer questions from the links saved in this repository. The collection is the only source: never fill gaps with resources from memory or the web unless the user asks for that.

The workflow is read-only. It never edits the repository.

## How the collection is organized

- **Subject folders** at the repository root (for example `security/`, `data/`, `ai-agents/`) hold tools, repositories, websites, courses and lists. Their purposes are summarized in the tables of the root `README.pt-BR.md`.
- **Media folders** (`articles/`, `videos/`, and later `books/`, `podcasts/`) hold content to read, watch or listen to, in subfolders named after the subject folders, such as `videos/data/`.
- Each folder has `README.pt-BR.md` (canonical, Portuguese) and `README.md` (English) with the same links. Entries are grouped under `##` topic headings.
- Entry format: `- [Title](url): Description.` Media entries start with a language marker and include the author: `- 🇧🇷 [Original Title (Author)](url): Description.` 🇧🇷 means Portuguese content and 🇺🇸 English content.
- GitHub repositories are titled `owner/repo`.

## Step 1 — Understand the request

Work out what the user is looking for:

- **Need or subject:** what the resource should do or be about.
- **Filters**, only when the user states them:
  - media type: videos, articles, or tools and repositories only;
  - content language: "in Portuguese" → 🇧🇷, "in English" → 🇺🇸;
  - author or channel;
  - platform: for example "on GitHub" → URLs starting with `https://github.com/`;
  - folder or topic.

If the request is too vague to search (for example "something useful"), ask one short question about what it's for.

## Step 2 — Search

1. Pick the likely folders from the root README tables, including the matching media subfolders. Don't rely on that alone: also search across every README, because a resource may fit more than one subject.
2. Search the files in the user's language (`README.pt-BR.md` for Portuguese, `README.md` for English) with case-insensitive text search such as `grep -rin`, across titles and descriptions.
3. Try synonyms, related terms and the other language's terms. For example "monitoramento" also finds "monitoring", "observability" and "uptime"; "banco de dados" also finds "database", "PostgreSQL" and "ORM".
4. Read the matching lines with their `##` heading and folder, so each result has context.
5. Apply the filters from Step 1.

## Step 3 — Answer

- Answer in the user's language, using the descriptions from the matching language file.
- Put the most relevant matches first: entries that do exactly what was asked, then related ones. Group by folder or topic when there are many.
- For each result, give the linked title, its description, and where it lives (folder › topic). Long descriptions may be shortened to their first sentence or clause, without adding information. Keep the language marker and author for media.
- When there are more than about 15 matches, show the best ones, say how many there are in total, and offer to narrow them down or list the rest.
- When several results do the same job, you may point out the differences that matter for the user's need, based only on their descriptions.
- If nothing matches, say so plainly. Mention the closest related entries if there are any. Offer to look outside the collection only as a suggestion, and only search there if the user agrees.

Example (user writing in English):

```text
Self-hosted monitoring in your bookmarks:

- [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma): Self-hosted tool for monitoring the availability of websites and services, with a web interface and notifications. (sre-observability › Observability and Monitoring)
- [openobserve/openobserve](https://github.com/openobserve/openobserve): Open-source observability platform for centralizing logs, metrics, traces, application monitoring, RUM, session replay, and LLM observability, with a self-hosting option. (sre-observability › Observability and Monitoring)

Related video:
- 🇧🇷 [OpenTelemetry na Prática: Monitore Qualquer App com Custo Zero (Erick Wendel)](https://www.youtube.com/watch?v=Wu0Ajkxh69Y): Practical guide to instrumenting and monitoring applications with OpenTelemetry. (videos/sre-observability)
```

## Restrictions

- Read-only: never create, edit or delete repository files.
- Answer only with entries that exist in the repository. Never invent entries, descriptions, authors or URLs.
- Don't fetch the linked pages unless the user asks for more detail about a specific result.
