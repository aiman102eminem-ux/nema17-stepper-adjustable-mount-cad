# SolidWorks Parametric FeatureManager Tree — NEMA-17 Adjustable Bracket

1. **`Base_Extrude_LProfile` (Right Plane):** Sketch `56.0 mm × 52.0 mm` L-section (`4.0 mm` thickness) -> `Extrude Mid-Plane 54.0 mm`.
2. **`Cut_Extrude_NEMA17_Slots` (Front Face):** Centerline symmetry -> central `Ø22.5 mm` pilot slot (`8.0 mm` travel) + four `3.4 mm` M3 slots on `31.0 × 31.0 mm` square -> `Through All`.
3. **`Cut_Extrude_FrameSlots` (Bottom Flange):** Two `5.4 mm × 16.0 mm` `M5` slots spaced `32.0 mm` apart for V-slot / chassis alignment.
4. **`Rib_Gusset` & `Mirror1`:** `4.0 mm` triangular `45°` stiffening gussets on outer edges eliminating cantilever stepper vibration under timing-belt tension.
5. **Sheet-Metal Variant (`nema17_flat_laser.dxf`):** Unfolded `3.0 mm St37` flat pattern (`K-Factor = 0.42`, `R_bend = 3.0 mm`) exported `1:1` for local fiber-laser cutting + press-brake bending.
