# Dropbox Link Xtractor

A small Streamlit app that walks a Dropbox folder tree, creates a shareable link for
every matching file, and hands back an Excel sheet of them.

Built for a real job: a catalogue of several thousand product images spread across
hundreds of nested folders, where every image needed a public URL in a spreadsheet so
it could be pasted into a marketplace listing template. Collecting those by hand is a
week of clicking, and the kind of week where the mistakes are invisible until a listing
goes live with the wrong photo.

```
folder path + file types  ->  recursive listing  ->  share link per file  ->  .xlsx
```

---

## Run it

```bash
pip install -r requirements.txt
streamlit run dropbox_link_xtractor_improved.py
```

The app opens in your browser. It asks for three things:

| Field | Example |
|---|---|
| Dropbox API token | pasted into a password field, never stored |
| Folder path | `/Catalogue/Spring Batch 4` |
| File types | `jpg,png,pdf` |

Your token needs these scopes: `files.metadata.read`, `files.content.read`,
`sharing.write`, `sharing.read`. Generate one at
[dropbox.com/developers/apps](https://www.dropbox.com/developers/apps).

### What comes out

One row per file, exported as `dropbox_links.xlsx`:

| Main Folder | Subfolder | File Name | Dropbox Share Link | Direct Embed Link |
|---|---|---|---|---|

The **share link** is the normal Dropbox preview page. The **direct embed link** is the
same file rewritten to `dl.dropboxusercontent.com`, which serves the raw bytes — that is
the one you want in an `<img src>` or a marketplace image column, because the preview
URL returns an HTML page rather than the image itself.

---

## Three things it gets right

**It pages through the whole tree.** `files_list_folder` returns a cursor, not the full
listing, and a folder with more than a couple of thousand entries comes back truncated.
The app follows `files_list_folder_continue` until `has_more` is false. This is the most
common way a script like this quietly returns a partial answer: it finishes, it reports
success, and a third of the catalogue is missing with nothing to indicate it.

**It reuses a link before creating one.** Asking Dropbox to create a shared link for a
file that already has one is an error, not a no-op. The app looks for an existing link
first and only creates one when there is none, so re-running over a folder you have
already processed is safe and costs fewer API calls.

**It fails with an instruction, not a stack trace.** An expired token, a wrong path and
a missing scope all look identical to a user staring at a traceback. Each is caught
separately and answered with what to actually do — including naming the four scopes the
token needs, which is the failure that wastes the most time.

---

## Honest limits

- **It creates publicly visible links.** Anyone with the URL can fetch the file, with no
  Dropbox account needed. That is the point for a product catalogue; do not point it at
  a folder holding anything private.
- **It is sequential**, with a 0.1s pause between files to stay inside Dropbox's rate
  limit. Ten thousand files take a while — start it and go and do something else.
- **The token is session-only.** Nothing is written to disk and nothing is cached, so
  you paste it again each run. That is deliberate, but it does mean this is not something
  to put behind a scheduler as it stands.
- **Output lands in the working directory** as `dropbox_links.xlsx`, overwriting any
  previous run.

## Worth doing next

- Batch the link calls concurrently with a bounded worker pool; the 0.1s sleep is the
  dominant cost on large folders and most of it is waiting, not working.
- Resume from a partial run, so a timeout on file 8,000 does not mean starting again.
- Read the token from an environment variable as an alternative to the input box, which
  is what a scheduled run would need.

---

## Built with

Python · Streamlit · Dropbox SDK · pandas · openpyxl

MIT licensed. Written by **Uday Kumar Vadicharla** —
[portfolio](https://udaykumar2662.github.io) ·
[LinkedIn](https://www.linkedin.com/in/udaykumarvadicharla)
