# Global corrections: review checklist

Use this list in a review conversation to check that each global correction is applied on every page. Each item says what to check and where to look. The "Search" hints are text to look for in `docs/`.

## Language and terms

- [ ] **US spelling.** "license", not "licence". The section anchor is `#permissions-and-licenses`. Exception: none.
  Search: `licence`
- [ ] **"recreate" for product screens.** No "rebuild" or "redraw".
  Search: `rebuil`, `redraw`
- [ ] **Guide voice wording.** "On a Mac, … On other systems, …". No "Windows and Linux" for the robotic voice. Check: Glossary, How it works, Quick start, Review the storyboard, FAQ, Before you begin, Troubleshooting.
  Search: `Windows and Linux`, `robotic`, `guide voice`
- [ ] **Git and Make.** Capitalized as product names. Troubleshooting describes them as "two developer tools" the first time.
  Search: ` git `, ` make ` (lowercase, outside code)
- [ ] **No idioms or jargon.** No "punchier", "re-times", "short silence".
  Search: `punch`, `re-tim`, `silence`
- [ ] **"for example," with a comma** before a quoted example.
  Search: `for example "`
- [ ] **"FAQ"** as the page title and in all link texts.
  Search: `Frequently asked questions`

## Facts

- [ ] **ElevenLabs paid plan only for commercial use.** Check: FAQ ("What does it cost?"), Before you begin, What the promo video skill does, Review and approve the final videos.
  Search: `paid plan`, `For a promo video`
- [ ] **Claude Code needs a paid Claude plan or a Console account.** Check: Before you begin.
- [ ] **Voice:** Claude doesn't choose the voice. The reader selects it and tells Claude its name. Check: Quick start, Create the voiceover.
  Search: `voice that Claude names`
- [ ] **Cuts:** the four cuts are Claude's recommendation in the interview, not a fixed result. Check: What the promo video skill does.
- [ ] **Customer data:** "Not from Claude", with a warning about the reader's own files. Check: FAQ.
- [ ] **No raw script messages.** Problems say what Claude tells the reader ("Claude says that …"). Check: Troubleshooting.
  Search: `⚠`, `✗`, `reports`, code boxes in troubleshooting.md

## Examples

- [ ] **StickerStart examples.** No leftovers from the old sample: factories, operations managers, inbox, reports, acme, "Book a demo".
  Search: `factor`, `operations`, `inbox`, `acme`, `Book a demo`, `book a demo`
- [ ] **StickerStart colors.** `#af442d` and `#292923`. No other hex codes.
  Search: `#[0-9a-f]{6}`
- [ ] **Intentional exceptions stay:** "KORA" in Troubleshooting, "dashboard scene" (a real scene type).

## Structure

- [ ] **Intro sentence before every list.** Exceptions: "Next steps", "Related topics", home page menus. Look for a heading followed directly by a list.
- [ ] **Intro sentence before every table** (8 tables: Set up the skill, How it works, What the promo video skill does, Before you begin ×2, Change a finished video, Save and resume a project, Create the voiceover).
- [ ] **Sentences about one step are inside that step**, as a new paragraph. Look for a paragraph right after a numbered list that refers to one step. Results, "what happens next", and "For details, see" lines may stay after the list.
- [ ] **"Alternatively, …"** sentences are inside the step they offer an alternative to.
- [ ] **Before you begin** sections list only things the reader can check or do. No "Claude has finished …".
- [ ] **No more than about 7 steps** per procedure. Check: Create the voiceover (split into 4 + 6).
- [ ] **One action per step.** Check: Connect ElevenLabs to Claude.
- [ ] **No obvious Result sections.** Check: Review and approve the storyboard (removed). Results that add information stay.
- [ ] **Tip boxes after lists**, never between an intro sentence and its list.
- [ ] **No terminal commands for the reader.** The reader asks Claude instead. Check: Set up the skill, Before you begin, Troubleshooting.
  Search: `node -v`, `--version`, `xcode-select`, `In a terminal`

## Lists

- [ ] Every item starts with a capital letter. No semicolons at the end of items.
  Search: lines in lists that end with `;`
- [ ] Periods for full sentences and for items that complete the intro sentence. No periods for fragments.
- [ ] House exception: "Things to have ready" (Before you begin) has periods.

## Formatting

- [ ] **File and folder names in code style** everywhere, for example `brief.md`, `research.md`, `marketing/promo-video`.
  Search: `**brief.md**`, `**research.md**`
- [ ] **No bold for emphasis.** Bold only for UI elements and run-in labels. Check: the stages table in How it works.
- [ ] **Copy boxes only for text the reader can copy as it is.** Allowed boxes: "Make a promo video for this product.", "Let's continue the promo video.", the tools check in Set up the skill. Other examples are inline.
  Search: ```` ```text ````
- [ ] **Code boxes** show no dots and no "TEXT" label (site build).
- [ ] **Footer** has no "Edit this page on GitHub" or "View as Markdown" links (site template).

## Titles and links

- [ ] "Save and resume a project" in the menu, on the home page, and in all link texts. Sections: Save the project → Find your files → Resume a project.
  Search: `Continue or save`, `#continue-a-project`
- [ ] "Change the length or pace of a cut" heading.
- [ ] "Set up the skill" order: 1 Get the skill, 2 Install the required tools, 3 Choose where to install the skill, 4 Check that the skill is ready. Links use `#step-2-install-the-required-tools`.
- [ ] All `#anchor` links resolve. Check renamed sections: `#resume-a-project`, `#generate-a-take-for-each-cut`, `#connect-elevenlabs-to-claude-optional`, `#find-your-files`.

## Site features

- [ ] Troubleshooting problems are collapsible, with "Expand all". Links to a problem open it.
- [ ] Prepare for your first video: the six-part list has working checkboxes and links. The items inside the sections are bullets.
