# OG DonutSMP (Fabric client mod)

Client-side only. Restores the original Donut SMP look for:
- tpahere requests (name in aqua)
- payments received ("<name> paid you $X.")
- payments sent ("You have paid <name> $X")

Order messages are left as they are.

## Status
- Chat rewrites: implemented in `OgDonutClient.java`.
- Sidebar scoreboard: NOT implemented yet. It needs a render hook for the sidebar on 1.21.11, which must be checked against the real jar.
- Before building, fill in `loader_version` and `fabric_version` in `gradle.properties` (from fabricmc.net/develop).
- Colours were read from screenshots and may need tweaking.
