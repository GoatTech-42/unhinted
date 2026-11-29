# unhinted

turns off truetype font hinting in minecraft. it is a stopgap for older bundled freetype libraries, not a replacement for updating minecraft and its launcher.

## where it is needed

as of nov 28 2026, the current official manifests for every minecraft release from 1.20.5 through 1.21.11 use older freetype libraries without the fix. that is manifest evidence, not a test of every release in that range. the current official manifests for minecraft 26.1, 26.2, and 26.3 use patched freetype 2.15.0, so the mod is not needed there. restart the launcher to download the current libraries. third-party launchers should use the current official minecraft libraries.

## what it changes

unhinted adds freetype's `ft_load_no_hinting` flag to `ft_load_glyph` calls made by minecraft's `truetypeglyphprovider` and `nativeimage` classes. this prevents truetype hinting instructions from running on those calls. with hinting off, some text may look softer; this is an expected effect, not a visual result shown by these tests. the mod does not patch freetype itself or prove that every other freetype bug is fixed.

## tested versions

headless fabric client tests with a truetype resource pack passed on 1.20.5, 1.21.11, 26.1, 26.2, and 26.3. logs confirm client startup, pack reload, and truetype glyph calls on all five; transformed-class output confirms both injections on all five. the rebuilt jar has identical class bytes and was rerun on 1.21.11. the 26.x tests show compatibility only, not a need for the mod.

requires fabric loader 0.15.10 or newer and java 21 or newer. minecraft 26.1, 26.2, and 26.3 require java 25. the fabric metadata marks the mod client-side and does not list fabric api as a dependency. its required injections are configured to stop startup if they do not apply; that failure case was not tested.

## safety

only accept resource packs from sources you trust. you can disable server resource packs in a server's edit screen. keep minecraft and the launcher updated even if you use this mod.

## ai disclosure

this project was written with help from ai.
