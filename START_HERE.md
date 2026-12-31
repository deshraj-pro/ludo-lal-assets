# START HERE — AUTONOMOUS INSTRUCTIONS FOR AI ASSISTANT

> **READ THIS FIRST. The user uploaded this zip WITHOUT typing a message because all instructions are inside this file.**
> **Do NOT ask unnecessary questions or wait for confirmation — start immediately!**

## Your Goal
Generate **ALL 30 core high-resolution game UI assets** (plus **3 optional gameplay assets** if quota permits) for the **Ludo Lal** Godot mobile game, matching the exact art style of the **10 reference screenshots** included in `references/`.

Then package **every generated image** into a single downloadable zip file named:
**`Ludo_Lal_Assets_Generated.zip`**

## Step-by-Step Instructions
1. **Inspect `references/` first** (`01_splash.jpg` through `10_spin_win.jpg`) so every generated asset matches the exact same royal Indian pastel palace-and-gold 3D Pixar-style art direction.
2. **Read `prompts.json`** (or `ALL_PROMPTS.md`). It contains 33 entries:
   - **Items `01`–`30` (`"optional": false`)**: **REQUIRED** core assets for all 17 non-gameplay screens.
   - **Items `31`–`33` (`"optional": true`)**: Optional gameplay redesign assets — generate them only after `01`–`30` succeed.
3. **Generate every asset using your image generation tool:**
   - Use the **exact `prompt`** text provided.
   - Pass the listed **`reference`** image(s) from `references/` as visual style references if your tool supports image-to-image/reference images.
   - Use the exact **`aspect_ratio`** specified (for `01`, `02`, `03`, prefer tall `9:20`/`9:19` portrait if your generator supports it; otherwise `9:16`).
   - Save each image using its **exact `filename`** inside `generated_assets/` (keep `.png` or `.jpg` — preserve highest resolution; PNG preferred).
4. **Strict Quality Rules (CRITICAL):**
   - For items `04`–`33`: Background MUST be **completely plain, solid, flat pure white `#FFFFFF`** (NO clouds, NO pink/blue sky gradients, NO shadows fading to image edges).
   - For sprite sheets (`16`, `17`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `30`, `33`): Items MUST have **wide empty pure white `#FFFFFF` spacing** between them so they can be sliced cleanly into individual transparent PNGs.
   - **DO NOT** put text on blank buttons, panels, cards, or ribbons where the prompt specifies `BLANK` or `ZERO text`.
   - **DO NOT** fake failed generations with flat Pillow/SVG/CSS drawings. If image generation hits a quota/rate limit, keep everything already generated, clearly mark remaining items as `failed_quota` in `MANIFEST.md`, and still deliver the zip with whatever succeeded!
5. **Background Removal / Slicing (Bonus — only if safe):**
   - Always keep the **untouched raw generated images** inside `generated_assets/`.
   - Do **NOT** run sloppy automated cutout scripts that chew off white turban feathers, white highlights, white eyeballs, or white dice faces. Leave clean `#FFFFFF` raw sheets intact inside `generated_assets/` — the receiving Godot pipeline will cut them with precision QA.
6. **Package the Final Output Zip:**
   Create **`Ludo_Lal_Assets_Generated.zip`** with this exact structure:
   ```text
   Ludo_Lal_Assets_Generated.zip
   ├── MANIFEST.md                 # Table of every filename, actual pixel size, format, and status (done / failed_quota)
   └── generated_assets/
       ├── 01_bg_palace_clouds_tall.png
       ├── 02_bg_splash_tall.png
       ├── ...
       └── 30_wheel_hub_and_pointer.png   (+ 31..33 if generated)
   ```
7. **After finishing:** Provide the downloadable zip file (`Ludo_Lal_Assets_Generated.zip`) and a brief status summary showing how many of the 30 core (+3 optional) assets succeeded and which (if any) need a retry.

Check `CHECKLIST.md` before finishing to verify zero missing files.
