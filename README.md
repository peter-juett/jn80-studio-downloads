# JN-80 Studio: downloads

Free companion app for the **Behringer JN-80**. It shows the whole front panel on your computer, follows the knobs you turn on the synth, lets you control the synth from the screen, includes a MIDI monitor, a chord-naming keyboard you can click to play, and can read all your patches, save them to a backup file, and send patches from a `.syx` file to the synth, one at a time or several in one go.

**It only changes the patches stored in your synth when you choose Patches > Send patch to synth or Patches > Send several patches to synth and confirm.** Before replacing patches it keeps a copy of the old ones, and afterwards it reads the slots back to check. Everything else changes only the live sound (control changes, patch select and notes) or reads patches from the synth. It runs on your own computer and needs no internet. Tested on Mac and Windows with a Behringer JN-80.

## Download
Go to **[Releases](../../releases/latest)** and download **JN-80-Studio-mac.zip** (Mac) or **JN-80-Studio-windows.zip** (Windows).

## What you need
- A Behringer JN-80 connected to your computer with a USB cable (switch it on first).
- A Mac or a Windows PC. No other software is needed.

## Mac

1. Download **JN-80-Studio-mac.zip** and double-click it to unzip. You get an app called **JN-80 Studio**.
2. Drag it into your **Applications** folder (or anywhere you like).
3. Double-click it. macOS will say it "Not Opened" because the app is not signed by Apple. This is expected. Click **Done** (not "Move to Trash").
4. Open **System Settings > Privacy & Security** and scroll to the bottom. Next to the message about "JN-80 Studio" click **Open Anyway**, enter your Mac password or use Touch ID, then click **Open**.
5. From now on a normal double-click works.

If macOS says the app is "damaged": it is not, this is the download quarantine flag. Open Terminal and run this, then try again (change the path if the app is somewhere else):

    xattr -cr /Applications/"JN-80 Studio.app"

## Windows

1. Download **JN-80-Studio-windows.zip**, right-click it and choose **Extract All**.
2. Open the folder and double-click **JN-80 Studio.exe**.
3. If a blue "Windows protected your PC" box appears, click **More info**, then **Run anyway**. This appears because the app is not signed with a paid certificate.

## Using it
- Your browser opens on Studio. When the synth is found, **JN-80 connected** turns green and the panel follows the knobs you turn.
- Open **Patches > Read all patches from synth** to load your patches into Studio, then **Patches > "Save all patches"** to keep a backup file.
- To put a patch from a `.syx` file into the synth, use **Patches > Load patch(es)**, then **Patches > Send patch to synth**, and type the address to send it to (A01 to T20). It replaces what is stored there, so keep a full backup first.
- To put several patches from a `.syx` file into the synth, use **Patches > Load patch(es)**, then **Patches > Send several patches to synth**:
  - Tick the patches you want. You can search, and use **Select all** or **Clear**. A patch whose slot on the synth already holds a different patch starts unticked.
  - Choose where they go: **Keep the addresses from the file**, or **Start at bank X, slot Y** to put them in the slots one after another. A preview shows where each patch goes (for example "T01 <- Sega Lead").
  - Click **Send**. Studio first reads every slot it is about to fill and saves all the patches it finds there in one backup file. If it cannot save that file, it sends nothing.
  - Confirm. The message tells you how many stored patches will be replaced.
  - Studio sends the patches one at a time, reads every slot back, and tells you how many were stored. **Cancel** stops after the current patch.
  - Tick **When finished, open a list of the stored patches** to see them in a new browser tab afterwards, with the stored patches highlighted.
  - Keep a full backup before you load the file (**Read all patches from synth**, then **"Save all patches"**). Sending several patches is new in 0.3.0. In its first test on a JN-80, 167 patches were all stored.
- **Patches > View all patches** opens a list in a new browser tab, with a search box. **On the synth** shows every slot (use **Read all patches from synth** first); **In the loaded file** shows the patches from the `.syx` file you loaded, and what the synth holds in each of those slots.
- Click **Quit** in the top bar when you are finished.
- Your settings and backups are kept in your user folder:
  - Mac: `~/Library/Application Support/JN-80 Studio`
  - Windows: `%APPDATA%\JN-80 Studio`

## Linux
There is no packaged app. Studio runs from source: install Python 3 and `pip install -r requirements.txt`, then run `python3 jn80_studio.py`.

## Trouble?
- **"JN-80 not found":** switch the synth on, check the USB cable, and close any other program that uses its MIDI port (your music software, for example). Then reload the page.
- **The page is blank:** make sure no other copy of Studio is running, then start it again.
- **Anything else:** please report it at the project page with what you saw.

---
This is an independent, unofficial project and is not made or endorsed by Behringer. Patch files are not included. Keep your own backups.
