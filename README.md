# Crosstalk

Crosstalk listens to your voice call, follows what you and your friends decide to build, and writes the prompt for your AI coding tool.

![Crosstalk following a call about a landing page](screenshot.png)

## Download

**[Download Crosstalk for Windows](../../releases/latest/download/Crosstalk.zip)**

1. Right-click the zip and choose **Extract All**.
2. Open **Crosstalk** in the new folder. Windows may say it protected your PC, because the app isn't signed. Choose **More info**, then **Run anyway**.
3. The first launch downloads what the app runs on (about 100 MB) and sets itself up. This happens once.
4. Crosstalk then asks you to download a speech model, 104 to 671 MB depending on your PC.

You need 64-bit Windows 10 (version 2004) or newer, or Windows 11.

## Using it

1. **Brain:** pick the AI that follows the call, and its model. Claude and ChatGPT run in the background on your own plan, through the tools their desktop apps install. LM Studio and Ollama run on your PC. API keys work too.
2. **Call:** choose your microphone and the call app, such as Discord. Crosstalk hears only that app, so music and videos stay out.
3. **Start listening** and talk. When you've agreed on something, choose **Write prompt**, edit it if you like, then **Send**.

Tell everyone on the call that you're using it, and make sure they're fine with it.

To label friends by voice, download **Voice matching** (27 MB) under Setup. They show up as Friend 1, Friend 2 and so on. Click a label to name them.

## It learns as you use it

- **Voices:** friends you choose to remember are recognised next time, and more reliably after a few calls.
- **Words:** when a name is heard wrong, choose the pencil on that line and correct it. Pick **Always** and it's fixed from then on.
- **Your style:** change prompts before you send them, and it picks up what your changes have in common.
- **Past calls:** when a call picks up an earlier project, that call's plan is used too.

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
- Calls and prompts are saved as text in `%APPDATA%\Crosstalk`. You can turn that off under Setup.
- Voiceprints never leave your PC, and end with the call unless you choose to recognise someone next time.
- What it learns stays on your PC, except the words, prompt preferences and past plans your brain needs. Anything learned with LM Studio or Ollama is never sent to an online brain.
- API keys are kept in Windows Credential Manager.
- Crosstalk gets new versions from this page. Nothing from your calls is sent, and you can turn it off under Setup.

## Removing it

Delete the Crosstalk folder, `%LOCALAPPDATA%\Crosstalk` and `%APPDATA%\Crosstalk`.

## License

Free to download and use. The source code isn't published, and copying, changing or redistributing the app isn't allowed. See [LICENSE.txt](LICENSE.txt).
