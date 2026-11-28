DARKSTAR ONE SAVE EDITOR — iOS PREVIEW 0.1

WHAT THIS BUILD DOES
- Opens a ZIP exported from MeloNX.
- Finds the EESF v4 autosave file named @A0016001ID_AUTOSAVE.ds2.
- Decompresses the Zstandard payload.
- Detects the credits candidate using the structural marker observed in the supplied save samples.
- Lets you change credits and rebuild the ZIP.
- Keeps all other ZIP entries intact.

IMPORTANT LIMITATIONS
- Credits detection is based on the supplied Switch Edition save samples and is not yet validated across different game versions or every save state.
- Other fields are inventoried but not yet identified or editable. Do not treat unknown binary values as ship stats, mission flags, etc.
- The first run requires an internet connection to load JSZip and the Zstandard WebAssembly module from their CDNs.
- This is a static web app. It should be hosted over HTTPS (for example GitHub Pages) to use WebAssembly reliably in Safari. Opening index.html directly from Files may not work because iOS browsers restrict WebAssembly and module loading from file:// URLs.
- Always keep an untouched copy of the original save archive.

HOW TO RUN
1. Upload index.html to a static HTTPS host such as GitHub Pages.
2. Open the hosted page in Safari on the iPhone.
3. Optionally use Share > Add to Home Screen.
4. Export the MeloNX save folder as a ZIP and import it in the editor.

TECHNICAL FORMAT NOTES FROM THE PROVIDED SAMPLES
- EESF magic at bytes 0–3.
- Version field: little-endian uint32 at byte 4 (observed value 4).
- Uncompressed payload length: little-endian uint32 at byte 8.
- Zstandard frame begins at byte 20.
- Credits candidate is a little-endian uint32 immediately before the final observed 00 46 00 00 marker in the decompressed autosave payload.
- The credits offset differed between the two supplied save states (622597 and 622738), so the editor searches for a structural marker rather than hardcoding one offset.

DEPENDENCIES
- JSZip 3.10.1 via cdnjs (MIT)
- @bokuweb/zstd-wasm 0.0.27 via jsDelivr (MIT wrapper; Zstandard BSD-3-Clause)
