# Teams Transcript Parser

A single-file, offline tool that turns the raw transcript data behind a Microsoft Teams meeting recording into a clean, readable transcript you can copy or download — with speaker names and timestamps, in chronological order.

It exists because Teams' built-in transcript **Download** is often greyed out (e.g. you're not the organizer) and live-caption scraping only captures the few lines currently on screen. The full transcript, however, is delivered to your browser as JSON. This tool parses that JSON into usable text.

## Requirements

Just a web browser. Nothing is installed, and no data leaves your machine — the page parses everything locally in the browser.

## Getting the transcript data

You provide the tool with the JSON response that Teams/Stream loads for the meeting. To capture it:

1. Open the meeting's recording/recap page in the browser (Teams or the Stream player).
2. Open Developer Tools with **F12**, then go to the **Network** tab. Tick **Preserve log** so nothing is lost on navigation.
3. In the filter box, type `WorkingSetFiles`. Reload the page or open the transcript so the request fires.
4. Click the `WorkingSetFiles` request. Confirm it's the right one by checking the **Response** / **Preview** tab — you should see a large blob containing `TranscriptJson`.
5. Right-click the request → **Copy** → **Copy response**. This puts the whole JSON on your clipboard.

You don't need to isolate the transcript portion — copy the entire response (the object beginning with `{ "@odata.context": … }`). The tool finds the transcript inside it.

## Using the parser

1. **Save the tool locally.** Put `teams-transcript-parser.html` somewhere convenient and double-click it to open in your browser. Running it as a local file is what makes the **Download** and **Copy** buttons work reliably — inside a Microsoft page or a sandboxed viewer, browser security often blocks those actions.
2. **Paste** the copied response into the top box.
3. Click **Parse transcript**.
4. Take the result with **Copy** (paste straight into a document or an AI prompt) or **Download .txt**. If a button is ever blocked, click inside the output box and use Ctrl/Cmd+A then Ctrl/Cmd+C.

## Options

Three toggles control the output:

- **Include timestamps** — prefixes each line with `[HH:MM:SS]` (the moment the utterance started).
- **Merge consecutive lines by the same speaker** — combines back-to-back utterances from one person into a single block for readability. Turn off to keep every utterance on its own line.
- **Include meeting header** — adds a title line with the meeting name, date, speaker count, and line count, read automatically from the response.

## Output format

```
Daily Standup Meeting — 2026-07-03
————————————————————————————————————————
[00:00:15] Endi Shima: I guess some ball is here.
[00:04:15] Ergest Zykollari: Or we can do it like this. We can go briefly through what we currently have and then set up a meeting...
[00:15:24] Geiv Tomco: I think this can wait until the next sprint. Finish whatever is in the sprint...
```

## Troubleshooting

**Nothing downloaded.** The parse likely still succeeded; the download was blocked. Use the **Copy** button, or select the output text manually. Running the tool from a saved local file (rather than a preview) avoids this.

**"That doesn't parse as JSON."** The clipboard didn't contain the full response. Redo the **Copy response** step on the `WorkingSetFiles` request, making sure you copied the whole thing.

**"Couldn't find a transcript in there."** You copied the response of a different request. It must be the one with a `TranscriptJson` field — filter the Network tab by `WorkingSetFiles` to find it.

**The transcript looks truncated.** The copied response was incomplete (large responses can be cut off if copied mid-load). Reload, let the request finish, then copy again.

## A note on accuracy

The transcript is Microsoft's automatic speech-to-text, so short or overlapping utterances are frequently mis-transcribed and low-confidence filler ("okay", "mhm") is scattered throughout. It's perfectly good as raw material — for summaries, action items, or feeding to an AI — but don't treat any single oddly-worded line as an exact quote.

## Optional companion: console grabber

If you'd rather skip the copy-paste, `teams-transcript-grabber.js` is a browser-console script that hooks into the request the Teams app already makes and saves the transcript automatically. It's less predictable than this parser (it depends on catching the request live and on your session token), so this paste-in parser remains the dependable fallback.
