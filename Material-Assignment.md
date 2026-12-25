# Material Assignment

**On this page**

1. [What it does](#what-it-does)
2. [How it finds a material](#how-it-finds-a-material)
3. [Reading the slots](#reading-the-slots)
4. [Hotkeys](#hotkeys)
5. [Naming your versions](#naming-your-versions)
6. [Using your own naming](#using-your-own-naming)
7. [When something goes wrong](#when-something-goes-wrong)

---

## What it does

When you use a trim, a hotspot or a decal, it needs the right material. PolyPalette looks for one
that belongs to your set, so you don't have to pick it by hand.

![Material Assignment, with a material in slot P and another in slot S](images/material-assignment-slots.png)

---

## How it finds a material

Select your object. PolyPalette looks at the materials on your object and in your scene, and tries to
match them to the set you've loaded.

It compares your set's name with the names of your materials. It also looks at the names of the
textures those materials use.

So the best thing you can do is **use the same name for all 3**: the set, the material and the
texture. For example:

| | Name |
|---|---|
| Set | `Concrete_Panels` |
| Material | `Concrete_Panels` |
| Texture | `Concrete_Panels_D` |

---

## Reading the slots

There are 3 slots, for 3 versions of the same material. For example: clean, dirty and painted. If
there's only one version, the other slots can show a different material with a similar name.

| Slot | Name |
|---|---|
| **P** | Primary |
| **S** | Secondary |
| **T** | Tertiary |

The bar under each slot shows how good the match is. Green is a good match, orange is a weaker one,
and red means nothing was found. An empty slot says **None**.

The slots change as you select different objects. If you've just renamed or added a material, press
the round arrow to look again.

If nothing matches, the material isn't changed.

---

## Hotkeys

Hold a key as you click to choose the slot.

### Mesh Decal and Strip Decals

| Keys | What it does |
|---|---|
| <img src="images/key-click.png" height="22" alt="Click"> | Use the **Primary** material |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-click.png" height="22" alt="Click"> | Use the **Secondary** material |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> | Use the **Tertiary** material |

### Trim Sheets and Hotspot

| Keys | What it does |
|---|---|
| <img src="images/key-click.png" height="22" alt="Click"> | Leave the material as it is. If the object has no material, it gets the **Primary** one. |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-click.png" height="22" alt="Click"> | Use the **Primary** material |
| <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> | Use the **Secondary** material |
| <img src="images/key-shift.png" height="22" alt="Shift"> + <img src="images/key-ctrl.png" height="22" alt="Ctrl"> + <img src="images/key-click.png" height="22" alt="Click"> | Use the **Tertiary** material |

---

## Naming your versions

PolyPalette tells versions apart by a short ending on the name. These work right away:

| Primary | Secondary | Tertiary |
|---|---|---|
| `Concrete_a` | `Concrete_b` | `Concrete_c` |
| `Concrete_01` | `Concrete_02` | `Concrete_03` |
| `Concrete_1` | `Concrete_2` | `Concrete_3` |

---

## Using your own naming

If your studio names things differently, go to **Options** and open **MATERIAL MATCHING**. Each row
in **VARIATION PACKS** is one way of naming the 3 versions.

![Material Matching in Options](images/material-assignment-options.png)

| Control | What it does |
|---|---|
| **SUFFIX** / **PREFIX** | Whether your marks go at the end of the name or at the start |
| **IGNORE** | Skips a word at the start or end of the name, such as `M_`. Type it in the first box. |
| The 3 boxes | Your marks for the first, second and third version |
| **ON** / **OFF** | Uses this row, or skips it |
| The up and down arrows | Move the row up or down the list |
| The cross | Deletes the row. The first 4 can't be deleted, so switch them off instead. |
| **ADD PACK** | Adds an empty row for your own naming |
| **RESET DEFAULTS** | Puts the list back to how it came. It asks first. |

For example, if your materials end in `_clean`, `_worn` and `_ruined`, press **ADD PACK**, leave it
on **SUFFIX** and type those 3 endings.

---

## When something goes wrong

| What you see | What to do |
|---|---|
| Every slot says **None** | Check that an object is selected. Then check that your scene has a material with a name close to the set's name. |
| The wrong material is in a slot | Rename the material to match the set, then press the round arrow. |
| Only **P** is filled | Your scene has only one matching material. Add the others, or check their endings. |
| The slots look out of date | Press the round arrow. |
