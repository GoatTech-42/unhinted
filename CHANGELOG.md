# changelog

## 1.0.1

- adds freetype's `ft_load_no_hinting` flag to `ft_load_glyph` calls made by minecraft's `truetypeglyphprovider` and `nativeimage` classes.
- as of nov 28 2026, the current official manifests for every minecraft release from 1.20.5 through 1.21.11 use older freetype libraries without the fix; this is manifest evidence, not a test of every release in that range; minecraft 26.1, 26.2, and 26.3 use patched freetype 2.15.0, so the mod is not needed on those versions.
- headless fabric client tests with a truetype resource pack passed on 1.20.5, 1.21.11, 26.1, 26.2, and 26.3. logs confirm client startup, pack reload, and truetype glyph calls on all five; transformed-class output confirms both injections on all five. the rebuilt jar has identical class bytes and was rerun on 1.21.11. the tests cover only these five versions. the 26.x tests show compatibility, not a need for the mod.
- requires fabric loader 0.15.10 or newer and java 21 or newer; minecraft 26.1, 26.2, and 26.3 require java 25.
- the fabric metadata marks the mod client-side and does not list fabric api as a dependency. required injections are configured to stop startup if they do not apply; that failure case was not tested.
- written with help from ai.
