# Change a finished video

You can change a video at any time after it's made: new words, a new voice take, a different length, another format, or updated branding. You describe the change to Claude, and Claude picks up the project where it left off.

## Before you begin

Some changes take a few minutes, and others need a new voice recording. Check these things first:

- Open Claude Code in the same product folder you used to make the video. Claude finds the existing project and reads its notes. For details, see [Save and resume a project](save-and-resume-a-project.md).
- Know which change needs a new recording. Changing the spoken words means a new take. For details, see [Generate a take for each cut](create-the-voiceover.md#generate-a-take-for-each-cut). Most other changes don't.

This table shows which changes need a new voice recording:

| Change | New voice recording needed? |
|---|---|
| Change what the voice says | Yes, for each cut whose words change |
| Use a new take of the same words | Yes, that's the change |
| Give a scene more time | No |
| Change on-screen text, pictures, or colors | No |
| Add a vertical or square copy of an existing cut | No |
| Turn captions on or off | No |
| Add a new cut with new words | Yes, for the new cut |

## Change the words

Use this when the message, a claim, or the call to action changes.

1. Tell Claude what to change, for example, "In the 30-second cut, say 'Make your first board today' instead of 'Get started.'"
2. Review and approve the updated script and storyboard. For details, see [Review and approve the storyboard](review-the-storyboard.md).
3. Record a new take of each changed cut. For details, see [Create the voiceover](create-the-voiceover.md).
4. Review and approve the new videos.

## Use a new voice take

Use this when you want a different read of the same script, or a different voice.

1. Tell Claude, for example, "I want a new voice take for the hero cut."
2. Ask Claude for the script and voice settings for that cut, if you don't have them.
3. Generate the take and send Claude the file. For details, see [Generate the takes by hand](create-the-voiceover.md#generate-the-takes-by-hand).

**Result:** Claude adjusts the video timing to the new take and renders it again.

> [!TIP]
> When you like a take, ask Claude to record its seed number in the project. Using the same seed later helps a regenerated take sound like the original.

## Change the length or pace of a cut

The length of a cut depends on how many words the voice reads. To change the length or the pace, Claude rewrites the script.

1. Tell Claude what you want, for example, "Make the 30-second cut faster and more direct" or "Make the hero video about 60 seconds."

   Claude rewrites the script to fit.
2. Approve the new storyboard.
3. Record a new take.

> [!TIP]
> A 15-second cut has about 28–35 spoken words, and a 30-second cut has about 60–75 words. Use this to estimate the length if you write your own text.

## Give a scene more time

Use this when a scene's animation is cut off before it finishes, or a beat feels rushed.

Tell Claude which scene feels rushed, for example, "The dashboard scene ends before the chart finishes." Claude adds a short pause to the voice at that point. The recording stays the same.

**Result:** The scene stays on screen until its animation finishes.

## Add a vertical or square copy

Phone feeds and some social posts need a different shape.

Tell Claude which cut you want in another shape, for example, "Make a vertical copy of the 15-second cut." Claude adds the new cut. It reuses the original cut's recording, so you don't need a new take.

**Result:** You get a vertical (1080 × 1920 pixels) or square (1080 × 1080 pixels) video.

## Turn captions on or off

By default, only the shorter cuts have captions. You can change this for any cut.

Tell Claude which cut and whether you want captions on or off.

**Result:** Claude renders the cut again. Captions appear word by word, burned into the video.

If your product name shows up spelled wrong in the captions, see [The product name is spelled wrong in the captions](../troubleshooting.md#the-product-name-is-spelled-wrong-in-the-captions).

## Change the brand

Use this when your brand changes, for example the colors, logo, font, website address, or call to action.

1. If you keep your brand in a brand book or a brand folder, update it first.
2. Tell Claude what changed, for example, "I updated our brand book in ~/Brand. Update the video to match."

   Alternatively, name the change directly. Give colors as six-digit hex codes, such as `#292923`. For a new logo, tell Claude where the file is.
3. Review the updated videos.

**Result:** Every cut uses the new branding. You don't need a new take unless the voice says the changed text, such as a new website address.

## Related topics

- [Add screenshots, footage, or music](add-screenshots-footage-music.md)
- [Troubleshooting](../troubleshooting.md)
