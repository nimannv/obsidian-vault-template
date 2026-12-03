---
tags:
  - note_taking
source: AI
---

> [!only-in-original] What is it about?
> Step-by-step guide to setting up the **Obsidian Web Clipper** browser extension for this vault based on the settings you shared and explanations.

## 1. Install the Extension

1. Install the official **Obsidian Web Clipper** extension for your browser (Chrome, Arc, Brave, Edge, Firefox, or Safari) from your browser's extension store or [obsidian.md/clipper](https://obsidian.md/clipper).
2. No extra Obsidian community plugin is needed — the extension sends clipped notes directly to the Obsidian desktop app via the `obsidian://` URI protocol.

## 2. Add Your Vault in General Settings

Before you can pick your vault in a template's **Vault** dropdown (which initially only shows `Last used`):

1. Click the **Obsidian Web Clipper** icon in your browser toolbar.
2. Click the **Settings (gear)** icon.
3. Open **General** → **Vaults**.
4. Type the **exact name of your vault** as shown in Obsidian's vault switcher (the root folder name, e.g., `obsidian-vault-template` or your renamed vault folder) and add it.

> [!tip]
> If you only use a single vault in Obsidian, leaving **Vault** set to `Last used` also works. Adding your vault explicitly is still recommended if you ever open multiple vaults so clippings always land in the right one.

## 3. Configure the Default Template (Location)

In the extension settings, go to **Templates** → **Default** and configure the **Location** section:

| Setting           | Recommended Value                       | Why                                                                                      |
| ----------------- | --------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Behavior**      | `Create new note`                       | Creates a separate Markdown file for each clipped page or AI chat.                       |
| **Note name**     | `{{date\|date:"YYYY-MM-DD"}}-{{title}}` | Prefixes each clipping with the clip date so files stay unique and sort chronologically. |
| **Note location** | `resources/clipping`                    | Matches this vault's `resources/clipping/` folder.                                       |
| **Vault**         | *Your vault name* (or `Last used`)      | Routes clippings straight to this vault.                                                 |

## 4. Properties & Content

Because `resources/` is excluded from **Frontmatter Date Manager**, `Note-Credits.base`, `TODO.base`, and Graph View (`path:my-notes`), clipped notes do **not** need `maturity`, `status`, `updated`, or `viewed` frontmatter fields.

- **Properties:** The default Web Clipper properties (`title`, `source`, `author`, `published`, `created`, `description`, `tags: clippings`) work well as-is.
- **Note content:** Leave as `{{content}}` to convert the page or AI conversation into Markdown.

## 5. Clipping Workflow

1. Open a blog post or AI chat (ChatGPT, Gemini, Claude) in your browser.
2. Click the **Obsidian Web Clipper** icon.
   - *(Optional)* Turn on the **Highlighter** inside the extension popup to clip only selected passages instead of the full page.
3. Confirm the note name and location (`resources/clipping`), then click **Add to Obsidian**.
4. When you distill ideas from a clipping into your own words, write a note in `my-notes/` and link back to the clipping (for example, under `# 📚 References:` using the `References.md` template).

## 6. Optional: Custom Templates per Site

If you frequently clip AI chats (ChatGPT, Gemini, Claude) separately from blog posts, you can create dedicated templates under **Templates → New template** with **Triggers** (e.g., `https://chatgpt.com`, `https://claude.ai`, `https://gemini.google.com`) to automatically apply different tags or filename prefixes while still saving to `resources/clipping`.
