<div align="center">

<a href="https://deepaleph.com/"><img src="https://deepaleph.com/social/deepaleph.png" alt="DeepAleph, an AI workspace for textbooks, papers and notes. An answer cites page 63 of On the Origin of Species, with the passage outlined on the page." width="100%"></a>

# DeepAleph: the AI workspace for your textbooks, papers and notes

**Don't take AI's word for it. See the page.**

[**Start free**](https://app.deepaleph.com/sign-up) · [Website](https://deepaleph.com/) · [Discord](https://discord.gg/DVfn4E5TZp) · [Connect Claude Code or Cursor](#connect-your-library-to-claude-code-and-cursor-mcp)

</div>

DeepAleph is an AI research and study workspace. Add your books, papers, slides, lectures and notes once, then ask questions across all of them. Citations open the exact page, with the passage, figure, table or equation outlined, so you can check the answer yourself.

It's in open beta and free to use.

## What you can do with it

- **Check any answer.** Click a citation to open the page it came from, or the moment in a lecture.
- **See the actual figure.** Diagrams, tables and equations are cropped from your document and placed in the answer.
- **Ask about one thing on a page.** Select a paragraph, chart or equation and ask about just that.
- **Build one library.** Add a textbook once and use it in every notebook. Choose which sources the AI may read in each.
- **Connect ideas across sources.** The knowledge graph explains in plain language why two passages agree, relate or contradict, and opens both.
- **Think on a canvas.** You and the AI lay out figures, passages and your own notes, and label the links between them.
- **Search the way you remember.** Look for a meaning, an exact phrase, a pattern, or what a figure shows.

## What it reads

| Source | Formats |
| --- | --- |
| Books and papers | PDF (including scans), EPUB |
| Slides and documents | PowerPoint (PPTX), Word (DOCX) |
| Notes | Markdown and plain text, including notes exported from Obsidian and Notion |
| Web | Public web pages, and pages you pick from a documentation site's sitemap |
| Lectures | YouTube videos with captions, cited by timestamp |

Files can be up to 100 MB and 1,000 pages each.

## Connect your library to Claude Code and Cursor (MCP)

DeepAleph has a hosted [MCP](https://modelcontextprotocol.io) server, so a coding agent can search and read your textbooks, papers and documentation while it works.

**Claude Code**

```bash
claude mcp add --transport http deepaleph https://app.deepaleph.com/mcp
```

Then run `/mcp` to sign in.

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "deepaleph": { "url": "https://app.deepaleph.com/mcp" }
  }
}
```

You choose which notebooks each app can read, and you can disconnect it at any time. Access is read-only: a connected app can't change or delete anything.

| Tool | What your agent can do |
| --- | --- |
| `list_workspace` | See the notebooks you shared and the documents in them |
| `search` | Search by meaning, keywords or regex |
| `map_document` | Get a document's outline |
| `read_regions` | Read passages, sections, pages or lecture timestamps |
| `view_visual` | Look at figures, tables and whole PDF pages |

## Looking for a NotebookLM alternative?

NotebookLM, now called Gemini Notebook, is a good choice for quick questions about a set of sources, or for turning them into an audio overview. DeepAleph is for a library you keep coming back to.

| | DeepAleph | NotebookLM (Gemini Notebook) |
| --- | --- | --- |
| **Where sources live** | In one library, shared by all your notebooks | In each notebook, [one notebook at a time](https://support.google.com/notebooklm/answer/16206563) |
| **Connecting ideas** | A knowledge graph across sources, with both passages behind each link | Mind maps of a notebook's sources |
| **Audio overviews** | No | Yes |

Read the full comparison: [DeepAleph vs NotebookLM](https://deepaleph.com/vs/notebooklm).

## Guides

- [Study textbooks and research papers with AI](https://deepaleph.com/study/textbooks): large PDFs, diagrams, tables and equations
- [Use DeepAleph with Obsidian](https://deepaleph.com/obsidian): connect your notes to the books and papers behind them, without changing your local files
- [DeepAleph vs NotebookLM](https://deepaleph.com/vs/notebooklm): which one fits how you work

## Open source from DeepAleph

- [**jevreel**](https://github.com/DeepAleph/jevreel): video search for coding agents, without embeddings. Find moments, people, objects and speech in any video through MCP. MIT licensed.

## Questions

<details>
<summary><b>Is DeepAleph free?</b></summary>
<br>

Yes, during the open beta. Storage and daily uploads are limited, and the limits are the same for everyone.

</details>

<details>
<summary><b>Can AI answer questions from a PDF and cite the page?</b></summary>
<br>

Yes. Add the PDF to DeepAleph and ask your question. Citations open the exact page with the source outlined. AI can still make mistakes, which is why every citation is one click from the original.

</details>

<details>
<summary><b>Can it read diagrams, tables, equations and scanned pages?</b></summary>
<br>

Yes. DeepAleph keeps the page whole instead of flattening it into text, and can look closely at a figure before answering.

</details>

<details>
<summary><b>What happens when my sources don't have the answer?</b></summary>
<br>

The AI is instructed to tell you so. You can also open the steps above an answer to see where it looked.

</details>

<details>
<summary><b>Does it work with Obsidian and Notion?</b></summary>
<br>

Yes. Export your notes as Markdown and upload them. DeepAleph works on those copies and never changes the originals.

</details>

<details>
<summary><b>Is my library private? Is it used to train AI?</b></summary>
<br>

Your documents, notes and conversations are private to your account. DeepAleph doesn't sell your data, show ads, or use your content to train AI models. The passages needed to answer a question are sent to the AI model service that writes the answer. See the [privacy policy](https://deepaleph.com/privacy).

</details>

<details>
<summary><b>Is DeepAleph open source?</b></summary>
<br>

The DeepAleph app isn't open source. Our open-source tools are published [on this page](https://github.com/orgs/DeepAleph/repositories).

</details>

---

<div align="center">

**[Add your first book](https://app.deepaleph.com/sign-up)** · [Join the Discord](https://discord.gg/DVfn4E5TZp) · [support@deepaleph.com](mailto:support@deepaleph.com)

</div>
