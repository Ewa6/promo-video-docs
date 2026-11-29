# Editing AI-written documentation: case studies

> **About this text:** Claude wrote this summary from one long review conversation with me (Ewa Jabłońska) in November 2026, so the wording isn't mine. The actions it describes are mine: I found the problems, asked the questions, and made the decisions. You can check each change in the pull requests of this repository.

The documentation for the promo video skill was first drafted with Claude. I then reviewed every page with Claude as an editing partner. I didn't accept the draft as it was: I tested it against my own use of the skill, questioned unclear wording, asked Claude to verify claims in the source code, and decided on each change.

This file shows typical corrections. Each case shows the draft text, the problem I found, and the result.

## How I worked with AI

- **I reviewed, AI proposed.** For each problem, Claude had to give an opinion and a proposal. I approved, changed, or rejected it before any edit.
- **I tested the docs against reality.** Several corrections came from my own test run of the skill, not from the text.
- **I made AI check its sources.** When a claim looked doubtful, I asked Claude to verify it in the skill's code, the ElevenLabs docs, or the Microsoft Style Guide.
- **I challenged AI's answers.** When Claude's explanation didn't convince me (for example, list punctuation), I argued until I understood the rule, then made the final decision myself.
- **I fixed patterns, not only sentences.** When one problem appeared on one page, I asked for a global check and turned the fix into a rule for the whole documentation.
- **I controlled the release.** Changes were collected, checked in a local preview, and committed only when I decided.

## 1. Testing the docs against the real product

**Voice selection**
- *Draft:* "Select the **Eleven v4** model and the voice that Claude names."
- *Problem:* In my test, Claude never suggested a voice. I asked Claude to check the skill's code: without an ElevenLabs connection, Claude can't see any voices.
- *Result:* "Select the voice you want to use. Tell Claude its name, so Claude can record it for later takes."

**Number of video versions**
- *Draft:* "By default, Claude makes four versions of the video."
- *Problem:* In my test, Claude asked me which format I wanted, and I added a second version later. The four versions are only a recommendation.
- *Result:* "In the interview, Claude asks which cuts you need. It recommends this set of four. … You can also add a cut later."

**Setup without a terminal**
- *Draft:* Ten lines of terminal commands to check Node.js, Git, and Make.
- *Problem:* When I set up the skill, I just asked Claude to install it. The audience doesn't code.
- *Result:* One request to Claude: "Check that this computer has the tools for the promo video skill … Install anything that's missing." "Get the skill" became Step 1, because the reader must wait for the authors' reply.

## 2. Accuracy and responsible claims

**Customer data**
- *Draft:* "Does the video show my real customer data? No."
- *Problem:* "No" is a guarantee that the product can't give. Claude can't check files that the user adds.
- *Result:* "Not from Claude. … If you add your own screenshots or screen recordings, make sure they come from a demo version of your app."

**Paid plans**
- *Draft:* "ElevenLabs: You need a paid plan."
- *Problem:* Wrong for non-commercial users. The Free plan is enough for them.
- *Result:* "For commercial use, you need a paid plan, because the Free plan allows only non-commercial use." Applied on four pages.

**Voice cloning**
- *Draft:* "A Professional Voice Clone works best with the Eleven v4 model."
- *Problem:* I asked Claude to verify. ElevenLabs only says that these clones are "fully supported".
- *Result:* A weaker, correct claim, plus the facts that help the reader choose: how much audio each clone type needs, and that cloning needs a paid plan.

**Platforms**
- *Draft:* "On Windows and Linux, the draft is silent."
- *Problem:* I questioned the platform wording, because naming only some systems could mislead readers. Claude checked the skill: the robotic voice works only on a Mac, but one other limit really is Windows only.
- *Result:* We agreed on "On a Mac, … On other systems, …" for the robotic voice on all pages. The Windows-only limit keeps "On Windows".

## 3. Writing for the reader, not for the code

**Raw error messages**
- *Draft:* Code boxes with script output, for example "⚠ only 64% of script words aligned — does the take match the script?"
- *Problem:* Claude never talks like this in the chat, and two messages were already out of date.
- *Result:* "Claude says that only part of the script matches the voice recording, for example only 64% of the words."

**Screenshots**
- *Draft:* "Real screenshots look more convincing than recreated screens."
- *Problem:* Readers could think that without screenshots their app isn't in the video. I asked Claude to check the skill: recreated screens are fully animated.
- *Result:* "Your app is in the video even without screenshots: Claude recreates your screens from the code and animates them. Use screenshots when you want the screens to look exactly like your app."

**Brand changes**
- *Draft:* "Give colors as six-digit hex codes, such as `#292923`."
- *Problem:* Real teams keep their brand in a brand book. Nobody updates a video color by color.
- *Result:* A brand book workflow first ("I updated our brand book in ~/Brand. Update the video to match."), and hex codes as the alternative.

**Ambiguous instructions**
- *Draft:* "In Claude Code, start a new session."
- *Problem:* Readers coming from the Claude chat app would start a new chat, which isn't Claude Code.
- *Result:* "Close Claude Code and open it again in your product's folder." plus a check: "type `/mcp` … **ElevenLabs** should appear in the list."

## 4. Structure and information architecture

**Missing procedure**
- *Problem:* The docs mentioned an ElevenLabs connector many times but never said how to add one.
- *Result:* A new section, built step by step with my corrections: the real menu path from the app, one action per step, a note about the desktop app opening the browser, and a check at the end.

**Long procedure**
- *Draft:* Ten steps, introduced with "Repeat these steps for each cut".
- *Problem:* Too long. Also, the model and voice don't need to be selected again for every cut.
- *Result:* "Set up the text-to-speech page" (4 steps, once) and "Generate a take for each cut" (6 steps).

**Page title in context**
- *Draft:* "Continue or save a project" as the last item in the menu.
- *Problem:* "Continue" at the end of the menu reads like "go to the next page".
- *Result:* "Save and resume a project", with sections in the order the reader needs them.

**Redundancy**
- *Problem:* One warning appeared three times on the storyboard page: in the intro, in a tip box, and after an obvious Result section.
- *Result:* The Result section is removed. The warning appears once, in a tip box after the review steps.

## 5. Usability features

- **Collapsible troubleshooting:** only problem titles are visible. Links from other pages open the right problem.
- **Clickable checklist:** the six parts of "Prepare for your first video" have checkboxes and links. Ticks stay after a reload.
- **Table as a menu:** route names in "Create the voiceover" link to their sections.
- **Read-only site:** "Edit this page on GitHub" and "View as Markdown" are removed.

## 6. Consistency rules I introduced

- An intro sentence before every list and table (22 sections and 3 tables fixed).
- A sentence about one step goes inside that step, on a new line.
- Copy boxes only for text the reader can copy as it is.
- One word for one meaning, for example "recreate" instead of "rebuild" and "redraw".
- One realistic running example (StickerStart) instead of leftovers from an industrial sample.

The full set of rules is in [style-guide.md](style-guide.md).
