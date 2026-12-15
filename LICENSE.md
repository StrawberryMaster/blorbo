# Licensing & credits
**blorbo** brings together original code, original Archive of Our Own (AO3) site skins, bundled AO3 reference stylesheets, and refactored community themes. Because different files have different authors and terms, one single license does not cover the entire repository, so here is how licensing breaks down across the project.

## 1. Original blorbo code, docs, and original skins
Unless a file says otherwise, all original code, documentation, and original CSS skins created for blorbo (including `index.html`, the custom preview bar and scripts in `preview.html`, `README.md`, `ACCESSIBILITY.md`, and original themes under `skins/`) are copyright © 2026 StrawberryMaster and licensed under the **MIT License** (included at the bottom of this file).

## 2. Archive of Our Own/OTW files (`assets/ao3/`, `preview.html`, and OTW-derived skins)
The core AO3 stylesheets in `assets/ao3/` and the AO3 interface markup bundled with the sample work in `preview.html` come from [otwarchive](https://github.com/otwcode/otwarchive) by the Organization for Transformative Works (OTW), and are licensed under the **[GNU General Public License v2.0 or later (GPL-2.0-or-later)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)**. `preview.html` is a mixed file, as the custom preview bar and its scripts are original blorbo code under the MIT License, while the bundled AO3 page structure and base stylesheets remain under GPL-2.0-or-later. The sample fanfiction text displayed in the preview is a separate third-party work by its credited author and is not covered by blorbo's MIT License.

Any skins in `skins/` derived from OTW's own AO3 skins (for example, `skins/seventeen.css`) remain under **GPL-2.0-or-later**.

## 3. Adapted community skins and workskin conversions (`skins/*.css`)
Several themes in `skins/` were converted from AO3 workskins or adapted from existing community skins. Original author credits, along with upstream license notes where known, appear in the header comments of adapted `.css` files.

- Upstream CSS and original design choices remain the property of their respective creators under their original terms.
- Accessibility refactors, contrast fixes, and layout patches added for blorbo are contributed under the **MIT License**, subject to the upstream author's terms (or **GPL-2.0-or-later** where required by the upstream skin).

If you created a skin or workskin adapted here and want your credit updated, a specific license noted, or your theme removed, please [open an issue on GitHub](https://github.com/StrawberryMaster/blorbo/issues) and we'll take care of it.

## 4. External assets and third-party names
- **External images:** Some skins reference background images or textures hosted at external URLs. Those files aren't hosted in this repository and aren't covered by blorbo's license.
- **Names and themes:** References to shows, albums, websites, or operating systems in skin names and palettes are descriptive or transformative and don't imply affiliation or endorsement.

## Using skins on AO3
You are always welcome to copy any CSS file from `skins/` into your personal AO3 Skins dashboard for reading and browsing AO3! If you redistribute, fork, or publish modified versions of a skin elsewhere, check the file's header comments and keep any upstream credits and license terms intact.

---

## MIT License (for original blorbo files)
Copyright (c) 2026 StrawberryMaster

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
