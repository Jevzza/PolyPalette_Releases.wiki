# The Trim Sheet Tool

**On this page**

1. [What it does](#what-it-does)
2. [The page, top to bottom](#the-page-top-to-bottom)
3. [Loading a set](#loading-a-set)
4. [Applying a trim](#applying-a-trim)
5. [Hotkeys](#hotkeys)
6. [What you see while it runs](#what-you-see-while-it-runs)
7. [Trim Settings](#trim-settings)
8. [UV Adjustments](#uv-adjustments)
9. [The Hotspot controls on this page](#the-hotspot-controls-on-this-page)
10. [When something goes wrong](#when-something-goes-wrong)
11. [Tips and common mistakes](#tips-and-common-mistakes)

---

## What it does

A trim sheet is one texture holding a row of reusable strips, such as a panel edge, a pipe or a
molding. The **Trim Sheets** tab puts your selected faces onto whichever strip they should
wear, without opening an unwrap editor.

Everything on this page acts on the object and faces you've selected in 3ds Max or Blender.

![A plain wall, then the same wall after six clicks](images/trim-sheet-tool-before-after.png)

---

## The page, top to bottom

| Section | What's in it |
|---|---|
| **LIBRARY** | Which set is loaded. **CAT**, **STYLE**, **SET** |
| **MATERIAL ASSIGNMENT** | The **P**, **S** and **T** material slots, and a button to look again |
| **TRIM SETTINGS** | How a trim is laid onto your faces |
| **HOTSPOT TOOLS** | See [The Hotspot Tool](Hotspot-Tool) |
| **UV ADJUSTMENTS** | Fixing a result after the fact |
| **SET** | The Palette, the **TRIMS** / **HOTSPOT** switch, **RUN HOTSPOT**, and the trims themselves |

Click any heading to fold that section away. **TRIM SETTINGS** and **HOTSPOT TOOLS** start folded.

![The Trim Sheets tab, with Trim Settings and Hotspot Tools folded](images/trim-sheet-tool-whole-tab.png)

---

## Loading a set

In **LIBRARY**, choose **CAT**, then **STYLE**, then **SET**. The trims appear in **SET** at the
bottom of the page.

Select your object and the **P**, **S** and **T** slots fill with the materials that match the set. An
unmatched slot reads **None**. These are the materials a <img src="images/key-shift.png" height="22" alt="Shift"> or <img src="images/key-ctrl.png" height="22" alt="Ctrl"> click will use.

### ➜ [Full guide: Material Assignment](Material-Assignment)

### The Palette

The swatches in **SET** keep your favorite sets close. An empty one shows a dash.

- <img src="images/key-right-click.png" height="22" alt="Right-click"> a swatch to keep the current **LIBRARY** set in it. This replaces what was there.
- <img src="images/key-click.png" height="22" alt="Click"> a swatch to show its set.
- <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-click.png" height="22" alt="Click"> to show it beside the others, or to take it off again.
- <img src="images/key-drag.png" height="22" alt="Drag"> a swatch onto another to swap them.

**PALETTE** sets how many swatches you see, from 2 to 12. Hidden swatches keep their sets.

With two or more sets showing, each gets its own box with its own **HOTSPOT** button. **GRID VIEW**
puts the sets side by side.

![Two linked sets side by side in the Set section](images/trim-sheet-tool-palette.png)

---

## Applying a trim

1. In 3ds Max or Blender, select the object and the run of faces you want trimmed.
2. <img src="images/key-click.png" height="22" alt="Click"> the trim you want, in **SET** at the bottom of the page.

The faces land on that strip. Each connected run is fitted on its own and tiles along its length.

![A wall being trimmed one strip at a time](images/trim-sheet-tool-applying.gif)

You can also select edges in edge mode. The trim goes on the rows of faces those edges cross. If the
faces form a closed ring, the seam goes along your edges.

### Which faces get the trim

- **Faces selected.** Only those faces.
- **No faces selected.** The whole object, and every face is left selected afterwards.
- **Not in face mode.** The faces you last selected on that object, if there are any.

<table><tr><td>

<img src="images/only-blender-bar.png" width="860" alt="Blender only">

With several meshes in Edit Mode, each one with faces selected gets the trim. The viewport effect
doesn't play for these.

</td></tr></table>

---

## Hotkeys

### Picking a trim

| Keys | What it does |
|---|---|
| <img src="images/key-click.png" height="22" alt="Click"> a trim | Apply it to the selected faces |
| <img src="images/key-right-click.png" height="22" alt="Right-click"> a trim | Flatten each connected piece on its own and fit it to the trim. Use this when a click comes out kinked. |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-click.png" height="22" alt="Click"> | Also use the **Primary** material |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> | Also use the **Secondary** material |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> | Also use the **Tertiary** material |
| <img src="images/key-hold.png" height="22" alt="Hold"> <img src="images/key-alt.png" height="22" alt="Alt"> | Show the hotspot islands instead of whole trims. Click one to use it. |

With no key held, the material stays as it is. If the object has no material and **UV CH** is 0,
it gets the **Primary** one. <img src="images/key-shift.png" height="22" alt="Shift"> and <img src="images/key-ctrl.png" height="22" alt="Ctrl"> also work with <img src="images/key-right-click.png" height="22" alt="Right-click">, with islands and with
**RUN HOTSPOT**.

<img src="images/key-alt.png" height="22" alt="Alt"> works with the pointer anywhere over PolyPalette, even straight after working in 3ds Max or
Blender. You don't need to click PolyPalette first.

Here's the same trim on an arch. A click follows the curve. A right-click lays it flat.

![An arch after a click, and after a right-click](images/trim-sheet-tool-left-right-click.png)

### UV Adjustments

| Keys | What it does |
|---|---|
| <img src="images/key-shift.png" height="22" alt="Shift"> | Work in the other direction, on the buttons, **TRANSLATE** and **SCALE** |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> or <img src="images/key-right-click.png" height="22" alt="Right-click"> | Do the reverse, on the fraction and **×** buttons |
| <img src="images/key-shift.png" height="22" alt="Shift"> or <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> **Rotate** | Turn the other way |
| <img src="images/key-alt.png" height="22" alt="Alt"> + <img src="images/key-drag.png" height="22" alt="Drag"> | Fine moves, on the pad and the sliders |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-drag.png" height="22" alt="Drag"> | Snap, on the pad and the sliders |
| <img src="images/key-double-click.png" height="22" alt="Double-click"> a slider's number | Type an amount, then press <img src="images/key-enter.png" height="22" alt="Enter"> |

---

## What you see while it runs

Progress bars are boring, so PolyPalette shows its progress on your model instead.

- **A run that should take a second or more.** A frame grows around your selection, with an **ETA**
  countdown and a **FACES** counter. The faces assemble as they're laid out.
- **A shorter run.** You only see the faces assemble.
- **When it's done.** Symbols sweep over what changed.

If the object is small on screen, the numbers hide until you zoom in. With more than 100,000 faces,
nothing shows in the viewport.

If a trim takes longer than a second, a **PROCESSING** card opens in PolyPalette too.

To turn these off, go to **Options** and open **AR Mode**.

| Switch | What it shows |
|---|---|
| **Processing flourish (Hotspot / Trim)** | The frame, the numbers and the faces assembling |
| **Apply feedback shimmer** | The sweep when it's done |
| **AR Mode (viewport effects)** | Turns off every viewport effect at once |

---

## Trim Settings

![The Trim Settings section](images/trim-sheet-tool-trim-settings.png)

<sub>Your values may differ from this picture.</sub>

| Control | Default | What it does |
|---|---|---|
| **MAP** | **LONGEST EDGE** | For <img src="images/key-right-click.png" height="22" alt="Right-click"> only. How each piece is lined up. **LONGEST EDGE** follows its longest edge. **AVERAGE NORMAL** follows the way it faces. |
| **ANGLE** | 25° | How sharp a bend must be before **UV SPLIT** splits it. Lower it to split at gentler corners. Grayed out until **UV SPLIT** is on. |
| **SKIP TRI** | On | Leaves triangles as they are when you click a trim. |
| **UV SPLIT** | Off | Splits the UVs at sharp corners, so a bend isn't forced into one piece with the straight run on either side. |
| **RESPECT MATERIAL IDS** | On | Never lays faces with different material IDs out as one piece. |
| **UV CH** | 0 | The UV channel to work in, from 0 to 7. 0 is map channel 1 in 3ds Max and the first UV map in Blender. A missing channel is added for you. |

**RESPECT MATERIAL IDS** and **UV CH** are also in **HOTSPOT TOOLS**. Changing one changes both.
**UV ADJUSTMENTS** uses **UV CH** too.

These are remembered between sessions, except **UV SPLIT**, which always starts off.

---

## UV Adjustments

Select the faces first. Each UV island is moved, turned and scaled on its own.

Buttons with a direction follow the way the set's trims run. Hold <img src="images/key-shift.png" height="22" alt="Shift"> for the other direction.
Hover over a button to see which one it'll use, **U** or **V**.

![The UV Adjustments section, with numbers](images/trim-sheet-tool-uv-adjustments.png)

1. Your selected UVs, on the pad
2. A corner of the frame
3. **Flip**, **Rotate** and **Unitize**
4. Slide by a fraction of the sheet
5. Stretch by an amount
6. The **TRANSLATE**, **SCALE** and **INSET** sliders
7. **RAND** and **OFFSET**

### The pad

The square on the left shows your sheet, with your selected UVs on top.

- <img src="images/key-drag.png" height="22" alt="Drag"> left or right to slide the UVs along.
- <img src="images/key-drag.png" height="22" alt="Drag"> up or down onto another trim to use that trim instead.
- <img src="images/key-drag.png" height="22" alt="Drag"> either end of the shape to scale it.
- <img src="images/key-drag.png" height="22" alt="Drag"> a corner of the frame to pull the edges of the UVs in, or push them out.

### The buttons and sliders

| Control | What it does |
|---|---|
| **Flip**, the first picture button | Mirrors the UVs |
| **Rotate**, the second | Turns them 90° clockwise |
| **Unitize**, the third | Stretches them to fill the sheet once. This changes how large the texture looks. |
| **¼** **½** **⅔** **¾** | Slides them by that much of the sheet. <img src="images/key-ctrl.png" height="22" alt="Ctrl"> or <img src="images/key-right-click.png" height="22" alt="Right-click"> slides them back. |
| **×1.25** **×1.5** **×1.66** **×1.75** | Stretches them by that amount. <img src="images/key-ctrl.png" height="22" alt="Ctrl"> or <img src="images/key-right-click.png" height="22" alt="Right-click"> squeezes them by the same amount. |
| **TRANSLATE** | Slides them as you drag |
| **SCALE** | Scales them as you drag. Take the left, middle or right box to scale from that side. |
| **INSET** | Pulls the edges in as you drag, or pushes them out below zero |
| **RAND** | How far **OFFSET** can move things, as a percent. Starts at 50. |
| **OFFSET** | Slides each island by a random amount, to break up repetition. You get a new amount every press. |

While you hold <img src="images/key-ctrl.png" height="22" alt="Ctrl">, the buttons change to show the reverse, such as **− ¼** or **÷ 1.25**.

---

## The Hotspot controls on this page

**RUN HOTSPOT** fits the selected faces for you, using **HOTSPOT TOOLS**.

The **TRIMS** / **HOTSPOT** switch in **SET** picks what the sheet shows: whole trims, or the hotspot
islands they're cut into. <img src="images/key-hold.png" height="22" alt="Hold"> <img src="images/key-alt.png" height="22" alt="Alt"> over PolyPalette to see the other one. Each set remembers your
choice.

<img src="images/key-click.png" height="22" alt="Click"> an island to run hotspot on just that area. <img src="images/key-right-click.png" height="22" alt="Right-click"> to flatten each connected piece and
stretch it over the island.

![The same sheet as whole trims, and as hotspot islands](images/hotspot-tool-islands.png)

In **HOTSPOT TOOLS**, only **UV CH**, **RESPECT MATERIAL IDS** and **TEXTURE DIRECTION** also change
how a trim is applied.

### ➜ [Full guide: The Hotspot Tool](Hotspot-Tool)

---

## When something goes wrong

| What you see | What to do |
|---|---|
| Nothing happens when you click a trim | Select an object in 3ds Max or Blender first. |
| **Every selected face is a triangle and SKIP TRI is on, so nothing was changed.** | Turn **SKIP TRI** off in **TRIM SETTINGS**. |
| **Nothing in the selection could be laid onto this trim.** | Try different faces, or <img src="images/key-right-click.png" height="22" alt="Right-click"> the trim instead. |
| A trim is dimmed, or **This trim has a cell joined across to the next row** | That trim is part of a larger hotspot island. <img src="images/key-hold.png" height="22" alt="Hold"> <img src="images/key-alt.png" height="22" alt="Alt"> and click its island instead. |
| **Select at least one face.** | **UV ADJUSTMENTS** needs faces selected. |

If an **Apply Trim failed** card opens and you can't fix it, press **Copy** and send it to us. See
[Buying, Help and Feedback](Buying-Help-and-Feedback).

---

## Tips and common mistakes

- **If a click trimmed far more than you meant**, you had no faces selected, so the whole object got
  it.
- **If a click trimmed the wrong faces**, you weren't in face mode, so it used your last face
  selection. Go into face mode and select again.
- **If a <img src="images/key-click.png" height="22" alt="Click"> comes out kinked or twisted**, the selection isn't a clean strip. <img src="images/key-right-click.png" height="22" alt="Right-click"> the
  same trim instead.
- **If some faces didn't change**, they may be triangles. Turn **SKIP TRI** off.
- **If a bend in a long run comes out stretched**, switch **UV SPLIT** on and lower **ANGLE** until
  that corner splits.
- **If the material is wrong**, check the **P**, **S** and **T** slots before you hold <img src="images/key-shift.png" height="22" alt="Shift"> or
  <img src="images/key-ctrl.png" height="22" alt="Ctrl">.
- **Unitize changes how large the texture looks**, so apply the trim again if you want the original
  scale back.
- Applying a trim over hotspotted faces replaces them. Faces you didn't select keep what they had.
