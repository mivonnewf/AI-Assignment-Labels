# AI Assignment Labels

A free, one-page builder that lets an instructor make a label set for one assignment, combining the assignment's AI and ground rules with an optional AI consent notice for course materials:

- **AI use**: Required, Limited or Prohibited, with optional finer detail from the AI Assessment Scale, a "first attempt by hand" rule, and the tools students may use
- **Other ground rules**: getting help, collaboration, showing your process, citation, research, reuse of prior work, where the work happens, devices, deadlines, plus up to two rules of your own
- **A student disclosure block**: a short form where students say what they actually used, plus up to three questions of the instructor's own
- **An optional AI consent notice**: a consent label that tells students, and the AI systems that read the page, whether course materials may be processed by AI

Labels come in three styles (Assignment Facts, Map Legend, Icon Tiles), each with an optional one-line strip: at the top of a long assignment page it links down to the full label, and on its own it works at the top or bottom of other pages or under uploaded files. They download as PNG or SVG images, copy as script-free HTML for Canvas or any other LMS (the strip can also be copied on its own, for the later pages of a multi-page assignment), copy as plain text, or save as a link. Nothing is stored or sent anywhere.

**Use it:** https://mivonnewf.github.io/AI-Assignment-Labels/ (no sign-in; nothing is stored or sent anywhere).

## Make a campus edition

Everything specific to an institution lives in one block at the top of the script in `index.html`, between `EDITION SETTINGS: START` and `EDITION SETTINGS: END`. Change that block and nothing else:

| Setting | What it does |
|---|---|
| `institution`, `abbr` | Your institution's name and short name, used in the consent texts and the notice to AI tools. Leave blank for generic wording. |
| `colors` | Header and accent colours. `accentText` is a darker accent for small text; `tint` is the light background behind the AI row. |
| `lockup`, `lockupAlt` | Your logo (an image address or a `data:` URL) and its alt text. Leave blank for none. Check your institution's rules on using its marks. |
| `selfUrl` | The page's address, used in share links and the AI notice. Leave blank to use wherever the page is served. |
| `lms` | The name of your course platform, e.g. `"Canvas"`. |
| `hub` | A link to your institution's AI guidance page. `null` for none. |
| `approvedTools`, `account`, `toolsLead` | Your institution's approved AI tools (shown as one-tap choices) and how students sign in. Empty list = instructors write tools in. |
| `unapprovedRule`, `unapprovedShort` | Your rule for tools the institution hasn't approved. |
| `links` | Support services shown on the labels: `writing`, `tutoring`, `citeAI` (each `["Name", "https://..."]`). |
| `consentL1`, `consentL2option`, `labelName` | Wording for the consent levels and the notice to AI tools. |
| `headerIntro`, `stanceIntro`, `toolsIntro`, `discHint`, `howTo` | The page's explanatory text. |
| `iconBase`, `lockupUrl` | Web addresses for the icon images and logo used in LMS pastes. Canvas (and most LMSs) remove drawn icons and built-in images from pasted HTML, so the tool swaps in images from `iconBase` (for example `https://yourname.github.io/ai-assignment-labels/icons/`). The `icons/` folder in this repository holds them, in the default maroon and orange; if you change the colours, host your own set. Leave blank and LMS pastes show status marks without the icon tiles. |
| `creditLine`, `creditHtml`, `footerHtml` | Credits. Keep the attributions below when you adapt. |

Plan to check the tools and links each semester; they go out of date.

**Pasting into an LMS:** use the HTML editor (in Canvas, the `</>` button), never the regular editor. The tool's HTML copies are already trimmed to what Canvas allows (checked against Canvas's published sanitizer list): bold as real bold tags, capitals as real letters, status marks as plain shapes, icons as images.

## Credits

By [Ivonne Wallace Fuentes](https://mivonnewf.substack.com), 2026; first built for the Virginia Tech Center for Excellence in Teaching and Learning.

New in this adaptation: assignment rules and Watkins's AI consent labels combined in one label; three AI stances lead the AI row, with the AI Assessment Scale as optional detail; write-in tools; three new rules (First attempt by hand, Show your process, Student disclosure, with room for the instructor's own questions) and up to two of the instructor's own rules, with icons drawn for them; the consent levels as visible choices; the Assignment Facts, Map Legend and Icon Tiles styles, each with a one-line strip for the top of an assignment; and the live style gallery.

Adapted from Marc Watkins's [Academic Integrity Icons](https://github.com/mwatkins03-netizen/Academic-Integrity-Icons-Claude-4.8-) and [Data Consent Labels](https://github.com/mwatkins03-netizen/Copyright-Labels) (University of Mississippi), with his permission to adapt with attribution; the Data Consent Labels are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This is an adaptation, not a GitHub fork: the code is new, written in dialogue with Claude, and borrows the two builders' ideas, levels and wording under the permissions above. Watkins shared both builders in ["Our Course Materials Have a New Audience"](https://marcwatkins.substack.com/p/our-course-materials-have-a-new-audience) (*Rhetorica*, Nov 13, 2026).

The student disclosure block comes from an idea by student Arjun Mohan, in the comments on that post.

AI Assessment Scale levels: Mike Perkins, Leon Furze, Jasper Roe and Jason MacVaugh (2024), [aiassessmentscale.com](https://aiassessmentscale.com/), CC BY-NC-SA 4.0.

Built in dialogue with Claude (Opus 5.5).

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): share and adapt for noncommercial use, with credit, under the same license. See `LICENSE`. The license does not cover any institution's name or logo you add to a campus edition. Not legal advice.
