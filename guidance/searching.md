# Searching

What goes wrong with indexes, scans and machine-read text, and how to use a site without losing access to it. When to log a negative is in `guidance/research.md` (Logging). What is particular to one site goes in its note in `03_Research_Accounts/`. Record types by region are in `guidance/records/`.

## Before you call it empty

- **An error is not a zero.** A timeout, a 502, a "please wait" page or an answer with no total means that the search did not run. A true zero says zero. Some sites keep a failed answer for a while, so change the query slightly and retry.
  - **Worked example: the Internet Archive's full-text search.** It often fails with nothing to see on the screen, and a script that counts the hits then records 0. That has put false "nothing found" lines in a log, all of which had to be searched again. Count a zero only when the answer says `"succeeded": true` in its `response.header` and gives a `total` of 0, and only after a control search for a phrase you know is there has worked. If it keeps failing, ask for 5 results a page. Search each spelling on its own: several joined by `OR` in brackets can return a false zero.
- **A script's "success" is not a find.** Tools can report success on an empty result. Look at what came back.
- **Check that you are still signed in** before every batch. Many sites go on answering after a session ends, with fewer results.
- **Check that the filter held.** Place and date filters can reset without a word. Read them on the results page.
- **Know what the words mean to that search box.** On some sites `AND` is searched as a word and returns nothing. On others the words need only be somewhere in the same newspaper issue. Try a query with a known answer first.
- **A borrow-only book that refuses to be searched inside is not a negative.** The refusal can look like no hits. Read its printed index, or note that it wasn't searched.
- **Look for a cap.** Some sites stop at a round number of results without saying so. Narrow the search when you come near one.
- **Read the coverage.** Data that stops in December 1944 says nothing about 1945.

## Names

- Search the spelling the clerk may have heard, with wildcards, then the spelling a machine may have read (`rn` for `m`, `E` for `G`).
- When the name fails, search what stood beside it: a rare given name, the father's name, a village, an exact birth date, a trade, a house number, a neighbor.
- Printed indexes often file people under a subject as well: an appointment under "Leave" or "Retention in service", an estate under the executor. Read the headings before giving up on the name.
- When the index fails, turn the pages. To find a place in a long film in rough order, open the middle frame, see which half you need, and halve again.

## Machine-read text

- It finds pages; it does not prove absence. Say in the negative that the text was machine-read, and which pages were poor.
- **A snippet is a lead, never evidence.** Until the image behind a search result has been opened and read, it supports no link and no fact, however plain it looks. Names, dates and numbers are where machine reading fails.
- For very large open files, stream each one, search it and delete it. Keep only the hits, with their page links.
- Search for a name to learn a unique number (a file, service or certificate number), then search for the number.

## Viewers and pictures

- **Check the page you got.** A viewer can show a different image from the number you typed. Read the year or heading on the page itself before you cite it, and cite the image number as well as the printed page.
- **Check that the download is a picture.** A block page or an error can be saved under the name `.jpg`. Look at the file's first bytes (`file <name>` does it), not its name or the server's "success".
- **Never use generative AI on handwriting, dates or printed text,** to sharpen, enlarge or fill in. It invents strokes that look right. Contrast, cropping and straightening are fine. AI enhancement is for photographs only, saved as a separate copy, labeled, with the original kept untouched.
- **Save at a size you can read.** Open the saved picture and read the line in it. A sheet saved as a thumbnail has to be fetched again, perhaps after access has ended.
- **Keep what makes sense of the entry:** the heading, the year and the column titles, with a crop of the entry beside the full page.
- **Know what the picture is.** A will in a record book may be a much later copy of the lost original. Say so.

## Sites the user has signed in to

The account is the user's, and losing it costs more than any one record.

- Work by hand, one page at a time. No scripts to scroll, collect or download.
- One agent to an account at a time. Leave a minute or so between searches on a site that has complained before.
- Stop at the first warning, block or human check, and tell the user. Never tick the box, and never go round it from another browser. Hand over the lookup ready to run: the address with the search filled in, the spellings and years to try, and what to copy down.
- Searching may be free where opening an image spends credits. Know which click costs money.
- On a paid month or a trial, save the records that matter most first, and note the end date in the site's note. Where downloads are rationed, keep a running list of the pages worth one, and spend them near the end with the user's yes.
- Free previews may scramble the blurred names on purpose. Use only what is shown in clear.

## Free sources of bulk text

Checked in December 2026. None needs an account.

| Source | Holds | Where |
|---|---|---|
| Internet Archive | scanned books, films and gazettes; each item's page list is at `iiif.archive.org/iiif/<item>/manifest.json`, and its text, where it has any, at `archive.org/stream/<item>/<file>_djvu.txt` | archive.org |
| US National Archives catalog | the whole catalog as line-by-line JSON, one folder to a record group, some with machine-read page text | `nara-national-archives-catalog.s3.amazonaws.com/descriptions/record-groups/` |
| Revolutionary War pension files | page text, much of it typed by volunteers | Hugging Face, `RevolutionCrossroads/nara_revolutionary_war_pension_files` |
| US newspapers, 1770 to 1810 | page text from the Library of Congress | Hugging Face, `RevolutionCrossroads/loc_chronicling_america_1770-1810` |
| US newspapers, 1798 to 1963 | article text from the same collection, rougher | Hugging Face, `dell-research-harvard/AmericanStories` |

## Credit

The rules here on naming the control, unread snippets, borrow-only books, checking a download's first bytes and keeping generative AI away from text, and those on cold readings, dates and kinds of parent in the pages beside this one, are adapted in our own words from the [ethical-genealogy-agent-kit](https://github.com/starl3xx/ethical-genealogy-agent-kit) by starl3xx (MIT License), which credits earlier projects in its own `CITATIONS.md`.
