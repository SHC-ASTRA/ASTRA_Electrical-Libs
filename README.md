# ASTRA Electrical Libraries

Shared KiCad symbols, footprints and 3D models for ASTRA boards. Clone this repository once and register the two libraries globally to use them in any KiCad project.

**Use KiCad 10 for this guide.** ASTRA uses an unpacked symbol library. KiCad 10 introduced support for loading a folder of `.kicad_sym` files as one library.

[Setup](#setup) · [Verify the installation](#verify-the-installation) · [Get updates](#get-updates) · [Contribute a part](#contribute-a-part) · [Troubleshooting](#troubleshooting)

## Quick reference

| Setting | Exact name | Value or library path |
| --- | --- | --- |
| Path variable | `ASTRA_LIBS` | Your local `ASTRA_Electrical-Libs` folder |
| Symbol nickname | `ASTRA_Global_Symbols` | `${ASTRA_LIBS}/ASTRA_Global_Symbols.kicad_symdir` |
| Footprint nickname | `ASTRA_Global_Footprints` | `${ASTRA_LIBS}/ASTRA_Global_Footprints` |
| 3D model folder | Referenced from each footprint | `${ASTRA_LIBS}/ASTRA_Global_3D_Models/` |

Keep the two nicknames exactly as shown. KiCad uses them to find the parts referenced by other team members’ designs. The location of your clone can differ from theirs.

## Setup

### 1. Clone this repository

Install [KiCad](https://www.kicad.org/download/) and sign in to [GitHub Desktop](https://desktop.github.com/). If you already have a local clone, open it and skip to step 2.

1. On this repository’s GitHub page, choose **Code → HTTPS** and copy the URL.
2. In GitHub Desktop, choose **File → Clone repository…** or press **Ctrl+Shift+O** on Windows.

![GitHub Desktop File menu with Clone repository selected](docs/images/clone.webp)

3. Open the **URL** tab, paste the copied URL and choose a permanent **Local Path**. Click **Clone**.
4. With **ASTRA_Electrical-Libs** selected, click **Show in Explorer** on Windows or **Show in Finder** on macOS. Copy the full path of the folder that opens.

<details>
<summary>Prefer the command line?</summary>

Copy the HTTPS URL from **Code**. Replace `REPOSITORY_URL` below with the copied URL and run these commands from the folder where you keep your repositories.

```sh
git clone REPOSITORY_URL ASTRA_Electrical-Libs
cd ASTRA_Electrical-Libs
git rev-parse --show-toplevel
```

The last command prints the full path to your clone.

</details>

**Check the folder.** The repository root contains `ASTRA_Global_Symbols.kicad_symdir`, `ASTRA_Global_Footprints` and `ASTRA_Global_3D_Models` side by side. Use their parent folder for the next step.

### 2. Set ASTRA_LIBS

1. Open KiCad and choose **Preferences → Configure Paths**.
2. Click **+** to add a row.
3. In **Name**, enter `ASTRA_LIBS`. Use plain text here, without a dollar sign or braces.
4. In **Path**, browse to the repository root from step 1 or paste the full folder path you copied. Use your own local path even if it differs from the screenshot.
5. Click **OK**. Leave the built-in KiCad variables unchanged.

![Configure Paths with ASTRA_LIBS pointing to the root of the local clone](docs/images/configure-paths.png)

**Check your path.** It should end at the folder containing with all the libraries. If you select the 3D model folder itself, KiCad will look for that folder twice when opening a model.

KiCad substitutes your local path wherever it sees `${ASTRA_LIBS}`. Use the braces and dollar sign when referencing the variable in a library path or a footprint.

### 3. Add the symbol library

Open the **Schematic Editor** in a KiCad project. If this is your first launch, initialize the default library table when prompted.

1. Choose **Preferences → Manage Symbol Libraries**.
2. Select **Global Libraries**.
3. At the bottom left, click the arrow beside the folder icon. Choose **KiCad (folder with .kicad_sym files)**, the second KiCad option.

![Symbol library menu highlighting the folder option directly below the single-file option](docs/images/symbol-menu.png)

4. Select the entire **ASTRA_Global_Symbols.kicad_symdir** folder. The files inside it belong to the same library.
5. Make sure **Enable** and **Show** are checked.
6. Double-click **Library Path** and enter the following path if KiCad filled in an absolute path.

```text
${ASTRA_LIBS}/ASTRA_Global_Symbols.kicad_symdir
```

Compare the highlighted **ASTRA_Global_Symbols** row with yours, then click **OK**. You can ignore the separate `Global_Symbols` row in this example.

![KiCad global symbol table with ASTRA_Global_Symbols enabled and its path starting with ASTRA_LIBS](docs/images/symbol-libraries.png)

### 4. Add the footprint library

1. Open the **PCB Editor** and choose **Preferences → Manage Footprint Libraries**.
2. Select **Global Libraries**.
3. Click the arrow beside the folder icon and choose **KiCad (folder with \*.kicad_mod files)**.

![Footprint library menu showing the KiCad folder option at the top](docs/images/footprint-menu.png)

4. Select **ASTRA_Global_Footprints**. This folder contains the individual `.kicad_mod` files. Keep the folder name exactly as it appears in the repository.
5. Make sure **Enable** and **Show** are checked.
6. Double-click **Library Path** and enter the following path if KiCad filled in an absolute path.

```text
${ASTRA_LIBS}/ASTRA_Global_Footprints
```

Compare the highlighted **ASTRA_Global_Footprints** row with yours, then click **OK**. You can ignore the separate `Global_Footprints` row in this example.

![KiCad global footprint table with ASTRA_Global_Footprints enabled and its path starting with ASTRA_LIBS](docs/images/footprint-libraries.png)

## Verify the installation

Use the **ESP32-S2_ASTRA** breakout to check all three links. Create a new KiCad project outside the library clone. A fresh placement checks whether KiCad can actually find the library files.

### Place the symbol

1. Open the Schematic Editor, press **A** and search for `ESP32-S2_ASTRA`. Choose the result under `ASTRA_Global_Symbols` and click to place it. Press **Esc**.
2. Hover over the symbol and press **E** or double-click it. Under **General**, check the **Footprint** field against the value below.

```text
ASTRA_Global_Footprints:ESP32-S2_ASTRA
```

![ESP32-S2_ASTRA symbol properties showing the ASTRA footprint assignment and library link](docs/images/symbol-properties.webp)

If the field is blank, first check the **Library link** at the bottom of the dialog. It should read `ASTRA_Global_Symbols:ESP32-S2_ASTRA`. If the link matches but the assignment is missing, check for [library updates](#get-updates).

### Transfer the footprint to the PCB

1. Close the properties dialog. Save the schematic.
2. Open the PCB Editor and press **F8**. Review the proposed changes, click **Update PCB**, then **Close**. Click on the canvas to place the breakout and press **Esc**.
3. Hover over the footprint, press **E** and open **3D Models**. Check that **Show** is enabled and the preview displays the breakout.

### Check the STEP model

Each footprint stores its own 3D model path. There is no third library table to register. For the ESP32 breakout, the model row should read exactly as follows.

```text
${ASTRA_LIBS}/ASTRA_Global_3D_Models/ESP32-S2_ASTRA.step
```

![Footprint Properties showing the ESP32-S2_ASTRA STEP path, enabled Show box and aligned model preview](docs/images/model-path.webp)

KiCad replaces `${ASTRA_LIBS}` with the folder you configured earlier. If the preview is blank, check whether `ESP32-S2_ASTRA.step` exists in your clone’s `ASTRA_Global_3D_Models` folder before changing any offsets.

### Inspect the board in 3D

Close the dialog. Draw a closed rectangle around the footprint on **Edge.Cuts**, save and press **Alt+3**. 

![Test board in KiCad’s 3D Viewer with the ESP breakout on the left, buck breakout in the middle and CAN connector on the right](docs/images/test-board.webp)

The example board also shows our buck breakout and our CAN connector. You only need the ESP breakout for this test.

## Get updates

Save your work and close any KiCad editors using the library.

1. In GitHub Desktop, select **ASTRA_Electrical-Libs** under **Current repository**. Check **Changes** and preserve any local edits before switching branches.
2. Select **main** under **Current branch** and click **Fetch origin** to check for updates.
3. If **Pull origin** appears, click it to download and apply the changes. Reopen KiCad.

![GitHub Desktop showing ASTRA_Electrical-Libs on main with Fetch origin and no local changes](docs/images/fetch-origin.webp)

**No local changes** means you have no uncommitted edits. Click **Fetch origin** to check whether the team has published anything new.

From a terminal inside the library clone, use `git status` to check your branch and local changes. If the branch is correct and the working tree is clean, run `git pull --ff-only`.

**Existing designs keep copies of placed symbols and footprints.** Commit or back up the design before adopting library changes. Limit updates to the affected references and review any local changes that could be overwritten.

| What changed? | What to do in the design |
| --- | --- |
| A new part was added to an existing library | Place it from the chooser. No setup changes are needed. |
| A placed symbol was revised | In the Schematic Editor, use **Tools → Update Symbols from Library**. Check pin connections and fields. |
| The schematic now assigns a different footprint | Use **Tools → Update PCB from Schematic** and review the footprint replacement option. |
| A footprint’s pads or stored model path changed | In the PCB Editor, use **Tools → Update Footprints from Library**. Review the update options and inspect the resulting pads and 3D model. |
| An external STEP file changed at the same path | Reopen the 3D Viewer. Restart KiCad if the old geometry persists. |

After electrical or layout changes, inspect the affected nets, refill zones and run the relevant electrical and design rule checks.

## Contribute a part

> [!IMPORTANT]
> **Only electrical leads or approved members may add parts to this library.**

The following workflow keeps shared parts portable and makes changes easier to review.

1. **Start a branch.** Update the library clone, then use **Current Branch → New Branch** in GitHub Desktop. Choose a descriptive name such as `add/regulator-module`.
2. **Add the model.** Check that the file can be redistributed. Put the STEP file under `ASTRA_Global_3D_Models` and record its source.
3. **Save the library footprint.** In the Footprint Editor, create or edit the part in `ASTRA_Global_Footprints`. Check pad numbering, pitch, drills, courtyard and pin 1 against the manufacturer’s drawing.
4. **Link the model.** Open **Footprint Properties → 3D Models**. Browse to the file and replace any personal path with a path starting with `${ASTRA_LIBS}/ASTRA_Global_3D_Models/` followed by the exact filename, including any subfolders. Check the alignment from above and from the side. Save and reopen the library footprint to verify the stored path.
5. **Link the symbol.** In the Symbol Editor, save the part in `ASTRA_Global_Symbols`. In **Symbol Properties**, use the **Footprint** field to select the library footprint. Verify every symbol pin against its corresponding pad and the datasheet.
6. **Test a fresh placement.** Follow [Verify the installation](#verify-the-installation). A correct 3D preview cannot confirm the electrical pinout.
7. **Review and submit.** Check the changed files in GitHub Desktop. Include the new model, footprint and symbol as applicable. Exclude lock files, test projects and backups. Commit, publish the branch and open a pull request with the datasheet, model source and a 3D preview. Flag any changes to existing pad numbers or part names.

## Troubleshooting

| Symptom | First thing to check |
| --- | --- |
| The symbol menu only offers a single KiCad file | Check **Help → About KiCad**. The folder option requires KiCad 10 or later. |
| KiCad keeps opening the symbol folder | Use the arrow beside the folder icon and select the **folder with .kicad_sym files** option. |
| An ASTRA library is missing from a chooser | Check the **Global Libraries** tab, enabled row, exact nickname and path. For symbols, check **Show** too. |
| A symbol appears but its footprint cannot be found | Match the text before the colon to the footprint nickname. Match the part after the colon to the `.kicad_mod` filename without its extension. |
| Pads appear but the model is missing | Open **3D Models** and check **Show**. Substitute your local root for `${ASTRA_LIBS}` by hand and see whether the resulting file exists. |
| The part works only on its author’s computer | Look for a drive letter or home directory in the saved footprint’s model path. Correct it in the library and update the placed copy. |
| The clone moved | Change **Preferences → Configure Paths → ASTRA_LIBS**. Update any library table rows that still use full local paths. |
| Only one project fails | Check the project-specific library tables for another entry using the same nickname. |

If you need help, share your KiCad version, affected part name, first failed verification step and the exact error message. Include a screenshot of the relevant row with personal paths hidden.

## References

- [KiCad 10 path variables](https://docs.kicad.org/10.0/en/kicad/kicad.html)
- [KiCad 10 Schematic Editor and unpacked symbol libraries](https://docs.kicad.org/10.0/en/eeschema/eeschema.html)
- [KiCad 10 PCB Editor and footprint libraries](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html)
- [Cloning a repository with GitHub Desktop](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop)
