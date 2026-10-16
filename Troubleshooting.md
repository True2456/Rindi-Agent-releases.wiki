**The first reply takes a long time.** The model is loading into memory. To load it in advance, click **Load** in the composer. Later replies start much faster, and switching between recent chats doesn't reprocess them.

**"Not enough memory", or the Mac slows down badly.** The model needs the memory listed in [section 1](Install-and-set-up-a-model#choose-a-model). Close other memory-heavy apps, or use the 27B model. **Unload** in the composer frees the model's memory without quitting.

**A download stopped.** Open **Model Setup** and click **Download** again. It resumes where it left off.

**Computer Use can see windows but can't click or type.** Turn on **Settings › Tools & Permissions › Native app control**, and check that Rindi-Agent is enabled under **System Settings › Privacy & Security › Device Control and Data Access**.

**Computer Use says Screen Recording is missing.** Enable Rindi-Agent under **System Settings › Privacy & Security › Screen Recording**. If the message names *Rindi Computer Use*, click **Reveal Rindi Computer Use** in the Computer Use window and drag the helper into that list. Quit and reopen Rindi-Agent afterwards.

**The microphone button shows an error.** Allow Rindi-Agent under **System Settings › Privacy & Security › Microphone** and **› Speech Recognition**, then try again.

**Replies are read in a robotic voice, or the voice list is empty.** Download a Premium or Enhanced voice for your language with **Settings › Voice › Manage System Voices in macOS…**.

**A command fails with a sandbox error.** By default, commands can write only inside the workspace. If the task really needs more, change **Workspace sandbox** in **Settings › Tools & Permissions**.

**Something else went wrong.** Open an [issue](https://github.com/True2456/Rindi-Agent-releases/issues) and include the runtime log (**Settings › About › Runtime log › Reveal**). Check the log for anything private first: it can include file names from your projects.
