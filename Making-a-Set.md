# Making a Set

**On this page**

1. [What a set is](#what-a-set-is)
2. [Starting a set](#starting-a-set)
3. [Trim sheets and hotspots](#trim-sheets-and-hotspots)
4. [Mesh decal sets](#mesh-decal-sets)
5. [Lettered sets for text decals](#lettered-sets-for-text-decals)
6. [Strip decal sets](#strip-decal-sets)
7. [Hotkeys](#hotkeys)
8. [Saving](#saving)
9. [After it's saved](#after-its-saved)
10. [When something goes wrong](#when-something-goes-wrong)

---

## What a set is

A **set** is one of your textures, marked up so PolyPalette knows what's on it. You do it once, and
from then on you can click any part of that texture to use it.

There are 3 kinds, called the **Tool Type**:

| Tool Type | What's on the texture | You mark it with |
|---|---|---|
| **Trim Sheet and Hotspot** | Rows of trim, or a grid of panels | Lines |
| **Mesh Decal** | Separate details such as bolts, signs and letters | Boxes |
| **Strip Decal** | Long bands that run all the way across | Boxes |

---

## Starting a set

1. Go to the **Set Manager** tab and press **New…**.
2. Pick the **Tool Type**.
3. Press **From Texture File** to choose a picture on your computer, or **From Scene Material** to
   use a material in your scene. **Cancel** starts with an empty set.
4. In the **NAME** pane, fill in **Category**, **Style** and **Set Name**.

Give the set the same name as its material. That's how PolyPalette finds the right material later.
See [Material Assignment](Material-Assignment).

The panes run in order: **NAME**, **TEXTURE**, **FIND**, **SAVE**. **GUIDE** has the same steps
inside the app.

Now follow the part below for your kind of set, then go to [Saving](#saving).

---

## Trim sheets and hotspots

1. In the **NAME** pane, set **Trims Run** to **Horizontal** or **Vertical**, to match your texture.
2. Click the texture to add a line between 2 trims. Drag a line to move it.
3. For a hotspot sheet, hold <img src="images/key-shift.png" height="22" alt="Shift"> and click to cut the rows into panels.

All the keys are in [Hotkeys](#hotkeys).

**To move a cut in one row only**, click it, then drag the middle of the handle in that row. Drag it
back to its line to join it up again.

**To make several rows into one trim**, click the tabs beside the rows, then press **GROUP TRIM**.
The rows must be next to each other.

---

## Mesh decal sets

![A decal texture with a box around each decal](images/mesh-decal-tool-making-decals.png)

1. In the **FIND** pane, press **Detect Islands**. PolyPalette puts a box around each decal it finds.
2. Fix any boxes that aren't right. Drag a box to move it, or drag its edge to resize it.
3. Draw any that were missed. Click an empty part of the texture and drag.

If it finds too much or too little, try these in the **FIND** pane:

| Control | What it does |
|---|---|
| **Find Islands In** | Which picture to look at. The opacity map, which shows what's solid and what's see-through, usually works best. |
| **Smallest Island** | Ignores anything smaller than this. Raise it if tiny dots get boxes. |
| **Box Padding** | Adds space around every box |
| **Island Detection Cut-Off** | How solid a pixel must be to count |
| **Group Touching** | Puts shapes that touch each other in one box |
| **No Overlap** | Stops boxes covering each other |

Use your set on the **Mesh Decal** tab.

---

## Lettered sets for text decals

A lettered set is a **Mesh Decal** set where every box is a letter, a number or a symbol. With one,
you can type a word on the **Mesh Decal** tab and place it as a single decal.

![A lettered set, with Alphanumeric Set switched on and a font chosen](images/making-a-set-lettered.png)

### 1. Lay out your texture

Put one character in each space, in this order, from left to right and top to bottom:

1. Letters: `A` to `Z`
2. Numbers: `0` to `9`
3. Symbols: `! ? & @ # $ % + - = * / ( ) [ ] < > : ; . , ' " ^ ~ _ | \ { }`

Only capitals are needed. Small letters you type use the capitals. You can stop after the numbers,
or after any symbol.

Leave a clear gap between characters, so each one gets its own box.

### 2. Box the characters

Press **Detect Islands** in the **FIND** pane, then check that every character has one box.

Characters made of separate pieces, such as `!`, `:` and `%`, can get a box for each piece. Hold
<img src="images/key-ctrl.png" height="22" alt="Ctrl">, click the boxes, and press the small chain link button that appears beside
them.

### 3. Switch on Alphanumeric Set

In the **SAVE** pane, under **PREVIEW ICONS**, switch on **ALPHANUMERIC SET**. Each box now shows
the character it stands for.

Check them against the texture. If they're all wrong after a certain point, a box is missing or
there's one too many just before it. Fix that first.

If only one is wrong, <img src="images/key-double-click.png" height="22" alt="Double-click"> its tag, type the right character and press <img src="images/key-enter.png" height="22" alt="Enter">. Then check
the ones after it again.

### 4. Choose the font

Letters look wrong if they're all spaced the same. An `A` next to a `V` should sit closer than an `H`
next to an `N`. This is called **kerning**, and every font has its own rules for it.

In **FONT**, choose the font you made the letters with. Your text decals then use that font's own
spacing.

- Type part of the name to shorten the list, then press <img src="images/key-enter.png" height="22" alt="Enter">.
- The font must be installed on your computer. If you've just installed it, restart PolyPalette.
- If the letters aren't from a font, leave it empty. PolyPalette spaces them by their shape.

### 5. Save and try it

Save the set, then type a word with **TEXT DECAL** on the **Mesh Decal** tab.

---

## Strip decal sets

![A texture in the Set Creator, with an orange box around the strips](images/making-a-set-strips.png)

Draw a box around each band. Each box must go from one side of the texture to the other, so the strip
can repeat along its length without a visible join.

If your texture has decals and strips on it, make it a **Mesh Decal** set. When you save, the strips
are also saved as a **Strip Decal** set with the same name.

Use your set on the **Strip Decals** tab.

---

## Hotkeys

### Everywhere

| Keys | What it does |
|---|---|
| <img src="images/key-scroll.png" height="22" alt="Scroll"> | Zoom in and out |
| <img src="images/key-middle-drag.png" height="22" alt="Middle-drag"> | Move the view |
| Middle <img src="images/key-double-click.png" height="22" alt="Double-click"> | Fit the texture to the view |
| Start to <img src="images/key-drag.png" height="22" alt="Drag">, then hold <img src="images/key-ctrl.png" height="22" alt="Ctrl"> | Snap to the grid |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-z.png" height="22" alt="Z"> | Undo |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-y.png" height="22" alt="Y"> | Redo |

### Lines, for trim sheets

| Keys | What it does |
|---|---|
| <img src="images/key-click.png" height="22" alt="Click"> | Place a line between trims |
| <img src="images/key-drag.png" height="22" alt="Drag"> a line | Move it |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-click.png" height="22" alt="Click"> | Place a cut all the way across |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-click.png" height="22" alt="Click"> | Place a cut in this row only |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> a line | Delete it |

### Boxes, for decals and strips

| Keys | What it does |
|---|---|
| <img src="images/key-drag.png" height="22" alt="Drag"> on empty space | Draw a new box |
| <img src="images/key-click.png" height="22" alt="Click"> a box | Select it |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> | Add to the selection, or take away |
| <img src="images/key-drag.png" height="22" alt="Drag"> a box | Move it |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-drag.png" height="22" alt="Drag"> | Move it in a straight line |
| <img src="images/key-alt.png" height="22" alt="Alt"> + <img src="images/key-drag.png" height="22" alt="Drag"> | Drag a copy |
| <img src="images/key-drag.png" height="22" alt="Drag"> a corner or edge | Resize it |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-c.png" height="22" alt="C"> | Copy the box |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-v.png" height="22" alt="V"> | Paste it under the pointer |
| <img src="images/key-del.png" height="22" alt="Del"> or <img src="images/key-backspace.png" height="22" alt="Backspace"> | Delete it |

---

## Saving

The **SAVE** pane has a few extras. All of them are optional.

| Control | What it does |
|---|---|
| **Texture Name Override** | The texture's real name, if it's different from the set's |
| **Material Name** | The material this set belongs to |
| **Tags** | Words that help you find the set, such as `metal` or `damage` |
| **Description** | A note you see when you hover over the set |

Then press one of the 2 buttons at the bottom.

| Button | What it does |
|---|---|
| **CREATE SET DATA**, or **SAVE SET** on a set you've opened | Saves the names and settings, without making new pictures |
| **CREATE SET + RENDER ICONS** | Saves it and makes the pictures you see in the library |

For a new set, use **CREATE SET + RENDER ICONS**.

> **Changed any lines, boxes or letters on a set you've opened?** Press
> **CREATE SET + RENDER ICONS**. **SAVE SET** doesn't save those changes.

---

## After it's saved

Your set is on the **Set Manager** tab, under its category and style. Click one to select it, or hold
<img src="images/key-shift.png" height="22" alt="Shift"> or <img src="images/key-ctrl.png" height="22" alt="Ctrl"> to select more.

| Action | What it does |
|---|---|
| **Edit** | Opens it in the Set Creator again |
| **Rename** | Gives it a new name |
| **Organise** | Moves it to another category or style |
| **Export** | Saves it as a `.crate` file you can share |
| **Import…** | Adds sets somebody has sent you |
| **Delete** | Removes the set. You can't undo this. |

---

## When something goes wrong

| What you see | What to do |
|---|---|
| **Before this can be saved** | The message lists what's missing. A trim sheet needs at least one line, and a decal set needs at least one box. |
| A set can't be deleted, moved or renamed | It's open in the Set Creator. Close it first. |
| **A save is still in progress** | Wait for it to finish. |
| Text decals show the wrong letters | A box is missing, or there's one too many. Open the set, fix it, then press **CREATE SET + RENDER ICONS**. |
| Text decals are spaced badly | Choose the right **FONT** in the **SAVE** pane, then save the set again. |
