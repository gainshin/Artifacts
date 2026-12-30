# agent.md: make your own version with AI

[中文](agent.md)

This guide has two readers: people who want their own version (no design or coding needed), and the AI that helps them.

- **Try it**: <https://gainshin.github.io/Artifacts/algorithm-free-gym.html>
- **Files**: <https://github.com/gainshin/Artifacts>

The example is Algorithm-Free Gym. It plays only the YouTube channels you choose, recommends nothing, and stops when the video ends.

## Files you need

| File | What it is for |
|---|---|
| `algorithm-free-gym.html` | The finished player, and your starting point |
| `workbench.html` | The self-check tool. It puts the player in nine situations and points out problems. [Download it from my artifact](https://claude.ai/artifact/SxtXg4azyPPyMcehb3Ff58) and save it under this name |
| `Design.md` | The design rules: colors, text sizes, spacing and what to avoid (in Chinese; AI can read it) |

## Before you start using this

### Risks

- **AI makes mistakes.** It may invent video IDs, break features, or call something done without testing it. Back up before each change, and try the result yourself.
- **A skill is a set of instructions for AI.** An outside skill may ask the AI to run programs or change files, and its contents can change. Read it first, and skip it if you have doubts.
- **Keep sensitive data out.** Don't paste passwords, keys or personal data to AI, or put them in this folder. While the local server runs, others on your network may be able to see the folder. Anything you push to a public GitHub repository is visible to everyone.
- **Playing a video connects to YouTube.** YouTube may collect viewing data, and a video may be removed or blocked from embedding.
- **Exercise can cause injury.** The videos are general content, not made for you, and don't replace medical advice. Stop if you feel unwell.

These files are provided as is, with no promise that they are free of errors. Use your own judgment.

### Where the content comes from

- **Open-source skills**: the skills listed near the end belong to their own authors. Follow each one's license.
- **Third-party content**: YouTube videos, channel names and the player belong to the channels and YouTube. Fonts come from Google Fonts.
- **Made by the author**: everything else, including the player interface, the self-check tool, `Design.md` and this guide, was made by [gainshin](https://github.com/gainshin).

### License

Code made by the author (HTML, CSS, JavaScript) is under [MIT](LICENSE). Documents (`.md` files) are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Both allow changes and commercial use, as long as you keep the author and license information. Open-source skills and third-party content are not covered.

## Part 1: steps for people

### 1. Open the tool

1. Put the three files in one folder.
2. Open a terminal in that folder and run:

   ```sh
   python3 -m http.server 8765
   ```

3. Open <http://localhost:8765/workbench.html> in a browser. Switch language at the top right.

Double-clicking the file will not work, because YouTube and the tool both need a web address. If you have never used a terminal, paste this section to your AI and ask it to guide you one step at a time.

### 2. Put in your own content

Copy `algorithm-free-gym.html`, name the copy `my-version.html`, and give it to your AI with this guide and `Design.md`. Then paste:

> Read agent.en.md and Design.md first.
> Replace the eight channels in my-version.html with these: (paste channel names or links, and a category for each)
> Change the content only. Leave the layout and styles alone. Verify every video ID and length. If you can't find one, tell me. Don't make it up.

### 3. Find the problems

Ask your AI to add your file to the tool: "Add the line `['my-version.html','My version',1]` to `FILES` in workbench.html." Reload, then pick it under Version.

You don't need design knowledge to judge the result. Do three things:

1. On the left, click through all nine tasks from top to bottom.
2. Read the question at the lower left, such as "Can you pick one without scrolling?" Red means it failed, and the line below says how to fix it.
3. On the right, look at Automatic checks. Click an item to see where it is on the screen.

### 4. Change one thing at a time

> In the task "Finished", "Videos still in view" is 2. It should be 0.
> Fix only this. Leave everything else alone. Then tell me what you changed, with the number before and after.

Copying the task name, item and number from the screen works better than saying "it looks bad". Add a screenshot if you can.

**If the AI changes too much**, say: "Go back to the previous version and change only what I asked for."

### 5. Confirm the fix

- What was red is now green, and no other task turned red.
- Use Compare to put it beside the previous version. Only the part you asked about should differ.
- Open it on a phone, pick a video and play it to the end.

Passing every number doesn't mean it works well. Always try it yourself.

### 6. Put it online

1. Upload the files to your own GitHub repository.
2. Go to Settings → Pages. Set Source to Deploy from a branch, choose `main` and `/ (root)`, and click Save.
3. Wait a few minutes. The address is `https://your-account.github.io/repository-name/file-name.html`.

If you use the home page, add an entry to the `A` array in `index.html`.

## Part 2: rules for the AI

### Before you start

1. Read `Design.md`, then the file you will change.
2. Say in one sentence what you will change and what you will leave alone.
3. Save a new file or a backup first, so the person can always go back.

### While you work

- **Do only what was asked.** If you notice other problems, list them and wait for a decision.
- If the person points at one word, change that word. Don't rebuild the layout.
- Keep the main visual. Don't add card frames, numbering, badges or slogans.
- Don't repeat the same word on every row.
- Name buttons by what happens when you press them, in the user's words, not internal terms.
- Don't show a feature that can't work. For example, hide the option to play real videos when YouTube can't be reached.
- Verify video IDs, lengths and channel IDs. Never guess.
- If you need a new color, text size or spacing, add it to the design values in `Design.md` first, then change the screen.

### Names you must not change

The tool uses these names to operate the page. If you rename them, the checks stop working:

- Element ids: `bar`, `seg`, `list`, `src`, `more`, `none`, `play`, `yt`, `done`, `pp`, `mark`, `close`, `err`, `days`
- Classes: `.pl` (plate), `.scr` (video frame), `.done` (finished screen), `.del` (remove button)
- Browser storage key: `gym`

### Where the content lives

The eight channels are in the `R` array, one entry each:

```js
['瑜珈','Yoga With Adriene','channel ID','#1b7a3e','#fff',66,`videoID|title|min:sec
videoID|title|min:sec`]
```

In order: category, channel name, channel ID (starts with `UC`), plate color, text color, plate height in percent, and the video list. Category names also appear in `cats` inside `I18N`. Change both the Chinese and the English ones.

Text on a plate needs a contrast of at least 4.5. After you swap a channel, check each video through YouTube's oEmbed address: it must exist, and its author must be that channel.

### When you finish

1. Go through the nine tasks at width 390, then look at 320 and 1280.
2. Report what you changed, the numbers before and after, and what is still unsolved.
3. If you didn't actually test something, write "not tested yet". Don't say "done".

## Design skills

Use them in this order. A later step doesn't overturn an earlier one:

1. [`taste-skill`](https://github.com/leonxlnx/taste-skill): set the visual direction and take things away
2. [`jakubkrehel/skills`](https://github.com/jakubkrehel/skills): contrast, type, spacing and small motion
3. [`hueyexe/frontend-agent-skills`](https://github.com/hueyexe/frontend-agent-skills): form validation and preventing mistakes

You don't have to install them. Paste the links to your AI and ask it to read them first. This order comes from this one project and hasn't been tested on others.

## Using it for something else

`workbench.html` is written for this player. To check a different artifact, ask your AI to change these five places:

| Place | Change it to |
|---|---|
| `FILES` | Your list of files |
| `STATES` and `ASK` | What people need to get done, and the question each task must answer |
| `seed` | The data each task starts with |
| `open` | How to bring the page to that task |
| `judge` | What to measure, and what counts as a pass |

Automatic checks and Design system view work on any web page as they are. Critique and changes belongs to this example, so you can delete it. English text for the tool is in `EN`.

## Known limits

- YouTube controls the ads, so they can't be turned off. It may also show other videos when you pause.
- The workout log stays in one browser and doesn't follow you to another device.
- The pass marks at the lower left, such as "at least 2 videos", are this project's starting point. Adjust them.
- The automatic checks catch contrast, size and overflow. They can't tell whether it looks good.
