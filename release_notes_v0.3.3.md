## Skies of Arcadia Legends — HD Texture Pack (v0.3.3)

**Curator & Maintainer:** Shoopkid  
**Originally by:** Bighead & frozenwings  
**Special Thanks:** Huge thank you to **@ogdanimal** for identifying and compiling the full 5,078-entry GameCube paletted 2-hash mapping list and catching the `?` font glyph filename!

---

### Why v0.3.3 Is the New Definitive Version

**v0.3.3 is the largest visual coverage jump since v0.3.0**, unlocking **3,053 previously upscaled HD textures** that Dolphin had been silently ignoring in all earlier releases (`v0.3.0`–`v0.3.2`) — while also stripping out thousands of dead duplicate files, hardening alpha transparency across cutscenes, and rebuilding all **10 modular BC7 DDS packages** from a clean, verified tree.

#### What Happened & Why This Matters
Dolphin's custom texture loader requires **two hashes** (texture data hash + palette/TLUT hash) to match GameCube paletted textures (`_8` CI4 and `_9` CI8):
`tex1_<W>x<H>[_m]_<tex_hash>_<tlut_hash>_<fmt>.dds`

Legacy ISO texture dumps exported 5,078 of these paletted textures with only a single hash. Because Dolphin could never match a single-hash filename for CI4/CI8 textures, it silently fell back to the blurry 1× GameCube originals across characters, towns, dungeons, ships, battle effects, and cutscenes — even though the 4× HD artwork was already sitting in the pack.

In **v0.3.3**, every single one of those **5,078** mappings has been audited, deduplicated, alpha-verified, and converted to Dolphin's exact two-hash format.

---

### Full Changelog — v0.3.3

#### 1. 3,053 Newly Unlocked HD Textures (Full 2-Hash Cleanup)
* **3,053** previously ignored paletted HD textures (`_8` / `_9`) are now properly named and actively loading in Dolphin across **Characters, Towns, Dungeons, Ships, Overworld, Battle Arenas, and Cutscenes**.
* **1,549** targets that already had valid two-hash files in the pack were preserved untouched, and their dead single-hash duplicates were purged — reducing archive bloat and Dolphin prefetch memory overhead.
* **All multi-source collisions deduplicated:** Where multiple legacy 1-hash files mapped to the same Dolphin 2-hash target, the cleanest intact-alpha copy was promoted and redundant duplicates removed.

#### 2. Strict Alpha & Shadow Regression Protection
* **40 known broken solid-black shadows** removed in `v0.3.2` were explicitly blocklisted during the rename pass so none of them can return.
* **27 problematic textures quarantined** after automated pixel-by-pixel comparison against the `1×` GameCube originals:
  * **13** textures with wiped or severely blown-out alpha (including a solid-white Title Splash cloud in `299a02` and cutscene effects in `208a`, `222a`, `236a`, `237a`, `243a`, `243ag14a`, `243ag14c`, `247ah26_03`, and `250aj09`) were held back so Dolphin renders the clean game originals instead of opaque squares.
  * **14** completely blank (`alpha = 0` everywhere) placeholders were removed.

#### 3. Battle Arena & UI Fixes
* **Battle Arenas (`06`):** Removed the `s041` Delphinus Dark Rift Deck sky texture (`tex1_64x64_m_5258b0deb6cd631e_14.dds`) so Dolphin renders the clean original Dark Rift sky.
* **UI & Fonts (`07`):** Fixed the `?` font glyph filename (`tex1_24x24_40710d2632c57a45_0(1).dds` → `tex1_24x24_40710d2632c57a45_0.dds`) in both `07\Font\` and `07\Font DDS.zip`.

#### 4. Full Pack Verification & Clean Rebuild
* Verified **100% unique-stem parity** (`28,964` unique textures across `29,370` `.dds` files) between the master 4× PNG library and the BC7 DDS release pack.
* Verified valid `DDS ` headers and non-zero file sizes across all `29,370` `.dds` files (`0` corrupt or zero-byte files).
* Pruned empty directories across the release tree and rebuilt all **10 modular packages** (`8.63 GB` total — smaller and cleaner than `v0.3.1` despite unlocking over 3,000 additional HD textures!).

---

### Complete v0.3.3 Package Set (BC7 DDS)

All 10 packages have been rebuilt for **v0.3.3**. Download all 10 archives below for the complete definitive pack:

| Package | Archive | Size | `.dds` Files |
| :--- | :--- | ---: | ---: |
| **01** Characters & Enemies | `01_SoAL_HD_Characters_and_Enemies_v0.3.3.7z` | 1,349.52 MB | 5,649 |
| **02a** Towns & Ports (Part 1) | `02a_SoAL_HD_Towns_and_Ports_Part1_v0.3.3.7z` | 1,257.54 MB | 2,218 |
| **02b** Towns & Ports (Part 2) | `02b_SoAL_HD_Towns_and_Ports_Part2_v0.3.3.7z` | 1,275.76 MB | 2,048 |
| **03a** Dungeons & Ruins (Part 1) | `03a_SoAL_HD_Dungeons_and_Ruins_Part1_v0.3.3.7z` | 1,124.36 MB | 2,091 |
| **03b** Dungeons & Ruins (Part 2) | `03b_SoAL_HD_Dungeons_and_Ruins_Part2_v0.3.3.7z` | 1,343.91 MB | 2,737 |
| **04** Ships & Ship Battles | `04_SoAL_HD_Ships_and_Ship_Battles_v0.3.3.7z` | 576.26 MB | 2,125 |
| **05** Overworld | `05_SoAL_HD_Overworld_v0.3.3.7z` | 141.54 MB | 871 |
| **06** Battle Arenas & Effects | `06_SoAL_HD_Battle_Arenas_and_Effects_v0.3.3.7z` | 942.31 MB | 7,315 |
| **07** UI, Menus & Fonts | `07_SoAL_HD_UI_Menus_and_Fonts_v0.3.3.7z` | 46.43 MB | 333 |
| **08** Cutscenes & Ending | `08_SoAL_HD_Cutscenes_and_Ending_v0.3.3.7z` | 776.04 MB | 3,983 |

---

### Installation & Upgrading from Older Versions

> **Clean install strongly recommended:** Because v0.3.3 renames over 3,000 files and removes dead single-hash duplicates and broken shadow files, **delete or move your old `Load\Textures\GEA\` folder first** before extracting v0.3.3 so old duplicate files do not linger.

1. Download all 10 `v0.3.3` `.7z` archives above.
2. Extract them directly into your Dolphin Emulator `Load\Textures\` folder (each archive already contains the `GEA\` root folder).
3. In Dolphin: **Graphics → Advanced → Load Custom Textures** (and optionally **Prefetch Custom Textures** if you have 16 GB+ RAM for stutter-free loading).

— **Shoopkid**
