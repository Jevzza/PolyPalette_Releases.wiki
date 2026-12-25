# Installing PolyPalette

**On this page**

1. [What you're installing](#what-youre-installing)
2. [Step 1. Install the application](#step-1-install-the-application)
3. [Step 2. Activate](#step-2-activate)
4. [Step 3. Connect 3ds Max or Blender](#step-3-connect-3ds-max-or-blender)
5. [Sample Resources](#sample-resources)
6. [When it won't connect](#when-it-wont-connect)
7. [If Windows blocks PolyPalette](#if-windows-blocks-polypalette)
8. [Updating](#updating)
9. [Uninstalling](#uninstalling)
10. [A few last things](#a-few-last-things)

---

## What you're installing

Two pieces:

1. **The application**, which you install yourself.
2. **A plugin for each 3D application**, which PolyPalette installs for you from the
   **Connection** tab.

You need 64-bit Windows 10 or 11, and **3ds Max 2024** or **Blender 4.2**, or anything newer.

---

## Step 1. Install the application

1. Run **`PolyPalette-Installer-<version>.exe`**.
2. Accept the license agreement and read the privacy notice.
3. Keep the folder it suggests, or choose your own.
4. Tick **Create a desktop shortcut** if you want one, then install.

It installs into your own user folder:

```
C:\Users\<you>\AppData\Local\PolyPalette
```

Avoid Program Files, or anywhere else that needs administrator permission. Windows would ask for
approval on every update. Setup warns you if you pick one.

**Your own work is kept in that same folder:**

| What | Where |
|---|---|
| Your settings | `PolyPalette_Settings\` |
| Your sets | `PolyPalette_Set_Data\` |
| Your meshes | `PolyPalette_Set_Data\Meshes\` |

It belongs to your Windows account, so someone else signing in to the same PC gets their own.

If Windows stops the installer or PolyPalette from running, see
[If Windows blocks PolyPalette](#if-windows-blocks-polypalette).

---

## Step 2. Activate

The first time you open PolyPalette, the Welcome screen shows a **Your Licence** card.

- **To try it first**, press **START TRIAL**.
- **If you've bought a license**, paste your key into the box and press **ACTIVATE**.
- **To do it later**, press **CONTINUE**. The tools and the **Connection** tab stay hidden until you
  start a trial or activate.

You can do the same any time on the **About** tab, under **LICENCE**. The heading shows where you
stand, such as **LICENSED** or **TRIAL**.

### Moving to another computer

On the old computer, press **DEACTIVATE** under **LICENCE**. Then activate on the new one.
Keep a copy of your key first, as **DEACTIVATE** clears it from the box.

If you can't get to the old computer, press **ACTIVATE** on the new one anyway. The button changes to
**FORCE ACTIVATE**. Press that and confirm. Your license moves here, and the other computer is signed
out. If it's refused because you moved it recently, try again later.

### Maintenance

Your license doesn't expire. **Maintenance** is what brings you new versions. See
[Maintenance](Buying-Help-and-Feedback#maintenance).

---

## Step 3. Connect 3ds Max or Blender

The first time, a **Connect Your 3D App** card opens on the **Connection** tab. Press **GOT IT** to
close it.

**HOSTS** lists each version of 3ds Max and Blender on your computer. For each one you want to use:

1. Press **INSTALL PLUGIN**. This also switches the plugin on.
2. If that application's already open, restart it.
3. Press **LAUNCH**. PolyPalette connects as soon as it's open.

The badge reads **CONNECTED** when it's ready. From then on it connects by itself.

Opening 3ds Max or Blender also opens PolyPalette. To stop that, turn off **Launch at Max startup** in
**Options**. It covers Blender too.

![The Connection tab, with numbers](images/installing-connection-tab.png)

1. The badge shows if it's connected
2. The main button, here **DISCONNECT**
3. **LAUNCH NEW COPY**
4. The **ENABLED** switch
5. **UNINSTALL**
6. **LAUNCH**, for an application that isn't open
7. The row of buttons for all of your applications
8. The **ADD HOST** row, for a copy that isn't in the list

### The buttons for each application

The main button changes to whatever you can do next.

| Main button | What it does |
|---|---|
| **INSTALL PLUGIN** | Puts PolyPalette's plugin into that application |
| **LAUNCH** | Starts the application and connects to it |
| **CONNECT** | Connects to a copy that's already open |
| **DISCONNECT** | Ends the connection. It stays off until you press **CONNECT**. |
| **GO TO WINDOW** | Another PolyPalette window is using that copy. Brings that window to the front. |
| **UNSUPPORTED** | That version is too old for PolyPalette |

The rest only show when they apply.

| Control | What it does |
|---|---|
| **LAUNCH NEW COPY** | Starts another copy of an application that's already open, and connects to that one |
| **ENABLED** / **DISABLED** | Whether that application connects when it starts |
| **UPDATE** | Shows when the plugin doesn't match your PolyPalette. Replaces it with the right one. |
| **UNINSTALL** | Takes the plugin out of that application |
| **REMOVE ENTRY** | Takes an application you added by hand off the list. It doesn't uninstall anything. |

### The buttons for all of them

These are under **INTEGRATIONS**.

| Control | What it does |
|---|---|
| **REFRESH** | Looks again. Press it after you install or remove a 3D application. |
| **INSTALL ALL** | Installs the plugin in every application that doesn't have it |
| **UPDATE ALL** | Updates every plugin that needs it |
| **REMOVE FROM ALL** | Takes the plugin out of every application. Your sets, meshes and settings aren't touched. |
| **ADD HOST** | Adds a copy that isn't in the list. Pick **3DS MAX** or **BLENDER**, press **BROWSE…** and choose its `.exe`. You can also type the full path and press **ADD**. |

---

## Sample Resources

Sample Resources are sets, materials, textures and meshes to try the tools on. They go straight into
your libraries.

If you're on a trial, PolyPalette offers them once and tells you how big the download is. Press
**DOWNLOAD** or **NOT NOW**.

You can get them any time on the **About** tab. Under **UTILITY**, press **DOWNLOAD** next to **SAMPLE
RESOURCES**.

![The Utility section on the About tab](images/installing-sample-resources.png)

---

## When it won't connect

A card tells you what's wrong.

| What you see | What to do |
|---|---|
| *"Install the plugin for … first"* | Press **INSTALL PLUGIN**. |
| *"PolyPalette's plugin for … is switched off"* | Switch it to **ENABLED**, then start that application again. |
| *"… is running but is not answering PolyPalette"* | Close that application, then press **LAUNCH**. |
| *"… its PolyPalette plugin never connected"* or *"… did not answer within 30 seconds"* | Check it's switched to **ENABLED**. Press **UPDATE** if you see it, then restart that application. |
| *"… another PolyPalette window took it"* or *"… is using it"* | Close that window, or use **LAUNCH NEW COPY**. |
| *"… is no longer where PolyPalette found it"* | Press **REFRESH**. |
| *"… did not open"* | Press **LAUNCH** again. |
| *"… is taking longer to start or connect than expected"* | Give it a little longer. If nothing changes, restart that application or PolyPalette. |
| *"… has not answered PolyPalette in 30 minutes"* | Press **CONNECT** once it's open. |
| *"… is not supported"* | Use 3ds Max 2024 or later, or Blender 4.2 or later. |
| **Not officially supported yet** | That version is newer than your PolyPalette knows. You can carry on, but some things may not work. |
| **Plugin out of date** | Press **UPDATE PLUGIN**. |

While an application starts, a **Booting** card shows how far along it is. **STOP WAITING** closes the
card. The application carries on opening.

If you press **LAUNCH** when it's already open, PolyPalette asks if you want to connect to that copy or
start another.

<table><tr><td>

<img src="images/only-3ds-max-bar.png" width="860" alt="3ds Max only">

If you see *"… has not been started yet"*, open that 3ds Max once by yourself and close it. Then press
**INSTALL PLUGIN** again.

</td></tr></table>

---

## If Windows blocks PolyPalette

PolyPalette doesn't have a Windows publisher signature yet, so Windows can't name who made
it. That shows up in one of two ways.

### "Windows protected your PC"

This one appears when you run the installer. If you downloaded it from our Gumroad or GitHub page, press
**More info**, then **Run anyway**.

### "Part of this app has been blocked"

This one comes from **Smart App Control**, a Windows 11 setting that stops programs it can't name the
publisher of. It doesn't offer a way to run them anyway. You'll see a Windows Security notice like
*"Some features of 3ds Max 2026 may not work because we can't confirm who published PolyPalette.exe"*,
and PolyPalette won't start or its viewport effects won't show.

It isn't a virus warning. Windows Security's **Current threats** will still say no threats
were found.

To let PolyPalette run, you have to turn Smart App Control off. **Read this first:**

- It stops checking every other program too, so only do this if you're happy with that.
- On some versions of Windows you can't switch it back on without resetting Windows.
- Your antivirus keeps working either way.

To turn it off:

1. Open **Windows Security**.
2. Go to **App & browser control**.
3. Open **Smart App Control settings** and choose **Off**.
4. Start 3ds Max or Blender again, then PolyPalette.

---

## Updating

PolyPalette updates itself when you open it. It closes, updates and opens again. 3ds Max and
Blender stay open, and your scene isn't touched. Press **CANCEL** on the update screen to skip it.

To choose for yourself, use **UPDATES** on the **About** tab.

| Control | What it does |
|---|---|
| **AUTO-UPDATE** | Keeps PolyPalette and its plugins on the newest version. On by default. |
| The version list | Pick any version, newer or older |
| **CHECK FOR UPDATES** | Looks for new versions. Once it has found some, it becomes the install button. |
| **INSTALL** or **REINSTALL**, with the version | Installs the version you picked |
| **REQUIRES MAINTENANCE** | That version came out after your maintenance ended. See [Maintenance](Buying-Help-and-Feedback#maintenance). |
| **RELEASE NOTES** | Shows what changed in the version you picked |

**Going back to an older version** turns **AUTO-UPDATE** off, so you stay on it. Pick the newest version
in the list to turn it back on. Sets, models and materials made in a newer version may not work in an
older one.

If the license agreement or privacy notice has changed, an **Updated Terms** card asks you to accept it
first. If you decline, you keep the version you have and **AUTO-UPDATE** turns off.

After an update you may be asked to restart 3ds Max or Blender.

---

## Uninstalling

1. Open **Add or remove programs** in Windows Settings and choose PolyPalette.
2. You're asked whether to take PolyPalette out of 3ds Max and Blender too. Choose **Yes**.
3. You're asked whether to remove your settings, sets and meshes. Choose **No** to keep them. **Yes**
   can't be undone.

To take it out of one 3D application only, press **UNINSTALL** for it on the **Connection** tab. For all
of them, press **REMOVE FROM ALL**.

---

## A few last things

- You can have several copies of 3ds Max and Blender open, each with its own PolyPalette window.
- Don't move the installation folder by hand, or your 3D applications won't find it. Copy your
  settings and sets somewhere safe first, then uninstall and install in the new place.
