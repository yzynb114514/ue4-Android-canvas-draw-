## Technical Details

### PostRender Hook Strategy

The core rendering injection is achieved by hooking `UGameViewportClient::PostRender`.  
The function address is resolved using a **two-step fallback approach**:

1. **Primary: Symbol resolution**  
   Uses `DobbySymbolResolver` to locate the symbol `_ZN19UGameViewportClient10PostRenderEP7UCanvas` (mangled name of `UGameViewportClient::PostRender(UCanvas*)`).  
   This is the most reliable method across different game versions if the symbol is exported.

2. **Fallback: Hardcoded offset**  
   If symbol resolution fails (e.g., symbol stripped or changed), the code falls back to a pre‑defined offset (`POST_RENDER_OFFSET = 0x1819422`) relative to the base address of `libUE4.so`.  
   *Note: This offset is version‑specific (SDK v2026-05-24) and may require updates for newer game builds.*

This ensures the hook remains functional even when dynamic symbol lookup fails, while still allowing accurate address resolution when symbols are available.

### Current State

- **Only ESP** is implemented (box, snapline, health bar), and it is still in a **very rudimentary state**.  
- **UI Language**: Default is **Chinese**. English speakers need to manually change the UI strings (e.g., tab names, checkbox labels) in the source code.

### Future Plans (if any)

- Improve ESP accuracy (bone-based position, distance-based color, etc.)
- Add more features (aimbot, memory editing) – *currently stripped as per the open‑source release philosophy.*

  This template is suitable for most UE4Cs in many games. You just need to find postrender first, and your gui will come out soon. In short, it is not difficult to transplant it to other games. You have to package it yourself, that's all.
