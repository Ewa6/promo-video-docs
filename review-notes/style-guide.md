# Promo video docs: style guide

House rules agreed during the text review in November 2026. The base is the [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) and simple English in the spirit of ASD-STE100. Where this guide and Microsoft differ, this guide wins. The exceptions are marked **House rule**.

Use this guide to check the whole documentation for consistency, and to write new pages.

## 1. Audience

- Write for people who don't code. They talk to Claude in plain words and don't use a terminal.
- Don't ask the reader to run commands. Ask the reader to tell Claude what to do, for example "Ask Claude to install Git and Make."
- Don't use terms that only developers know, such as "session" or "re-time". If you must use a technical name, describe it the first time, for example "two developer tools, Git and Make".
- Describe what the reader sees in the chat. Don't quote raw messages from scripts. Claude explains problems in its own words, and raw messages change when the code changes.

## 2. Language

- Use short sentences and active voice. Split a sentence that has a condition and two actions.
- Use one word for one meaning. Agreed terms:

  | Use | Don't use |
  |---|---|
  | recreate (product screens) | rebuild, redraw |
  | cut (one version of the video) | version, edit |
  | take (one voice recording) | recording attempt |
  | guide voice (robotic preview voice) | placeholder voice |
  | resume (a project) | continue (in titles) |
  | adjust the timing | re-time |
  | short pause | short silence |

- Don't use idioms, for example "punchier". Use "faster and more direct".
- Use US spelling: "license", "color", "recognize".
- Use contractions: "don't", "isn't", "you're".
- Write "for example," with a comma before a quoted example.

## 3. Accuracy

- Check every statement against the product, here the skill's code and notes. Don't write what the product "should" do.
- Don't promise more than the product can keep. Write "Not from Claude" instead of "No" when the reader can still add the problem themselves.
- Don't copy a claim from another source in a stronger form. If ElevenLabs says "fully supported", don't write "works best".
- Name platforms exactly:
  - Something that works only on a Mac: "On a Mac, … On other systems, …"
  - Something that differs only on Windows: "On Windows, …"
  - Mac isn't Linux.
- Describe plans and licenses with their real condition. For example, a paid ElevenLabs plan is needed "for commercial use", not for every video.
- When you can't check a UI label, describe the action in general words, for example "Connect it." Ask someone who can see the UI to confirm the label.

## 4. Page structure

- **Intro sentence before every list and every table.** It gives a reason or context, not only "Do these steps:". Exceptions: "Next steps", "Related topics", and menu lists on the home page.
- **Before you begin** lists only things the reader can check or do. A fact about what Claude has done goes into the page intro as a "when" sentence.
- **One action per step.** Split "Connect it, then sign in" into two steps.
- **No more than about 7 steps** in one procedure. Split long procedures into groups, for example "once" and "for each cut".
- **A sentence about one step goes inside that step**, as a new paragraph on a new line. This includes "Alternatively, …" sentences. Results, "what happens next", and "For details, see …" lines about the whole procedure stay after the list.
- **Say each message once.** Don't repeat the same warning in the intro, a tip box, and a Result section.
- **Result** sections only when they add new information. Delete a Result that repeats the step before it.
- **Tip boxes** go after a list, never between the intro sentence and the list.
- **Order sections the way the reader meets them.** For example, "Save" comes before "Resume" on a page that the reader opens after the final approval.
- Put the step with the longest wait first, for example "Get the skill" (contact the authors) before "Install the required tools".

## 5. Lists

- Start every item with a capital letter.
- Don't end items with semicolons, commas, "and", or "or".
- End an item with a period if it's a full sentence, or if it completes the intro sentence.
- Don't use periods if all items have three words or fewer.
- **House rule:** "Things to have ready" on Before you begin uses periods, by the author's choice.
- Use checkboxes (`- [ ]`) for checklists that the reader works through, for example the six parts of "Prepare for your first video".

## 6. Headings and titles

- Use sentence-style capitalization.
- Don't end headings with a period. Questions in the FAQ end with a question mark.
- The FAQ page title is "FAQ".
- A title must fit its place in the menu. "Continue" at the end of the menu reads like "go to the next page", so the page is "Save and resume a project".

## 7. Formatting

- **Bold** only for UI elements that the reader selects, and for short run-in labels at the start of list items. Don't use bold for emphasis.
- **Code style** for file names, folder names, and paths, for example `brief.md` and `marketing/promo-video`. **House rule:** Microsoft uses plain text for file names, but this documentation uses code style everywhere for readability.
- Product names use their official capitalization, for example Git, Make, ElevenLabs, Remotion.
- **Copy boxes** only for text that the reader can copy as it is, for example "Make a promo video for this product." Examples that the reader must change go inline in the step, in quotation marks.
- Code boxes have no decoration and no language label. Only the Copy button stays.
- Link text matches the title of the target page or section.

## 8. Examples

- Use one realistic running example: StickerStart (stickerstart.eu).
  - Audience: people who put off tasks, and parents who want a simple reward system for their children.
  - Call to action: "Make a board".
  - Screens: the board editor, the reward settings, the print preview.
  - Colors: `#af442d` (terracotta accent) and `#292923` (ink).
- Keep a made-up example when the real one can't show the point. "KORA" stays in Troubleshooting because it shows a name in capitals.
- Keep real product terms, for example "dashboard scene", which is a scene type in the skill.

## 9. Navigation and interaction

- Long checklists start with a list of their parts, with a link to each part.
- In a table of options, link each option to its section.
- Troubleshooting problems are collapsible. The title stays visible, and links to a problem open it.
- The site has no "Edit this page" or "View as Markdown" links. The documentation is read-only.

## 10. Working process

- Discuss each change before editing: state an opinion, propose the text, then edit after agreement.
- Collect changes and commit only when the author decides.
- Check the live product or its code before writing about it.
- Check a local preview before each pull request.
