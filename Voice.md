You can dictate prompts instead of typing them, and have replies read aloud. Both use the speech technology built into macOS.

## Dictate a prompt

1. Click the **microphone** in the composer. The first time, macOS asks to let Rindi-Agent use the microphone and speech recognition. Allow both.
2. Speak. Your words appear in the composer as you talk, after anything you had already typed.
3. Click the button again (it's red while it listens) to stop. Check the text, fix anything that was misheard, and press Return. Dictated text is never sent on its own.

Dictation uses your Mac's language, or US English if that language isn't available. When macOS can recognise your language on the Mac, it does, and your voice stays on the Mac. For languages it can't, macOS uses Apple's online speech service instead.

## Have replies read aloud

- **Every reply:** click the **speaker** in the composer, or turn on **Settings › Voice › Read completed responses aloud**. Each reply is read when it finishes. Turning it off, or switching to another chat, stops the reading.
- **One message:** click the speaker under that message. Click it again to stop.
- **Save as audio:** the arrow under a message saves the spoken version as a `.wav`, `.m4a` or `.aiff` file.

Only the reply itself is read. Reasoning, tool calls and code blocks are skipped, Markdown symbols are left out, and links are read by their text.

## Choose a voice

![Settings › Voice, with Read completed responses aloud, the voice picker set to Automatic, Rate and Volume](https://raw.githubusercontent.com/True2456/Rindi-Agent-releases/main/docs/images/17-settings-voice.png)

- **Voice / accent:** **Automatic** picks the best voice installed for your language. The list shows only natural-sounding voices: Premium, Enhanced and Siri voices, and your Personal Voice.
- **Manage System Voices in macOS…** opens **System Settings › Accessibility › Spoken Content**, where you can download more voices. Premium voices sound the most natural.
- **Rate** and **Volume** set the speed and loudness.

**Personal Voice:** if you've created one in **System Settings › Accessibility › Personal Voice**, macOS asks once whether Rindi-Agent may use it. After you allow it, your voice appears in the list.

## Audio files from the agent

The agent can also turn text into an audio file in your workspace, such as a narration or an audio version of a document. It uses your voice and volume settings unless you ask for a different voice. Like any other file change, it waits for **Allow Once** in Approve mode.
