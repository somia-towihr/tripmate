# Ask TripMate – chatbot knowledge

The chatbot answers **only** from [`tripmate-knowledge.json`](tripmate-knowledge.json). No AI service, no API key, no database.

## How to edit the information (no coding needed)

1. Open `chatbot/tripmate-knowledge.json` on GitHub and press the pencil ✏️ (Edit).
2. Find the section you need:
   `place` · `opening_times` · `activities` · `locations` · `facilities` · `transportation` · `accessibility` · `faq`
3. Change only the text between quotes:
   - `title` – the button name (English `en` and Arabic `ar`)
   - `keywords` – words a visitor might type, in both languages
   - `answer` – what the chatbot replies
   - `source` – where the fact comes from (title and link). **Every fact needs a source.**
   - `updated` – the date you checked it (YYYY-MM-DD)
   - `link` (optional) – a button such as Tickets
   - `action` (optional) – opens a page in TripMate: `plan-1`, `beyond`, `partner`, `signin`
4. Keep commas, brackets and quotes as they are. Not sure? Paste the file into https://jsonlint.com.
5. Commit. The live site reads this file directly.

To add a new item, copy an existing one inside the same section, change its `id` to a new unique name, and edit the text.

## For developers

- `python3 data/build.py` checks the file (missing source, missing Arabic, duplicate ids) and embeds a copy into `index.html`, so the chatbot also works offline and from `file://`.
- Code: search `Ask TripMate – chatbot MVP` in `index.html`. Matching is local (`cbLocal`). To add AI later, change `cbRespond()` to call **your own backend**, which holds the API key and receives the question plus the matched entries. Never put a key in the page.
