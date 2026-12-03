# Prompt 1b: Build the full template in Notion

Use this instead of Prompt 1 if you want the full template: every callout, heading and "What goes here" line, plus the 5 small databases. Claude reads the files in [`notion-template/`](../notion-template/) and copies them into your Notion.

**Paste into:** a new Claude chat, with the Notion connector switched on.

```txt
Build my "Business Brain" in Notion from the files in this public GitHub repo:
https://github.com/zakkonanz-creator/business-brain-interview

1. Read the list of pages first:
   https://raw.githubusercontent.com/zakkonanz-creator/business-brain-interview/main/notion-template/MANIFEST.md
   It lists every page in order, with its title, icon and file path, and how to build the databases. Each file is at
   https://raw.githubusercontent.com/zakkonanz-creator/business-brain-interview/main/notion-template/<file path>
2. Each file starts with title:, icon: and parent:, then ---, then the page body in Notion markdown. Copy the body word for word. <page>Title</page> marks where a child page goes. A file marked <!-- database --> is a small database: make it a real inline Notion database with the same columns and options, as MANIFEST.md says.
3. Ask me where the brain should live. If a page called "Business Brain" already exists there, stop and ask me before you make anything. Make the top page "Business Brain", icon 🧠. Then make the 7 section pages under it, then each section's pages under the right section, in the order the list gives.
4. When you're done, open every section page and check that all its pages are there. Fix anything missing. Then give me the link to the top page and tell me how many pages and databases you made. It should be 39 pages and 5 databases.

Never add anything that isn't in the files. If you can't read a file, stop and tell me which one.
```

If Claude can't open the GitHub links, use Prompt 1 instead. It builds the same page names, without the callouts and the five small databases.
