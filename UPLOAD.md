# Publishing 1.5.0

GitHub contains the DE/EN documentation, website and screenshots. Use MODPAGE.md for English or MODPAGE-DE.md for German in the mod portal; both use absolute GitHub image URLs.

Build the release sources and generate all 148 fitting assets, then package PioneerPipelines with Alpakit. Upload the compiled mod ZIP to the mod portal, not this documentation repository. Keep Version=1 and VersionName=SemVersion=1.5.0; IsBetaVersion=false. Include only targets that were actually built. Preserve the bundled Fluid Extras notices in the shipped package.

Dösi confirmed the remaining R8 behavior in testing and approved release preparation on 2026-12-06. The final name/icon changes need an in-game check after the release build. This documentation update does not itself publish the Alpakit binary to the Mod Manager.
