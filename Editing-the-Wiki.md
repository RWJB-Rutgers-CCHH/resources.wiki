# Editing the Wiki

_How to add, update, and maintain this wiki._

---

## Where the Wiki Lives

This wiki is hosted on GitHub at: _[CCHH GitHub org — TBD]_

All wiki pages are written in **Markdown** (`.md` files). If you're new to Markdown, see the [Markdown Guide](https://www.markdownguide.org/).

---

## How to Edit a Page

### Option 1: Edit directly on GitHub (easiest for small edits)
1. Navigate to the wiki page on GitHub
2. Click the **pencil icon** (Edit) in the top right
3. Make your changes in the Markdown editor
4. Add a brief commit message describing your change
5. Click **Save Page**

### Option 2: Clone and edit locally (best for larger edits)
```bash
# Clone the wiki repo
git clone https://github.com/<cchh-org>/<repo>.wiki.git

# Edit files in your text editor
# Then commit and push
git add .
git commit -m "Update onboarding checklist"
git push
```

---

## Adding a New Page

1. On the wiki, click **New Page**
2. Name it using the convention: `Title-With-Hyphens` (GitHub converts to spaces in the sidebar)
3. Write your content in Markdown
4. Add it to the **sidebar** (`_Sidebar.md`) in the appropriate section

---

## Sidebar Structure

The sidebar is maintained in `_Sidebar.md` at the root of the wiki. Edit this file to add links to new pages or reorganize sections.

---

## Markdown Tips

```markdown
# Heading 1
## Heading 2
### Heading 3

**bold text**
_italic text_

- Bullet item
- Another item

1. Numbered item
2. Another item

[Link text](https://example.com)

| Column 1 | Column 2 |
|---|---|
| Cell | Cell |

> Blockquote / callout text

`inline code`

```code block```
```

---

## Wiki Conventions

- Use `> 📝 **To fill in:**` to mark placeholder sections clearly
- Keep pages focused — link to subpages rather than making one long page
- Update the sidebar when you add a new page
- Add your initials and date to the commit message for significant changes

---

## Who Can Edit

> 📝 **To fill in:** Who has write access to the wiki. How to request access.

---

## Questions?

Contact: _TBD_
