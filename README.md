# ContentSkills: a beginner's guide

How to get ContentSkills onto your own computer, open it, and make your first video, written for someone who has
never used a terminal or GitHub.

The dashboard link is in [DASHBOARD-LINK.md](DASHBOARD-LINK.md).

## First, what ContentSkills is

ContentSkills is not an app you download and double-click. It is a **folder of code** that **Claude Code**, Anthropic's
coding assistant, runs for you. You never type code: you chat with Claude in plain English ("edit this video") and it
does the work. Your videos are made on your own computer, and you watch and approve them in your web browser.

So you need two things:

1. **Claude Code**, the assistant that runs everything. It comes with the Claude desktop app, and it needs a paid
   Claude plan.
2. **The ContentSkills folder**, which Claude downloads and installs for you in step 2 below.

## Step 1: Install Claude Code (once)

**Mac or Windows**

1. Go to **https://claude.ai/download**, download the Claude desktop app and install it like any other app.
2. Open it and sign in to your Claude account.
3. Click the **Code** tab at the top. That tab is Claude Code.

**Linux** (there is no desktop app)

1. Open the **Terminal** app.
2. Paste this line and press Enter:

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```

3. Type `claude` and press Enter, then sign in when it asks.

## Step 2: Install ContentSkills (once)

1. In Claude Code, type this message and send it:

   ```text
   setup https://github.com/blotato/contentskills
   ```

2. Claude downloads the ContentSkills folder into your **home folder** as `contentskills`, then installs the tools it
   needs (Node, FFmpeg, uv). It asks before installing anything.
   - On a Mac, a **password box** may pop up. That is your Mac asking permission. Typing your Mac password there is
     expected. Never paste a password into the chat.
3. Setup downloads about 1.5 to 2 GB of voice and video tools, so it takes a while. Leave it running.
4. Claude asks for your name and your social handle. Leave the handle blank if you don't have one, and say so: then
   no handle appears on your videos.
5. When it's done, Claude gives you a link to the **dashboard**. See below.

### Where the folder is

- **Mac:** open **Finder**, press **Cmd + Shift + H** (your home folder) and you'll see `contentskills`.
- **Windows:** open **File Explorer**, go to `C:\Users\<your name>\` and you'll see `contentskills`.
- **Linux:** it's at `~/contentskills`.

You can look inside, but you don't need to double-click anything in it. Your own videos end up inside its
`projects` folder, one folder per video.

## Step 3: Open ContentSkills each time you want a video

This replaces the double-click you'd expect from a normal app.

**Mac or Windows (desktop app)**

1. Open the Claude app and click the **Code** tab.
2. Choose the **`contentskills`** folder as the folder to work in (the folder picker is in the Code tab).
3. Start chatting.

**Linux (terminal)**

1. Open **Terminal**.
2. Type `cd ~/contentskills` and press Enter. This moves you into the folder.
3. Type `claude` and press Enter.

**It must be the `contentskills` folder.** That's where Claude finds the video instructions.

## Step 4: The dashboard (your videos in the browser)

The dashboard is a web page that only runs on **your own computer** while ContentSkills is running:

**http://localhost:4600/dashboard/**

- Open it in Chrome, Safari or any browser **on the same computer**. It shows every video you've made, the storyboards
  waiting for your approval and the effects library.
- "localhost" means "this computer". The link doesn't work on another computer, on your phone, or for anyone you
  send it to.
- If the page doesn't load, say **"open my dashboard"** in Claude Code. Claude starts it and gives you the right link.
  The number can change (4601, 4602, ...) if another app is using 4600.

## Step 5: Make your first video

### Option A: Edit a video you filmed (a talking-to-camera clip)

1. Film yourself talking on your phone and copy the video to your computer (your Downloads folder is fine).
2. In Claude Code, type **"edit this video"** and **drag the video file into the chat window**. Or type where it is,
   e.g. `Make a video from ~/Downloads/take1.mov`.
3. Claude cuts out the pauses and "ums", finds your face, and plans captions and graphics. Then it sends you a
   **storyboard** link.

### Option B: A video without filming (faceless)

Type something like **"make a 30-second faceless video about 5 ways creators make money"**. Claude writes the script,
records a free computer voice and picks a visual for each line. Then it sends you a storyboard link.

### Then, for either option

1. **Approve the plan.** Open the storyboard link. It's a phone-size preview with one panel per scene. Press 👍 on the
   scenes you like and **✎ Change** on the ones you don't, and say why. When it looks right, press **Make my video**.
2. **Wait for the video.** Making it takes a few minutes.
3. **Fix things.** Claude sends a **review page** link. Watch the video, pause anywhere, type what's wrong (e.g.
   "captions smaller") and press **Make a new version**. To see the frame Claude should look at, press **Screenshot**.
4. **Finish.** When you're happy, press **Finish video ✓**. The video downloads to your computer. A copy is also saved
   as `final.mp4` in that video's folder inside `contentskills/projects/`.

### Optional: posting

To post the finished video, say "post this video to Instagram and TikTok". This uses Blotato (https://www.blotato.com),
which you connect first. Claude always checks the accounts, caption and time with you before posting anything.

## More things to try

- `Edit ~/Downloads/take1.mov in this style: <paste an Instagram Reel link>`: copies a look you like (colours, fonts,
  captions, pace).
- `Make a video from ~/Downloads/take1.mov in the comic theme`: picks a whole look. Themes include modern (the
  default), minimal, editorial, glass, fashion, futuristic, comic, lifestyle, historical, grunge and horror.
- `write a 30-second script about <topic>`: just the script.

The full list of prompts and settings is in ContentSkills' own guide: `contentskills/docs/GUIDE.md`, or online at
https://github.com/blotato/contentskills/blob/main/docs/GUIDE.md.

## Running it in a cloud session instead

ContentSkills was first set up in a **Claude Code cloud session**, not on a personal computer. That works, but:

- the dashboard link only opens inside the cloud machine, not in your own browser;
- the cloud machine is temporary, so its downloads and videos disappear when the session ends.

To actually watch and approve your videos, use the steps above on your own computer.
