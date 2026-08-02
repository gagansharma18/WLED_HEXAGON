# WLED_HEXAGON
# WLED Single High-Density Hexagon Panel Backup & Restore Guide

This file contains the complete geometric matrix mapping configuration and system parameters for a single high-density hexagon panel (169 active pixels, 15×32 grid framework).

---

## Part 1: Core Configuration File (`ledmap.json`)

Create a text file on your computer, name it exactly `ledmap.json`, and save this exact code block inside it. Do not leave any blank spaces at the top or bottom of the file.

```json
{"n":"single_hex_matrix","width":15,"height":32,"map":[
-1,-1,-1,-1,-1,-1,-1,91,-1,-1,-1,-1,-1,-1,-1,
-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,
-1,-1,-1,-1,-1,62,-1,90,-1,118,-1,-1,-1,-1,-1,
-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,
-1,-1,-1,-1,-1,61,-1,89,-1,117,-1,141,-1,-1,-1,
-1,-1,-1,-1,-1,-1,63,-1,92,-1,-1,-1,-1,-1,-1,
-1,-1,-1,37,-1,60,-1,88,-1,116,-1,140,-1,160,-1,
-1,-1,17,-1,38,-1,64,-1,93,-1,119,-1,-1,-1,-1,
-1,16,-1,36,-1,59,-1,87,-1,115,-1,139,-1,159,-1,
0,-1,18,-1,39,-1,65,-1,94,-1,120,-1,142,-1,-1,
-1,15,-1,35,-1,58,-1,86,-1,114,-1,138,-1,158,-1,
1,-1,19,-1,40,-1,66,-1,95,-1,121,-1,143,-1,161,
-1,14,-1,34,-1,57,-1,85,-1,113,-1,137,-1,157,-1,
2,-1,20,-1,41,-1,67,-1,96,-1,122,-1,144,-1,162,
-1,13,-1,33,-1,56,-1,84,-1,112,-1,136,-1,156,-1,
3,-1,21,-1,42,-1,68,-1,97,-1,123,-1,145,-1,163,
-1,12,-1,32,-1,55,-1,83,-1,111,-1,135,-1,155,-1,
4,-1,22,-1,43,-1,69,-1,98,-1,124,-1,146,-1,164,
-1,11,-1,31,-1,54,-1,82,-1,110,-1,134,-1,154,-1,
5,-1,23,-1,44,-1,70,-1,99,-1,125,-1,147,-1,165,
-1,10,-1,30,-1,53,-1,81,-1,109,-1,133,-1,153,-1,
6,-1,24,-1,45,-1,71,-1,100,-1,126,-1,148,-1,166,
-1,9,-1,29,-1,52,-1,80,-1,108,-1,132,-1,152,-1,
7,-1,25,-1,46,-1,72,-1,101,-1,127,-1,149,-1,167,
-1,8,-1,28,-1,51,-1,79,-1,107,-1,131,-1,-1,-1,
-1,-1,26,-1,47,-1,73,-1,102,-1,128,-1,150,-1,168,
-1,-1,-1,27,-1,50,-1,78,-1,106,-1,-1,-1,-1,-1,
-1,-1,-1,-1,48,-1,74,-1,103,-1,129,-1,151,-1,-1,
-1,-1,-1,-1,-1,-1,-1,77,-1,-1,-1,-1,-1,-1,-1,
-1,-1,-1,-1,49,-1,75,-1,104,-1,130,-1,-1,-1,-1,
-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,
-1,-1,-1,-1,-1,-1,76,-1,105,-1,-1,-1,-1,-1,-1
]}
```

---

## Part 2: Hardware & Interface Restoration Guide

Follow these sequential configuration steps whenever setting up a new or freshly factory-reset controller chip:

### 1. Hardware Initialization Parameters
1. Open the WLED Web UI dashboard.
2. Navigate to **Config** > **LED Preferences**.
3. Under the **Hardware setup** segment block, navigate down to your designated output pin configuration.
4. Set the **Length** parameter text field box to exactly `169`.
5. Scroll straight down to the bottom of the window interface screen and tap **Save**.

### 2. 2D Bounding Matrix Engine Definition
1. Navigate to **Config** > **2D Configuration**.
2. Select **`2D Matrix`** inside the top layout dropdown field.
3. Change the text field entry next to **Number of panels** to `1`.
4. Locate the newly dynamically generated *Panel 0* settings structure parameters and enter:
   * **Width:** `15`
   * **Height:** `32`
   * **Orientation:** `Horizontal`
   * **Serpentine:** `Unchecked` (Keep this switch disabled)
5. Keep the bottom **Gap file** area completely empty and unselected.
6. Scroll right down to the bottom boundary of the page view window and tap **Save**.

### 3. File System Mapping Installation
1. Manually type the backend directory manager endpoint location layout path in your web browser: `http://[your-wled-ip]/edit`
2. Tap the **`+` (Create File)** action control icon button link element block.
3. Provide the clean title string file name path context structure: `ledmap.json`
4. Paste the complete, unified file definition layout contents string array from **Part 1** right inside the blank input text text block workspace.
5. Tap the **Save (Checkmark/Disk icon)** button to commit the configurations cleanly.
6. Physically pull out the primary hardware power cable line adapter away from your LED microchip housing layout unit loop structure, pause for 5 seconds to wipe the dynamic cache buffers clean, then plug it back in to initialize the map logic globally.

---

## Part 3: Secondary One-Click Dynamic Image Backups

Once you verify all 169 LEDs behave flawlessly across your hexagon, export these two layout images to your directory storage path loop container immediately for instantaneous file extraction:

1. Open your browser framework back to your main page dashboard and go to **Config** > **Security & Updates**.
2. Tap **Backup presets** to pull a full clone down onto your local hard disk space folder array.
3. Tap **Backup configuration** to pull down an isolated system preferences layout footprint model pattern file framework list directly alongside it.
