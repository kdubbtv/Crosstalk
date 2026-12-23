# Crosstalk

Crosstalk listens to your voice call, follows what you and your friends decide to build, and writes the prompt for your AI coding tool.

![Crosstalk following a made-up call about picking a movie](screenshot.png)

## Download

**[Download Crosstalk for Windows](../../releases/latest/download/Crosstalk.zip)**

1. Right-click the zip and choose **Extract All**.
2. Open **Crosstalk** in the new folder. Windows may say it protected your PC, because the app isn't signed. Choose **More info**, then **Run anyway**.
3. The first launch downloads what the app runs on (about 80 MB) and sets itself up. This happens once.
4. Crosstalk then asks you to download a speech model, 104 to 671 MB depending on your PC.

You need 64-bit Windows 10 (version 2004) or newer, or Windows 11.

## Using it

The first launch checks your microphone and the call, and helps you choose the AI that follows along. Claude and ChatGPT run in the background on your own plan, through the tools their desktop apps install. LM Studio and Ollama run on your PC. API keys work too. Not sure yet? Watch the sample call first.

1. **Listen** and talk. The plan collects what you agree on, what you rule out and what's still open. You can edit or pin anything in it. Crosstalk hears only the call app you choose, so music and videos stay out.
2. **Write the prompt** when you're ready. Change it yourself, or ask for a change like "keep it shorter".
3. **Send** it to Claude, ChatGPT, Codex, Cursor or another window. If that window closed or changed, nothing is sent.

Tell everyone on the call that you're using it, and make sure they're fine with it.

To label friends by voice, turn on **Tell voices apart** in Settings (a 27 MB download). Click a label to name them.

## It learns as you use it

- **Voices:** friends you choose to remember are recognised next time, and more reliably after a few calls.
- **Words:** when a name is heard wrong, choose the pencil on that line and correct it. Pick **Always** and it's fixed from then on.
- **Your style:** change prompts before you send them, and it picks up what your changes have in common.
- **Projects:** each one keeps its own note, words and past calls. When a call picks up where another left off, that plan is used too.

**Memory** in the side menu shows everything it has learned, and lets you delete any of it.

| Shortcut, from any app | |
|---|---|
| Ctrl+Alt+L | Start or stop listening |
| Ctrl+Alt+P | Write a prompt |
| Ctrl+Alt+Enter | Send it |

## Updating

From version 0.3.0, Crosstalk gets new versions by itself when you open it. If one comes out while it's open, **Update available** appears in the side menu. Choose it to update and reopen. Your settings and calls stay.

On an older version, download the zip once more, close Crosstalk, then extract the zip and open the new copy.

## Your privacy

- Speech becomes text on your PC. Sound is never saved or uploaded.
- The text goes to the brain you picked. With LM Studio or Ollama it stays on your PC.
- Calls and prompts are saved as text in `%APPDATA%\Crosstalk`. You can turn that off in Settings.
- Voiceprints never leave your PC, and end with the call unless you choose to recognise someone next time.
- What it learns stays on your PC, except the words, prompt preferences and past plans your brain needs. Anything learned with LM Studio or Ollama is never sent to an online brain.
- API keys are kept in Windows Credential Manager.
- **Counting is up to you.** Crosstalk asks once whether it may count you, so its maker can see how many people are using it. Nothing is sent unless you say yes. Then it sends a random number made only for this, the version, and whether Crosstalk is open. The counter keeps that number with the version, when it first and last saw it, and how often it came back. Your calls, prompts, voices and name are never part of it.
- The counter runs on Cloudflare, which sees your internet address like any website does. Crosstalk's counter doesn't save it. Turn counting off in Settings and your number is deleted. Without use, it's deleted after 90 days.
- Crosstalk gets new versions from this page. Nothing from your calls is sent, and you can turn it off in Settings.

## Support Crosstalk

Crosstalk is free to download. If it helps you, you can [leave a tip on Ko-fi](https://ko-fi.com/kdubbtv). A tip doesn't unlock anything.

## Removing it

Delete the Crosstalk folder, `%LOCALAPPDATA%\Crosstalk` and `%APPDATA%\Crosstalk`.

## License

Free to download and use. The source code isn't published, and copying, changing or redistributing the app isn't allowed. See [LICENSE.txt](LICENSE.txt).
