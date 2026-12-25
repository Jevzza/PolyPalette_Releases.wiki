# The Hotspot Tool

**On this page**

1. [What hotspotting is](#what-hotspotting-is)
2. [Where the controls are](#where-the-controls-are)
3. [Running it](#running-it)
4. [Hotkeys](#hotkeys)
5. [What you see while it runs](#what-you-see-while-it-runs)
6. [The settings](#the-settings)
7. [Steering the result](#steering-the-result)
8. [Linked sets](#linked-sets)
9. [Live Hotspot](#live-hotspot)
10. [The hotspot islands](#the-hotspot-islands)
11. [When it doesn't come out right](#when-it-doesnt-come-out-right)

---

## What hotspotting is

Hotspotting is the automatic version of picking a trim. One press gives every part of your
selection whichever area of the sheet suits it best, so a whole model can land on a dozen
different trims at once.

It uses the same sets as hand-picking.

![A plain workbench, then the same workbench after one press](images/hotspot-tool-before-after.png)

---

## Where the controls are

All on the **Trim Sheets** tab.

- Settings are in **HOTSPOT TOOLS**. It starts folded, so click the heading to open it.
- The button is **RUN HOTSPOT**, in **SET**.
- The set is the one in **LIBRARY**. Click a Palette swatch and **LIBRARY** changes to that set.
- With two or more swatches on, **RUN HOTSPOT** goes away. Each set's box has its own **HOTSPOT**
  button instead.

![The Hotspot Tools section](images/hotspot-tool-settings.png)

<sub>Your values may differ from this picture.</sub>

---

## Running it

1. Pick your set in **LIBRARY**, or click its swatch in the Palette.
2. In 3ds Max or Blender, select what you want mapped. See the table below.
3. Change the settings in **HOTSPOT TOOLS** if you want to.
4. Press **RUN HOTSPOT**. To set the material too, see [Hotkeys](#hotkeys).

A **PROCESSING** card appears while it works. **CANCEL** stops it and leaves your UVs as they were.
With several objects, the ones already finished keep their new UVs.

| Select this | To map this |
|---|---|
| Faces, in face mode | Those faces |
| Edges, in edge mode | The rows of faces those edges cross. On a closed ring, the seam goes along your edges. |
| An object | The whole object |
| Several objects | All of them, one after another |

<table><tr><td>

<img src="images/only-3ds-max-bar.png" width="860" alt="3ds Max only">

Your object must be an Editable Poly. If it isn't, right-click its base object in the modifier stack
and convert it. The modifiers above it stay.

</td></tr></table>

---

## Hotkeys

| Keys | What it does |
|---|---|
| <img src="images/key-click.png" height="22" alt="Click"> **RUN HOTSPOT** | Fit the selected faces and leave the material as it is. [Linked sets](#linked-sets) are the exception. |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-click.png" height="22" alt="Click"> | Also use the **Primary** material |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> | Also use the **Secondary** material |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> | Also use the **Tertiary** material |
| <img src="images/key-hold.png" height="22" alt="Hold"> <img src="images/key-alt.png" height="22" alt="Alt"> + <img src="images/key-click.png" height="22" alt="Click"> an island | Fit the faces to that single area |
| <img src="images/key-hold.png" height="22" alt="Hold"> <img src="images/key-alt.png" height="22" alt="Alt"> + <img src="images/key-right-click.png" height="22" alt="Right-click"> an island | Flatten each connected piece and stretch it over that area |

If the object has no material and **UV CH** is 0, a plain <img src="images/key-click.png" height="22" alt="Click"> gives it the **Primary** one.

---

## What you see while it runs

Progress bars are boring, so PolyPalette shows its progress on your model instead.

- **A run that should take a second or more.** A frame grows around your selection, with an **ETA**
  countdown and a **FACES** counter. The faces assemble as they're laid out.
- **A shorter run.** You only see the faces assemble.
- **When it's done.** Symbols sweep over what changed.

If the object is small on screen, the numbers hide until you zoom in. With more than 100,000 faces,
nothing shows in the viewport.

![A hotspot running on a workbench](images/hotspot-tool-running.gif)

With several objects selected, one frame goes around all of them.

To turn these off, go to **Options** and open **AR Mode**.

| Switch | What it shows |
|---|---|
| **Processing flourish (Hotspot / Trim)** | The frame, the numbers and the faces assembling |
| **Apply feedback shimmer** | The sweep when it's done |
| **AR Mode (viewport effects)** | Turns off every viewport effect at once |

---

## The settings

| Control | Default | Range | What it does |
|---|---|---|---|
| **RES** | 4096 | 128-8192 | The texture's resolution. Match it to the sheet you're using. |
| **TXL** | 1024 | 256-16384 | How much texture detail you want on the surface. Raise it for a sharper look on small props. Lower it to make the texture look larger. |
| **ANG** | 30° | 0-180 | How sharp an edge must be to break one patch into two. Lower it when a curved surface comes out as one stretched piece. Raise it to keep a large flat panel in one. |
| **SQSH** | 50% | 0-100 | How much stretch is OK to make a patch fit. Lower it to keep the texture closer to its real proportions. |
| **INSET** | From the set | 0-256 | Padding in pixels around each patch. Raise it if you see color creeping in from the next trim. |
| **UV SPLIT** | 50% | 0-100 | How readily a patch is cut into equal sections when it can't get the detail you asked for in **TXL**. 0 never cuts. 100 cuts whenever it would fall short. |
| **MODE** | **TARGET TEXEL** | | **TARGET TEXEL** sizes every patch to hit **TXL**. **LARGEST FACE** gives the whole selection one shared detail level instead. |
| **UV CH** | 0 | 0-7 | The UV channel to work in. 0 is map channel 1 in 3ds Max and the first UV map in Blender. A missing channel is added for you. |
| **LINKED SETS** | On | | Also uses the set linked to this one. See [Linked sets](#linked-sets). |
| **RANDOM** | On | | Spreads patches across areas that suit them equally well, to break up repetition. Turn it off to stop the variation. |
| **FLIP** | On | | Mirrors some patches for more variety. Grayed out while **RANDOM** is off. |
| **LIVE HOTSPOT** | Off | | Hotspots faces as you model. See [Live Hotspot](#live-hotspot). |
| **RESPECT MATERIAL IDS** | On | | Never puts faces with different material IDs in one patch. |
| **TEXTURE DIRECTION** | **NONE** | | Points the texture along a world axis. With a set that points down in the Set Creator, pick **-Z** here to run its drips and dirt down the model. |

- **LARGEST FACE** grays out **RES**, **TXL** and **UV SPLIT**.
- **INSET** changes to the set's own **Inset Default** each time you load a set. It's 0 if the set has
  none. You can change it here, but only until you load the next set.
- **ANG** and **UV SPLIT** are separate from **ANGLE** and **UV SPLIT** in **TRIM SETTINGS**, which are
  for trims you pick by hand.
- **UV CH** and **RESPECT MATERIAL IDS** are the same settings as in **TRIM SETTINGS**. Changing one
  changes both.
- **TEXTURE DIRECTION** also works on trims you pick by hand.

**ANG** on a round tub. At 60 the side is one piece with a single seam. At 5 it's split into
many pieces.

![A round wooden tub with ANG at 60, then at 5](images/hotspot-tool-ang.png)

**TEXTURE DIRECTION** on a metal cabinet. On **+X** the streaks run across. On **-Z** they run down.

![A metal cabinet with the streaks running across, then down](images/hotspot-tool-texture-direction.png)

**RANDOM** on a fence. With it on, the planks don't all look the same.

![A fence with RANDOM off, then on](images/hotspot-tool-random.png)

---

## Steering the result

| To do this | Change this |
|---|---|
| Change what counts as one patch | **ANG** |
| Change what size of trim it reaches for | **TXL**, or **RES** to match your sheet |
| Let more of the sheet qualify | Raise **SQSH** |
| Keep long patches sharp | Raise **UV SPLIT** |
| Give the whole selection one shared detail level | **MODE**, then **LARGEST FACE** |
| Stop the same trim repeating everywhere | Leave **RANDOM** on |
| Make dirt and drips run down the model | **TEXTURE DIRECTION** |
| Change it more than any setting can | The set itself. The tool can only use the areas you marked on the sheet. |

---

## Linked sets

Link two sets in the **Set Manager**, such as a hotspot sheet and its trim sheet, and one run can use
both. Each patch goes to whichever set suits it better.

If you hold a key to set the material, each face gets the material of the set it landed on. With no key
held, only faces that already wear one of the two sets' materials change, to match the set they landed
on.

Turn **LINKED SETS** off to use only the set you've loaded. If your set isn't linked, the switch
changes nothing.

![A crate with LINKED SETS off, then on](images/hotspot-tool-linked-sets.png)

---

## Live Hotspot

Switch on **LIVE HOTSPOT** and the faces you change are hotspotted as you model.

![A post being extruded, with the new faces hotspotted by themselves](images/hotspot-tool-live.gif)

- Nothing happens when you switch it on. Only faces you change after that are hotspotted.
- It leaves decals alone, and faces that don't wear the loaded set's material.
- If you load another set or change a setting, switch **LIVE HOTSPOT** off and on again to use it.
  **UV CH**, **RESPECT MATERIAL IDS** and **TEXTURE DIRECTION** apply right away.
- What it does isn't added to the undo history.
- It stays on between sessions until you switch it off.

A **Live Hotspot Is On** card reminds you that it can have unexpected results. It closes by itself.

---

## The hotspot islands

<img src="images/key-hold.png" height="22" alt="Hold"> <img src="images/key-alt.png" height="22" alt="Alt"> with the pointer over PolyPalette and every trim is cut into its islands, the areas it's
split into on the sheet. Keep <img src="images/key-alt.png" height="22" alt="Alt"> held and <img src="images/key-click.png" height="22" alt="Click"> one to fit your selection to that single area. Let
go of <img src="images/key-alt.png" height="22" alt="Alt"> and the whole trims come back.

<img src="images/key-alt.png" height="22" alt="Alt"> works even straight after working in 3ds Max or Blender, without clicking PolyPalette first.

To keep the islands showing, use the **TRIMS** / **HOTSPOT** switch in **SET**. <img src="images/key-alt.png" height="22" alt="Alt"> then shows the
whole trims instead. A set with more islands than trims starts on **HOTSPOT**.

![The same sheet as whole trims, and as hotspot islands](images/hotspot-tool-islands.png)

---

## When it doesn't come out right

| What you see | What to do |
|---|---|
| Nothing happens when you press **RUN HOTSPOT** | The **SET** dropdown is empty, or the set's file has gone. Pick a set in **LIBRARY**. |
| **Select a poly object first.** | Select a mesh in 3ds Max or Blender. |
| **No active set - load a trim set first.** | The set has no trims marked on it. Open it in the Set Creator and mark them. |
| **No valid face groups** | Every selected face is too small to measure. Check for faces with no area. |
| It finishes, but some faces keep their old UVs | Nothing on the sheet suited them. See the fixes below. |

If a **Hotspot failed** card opens and you can't fix it, press **Copy** and send it to us. See
[Buying, Help and Feedback](Buying-Help-and-Feedback).

### Fixes

- **Nothing matches at all.** Check your object is a real-world size. Then raise **SQSH**, or change
  **TXL** to something the sheet can give you.
- **Everything lands on the same trim.** Check **RANDOM** is on. If it already is, the sheet
  may only have one area that suits.
- **Stretched on a curved surface.** Lower **ANG** so the curve breaks into several patches.
- **Stretched on a long flat run.** Lower **SQSH** so it picks something with better proportions.
- **A long band came out blurry.** Raise **UV SPLIT** so it's cut into shorter sections.
- **Neighboring trims bleed into each other.** Raise **INSET**.
- **The texture runs the wrong way.** Set **TEXTURE DIRECTION**.
