# 3D B-roll shot patterns and Blender 5.x reference

## High-craft procedural archetypes

Stay inside motion-design archetypes where procedural `bpy` looks intentional and studio-lit:

| Archetype | What to build | Best beat |
| --- | --- | --- |
| **3D UI / terminal slab** | Thin beveled glass/anodized card mapped with a real screenshot (`Image Texture` into `Principled BSDF` + subtle `Emission` `0.15`), tilted `8–18°` with slow camera parallax and shallow DoF | Walkthrough highlights, before/after results |
| **Architecture flow** | Matte dark rounded blocks on a subtle grid plane connected by beveled Bezier curves with glowing brand-accent pulses animating along `bevel_factor_end` or `Follow Path` | System pipelines, API/data flows, agent orchestration |
| **Exploded stack** | 3–5 translucent frosted glass or matte planes stacked along Z that separate smoothly on key spoken words, each carrying a crisp label or icon | Layered workflows (A-cut / Plates / Music / SFX, Frontend / API / DB) |
| **Kinetic stat / hero reveal** | Extruded 3D typography (`FONT` object with bevel depth) or rising beveled bars with dramatic rim lighting and slow dolly-in | Chapter openers, headline metrics, hooks |
| **Asset-backed cutaway** | CC0 `.blend` or `.gltf` model fetched via `scripts/fetch-polyhaven` lit with a studio HDRI and slow orbit | Physical metaphors when a real-world object fits the story |

## Visual craft defaults (required on every shot)

Apply these five defaults so renders look like motion design rather than default 3D primitives:

1. **Color management:** `AgX` view transform with `AgX - Medium High Contrast` look (applied automatically by `scripts/render-blender`).
2. **Dark or graded studio world:** Replace the flat gray default world with either a dark tinted studio backdrop (`(0.015, 0.018, 0.025, 1.0)`), a curved seamless cyclorama mesh, or a Poly Haven studio HDRI (`World` `ShaderNodeTexEnvironment`).
3. **3-point soft area lighting:** Large warm/neutral key `AREA` light (`size=3–6`, soft shadows), cool/brand-tinted rim `AREA` light behind the subject for edge separation, and a subtle low-energy fill. Avoid harsh single point lamps.
4. **Bevel every hard edge:** Add a `BEVEL` modifier (`width=0.02–0.06`, `segments=3`) and `shade_smooth()` (or auto-smooth via beveled normals) on boxes, cards, and slabs so specular highlights catch the edges.
5. **Cinema lens and eased camera motion:** Use `50 mm` to `85 mm` focal length, enable subtle depth-of-field (`fstop=2.8–4.0` focused on an Empty target tracked with a `TRACK_TO` constraint), and ease every camera/object keyframe with Bezier handles.

## Blender 5.x API rules

Verified on Blender 5.3.0 headless Linux (`--background --factory-startup`):

- **Engine identifiers:** Use `'CYCLES'` or `'BLENDER_EEVEE'` (the Blender 4.x `'BLENDER_EEVEE_NEXT'` identifier was removed in Blender 5.x).
- **Slotted actions (`fcurves` helper):** Blender 5.x replaced `action.fcurves` with layered slotted actions. Always access fcurves through a compatibility helper before setting easing or interpolation:

```python
def iter_fcurves(obj):
    ad = obj.animation_data
    if not ad or not ad.action:
        return []
    act = ad.action
    if hasattr(act, "fcurves"):
        return list(act.fcurves)
    curves = []
    for layer in getattr(act, "layers", []):
        for strip in getattr(layer, "strips", []):
            bag = strip.channelbag(ad.action_slot)
            if bag:
                curves.extend(bag.fcurves)
    return curves

def ease_object(obj, interp="BEZIER"):
    for fc in iter_fcurves(obj):
        for kp in fc.keyframe_points:
            kp.interpolation = interp
            kp.handle_left_type = "AUTO_CLAMPED"
            kp.handle_right_type = "AUTO_CLAMPED"
```

- **Principled BSDF inputs (Blender 4/5):** Use `"Base Color"`, `"Metallic"`, `"Roughness"`, `"Coat Weight"` (not `"Clearcoat"`), `"Emission Color"`, and `"Emission Strength"`.
- **Clean scene reset:** Start every `scene.py` with `bpy.ops.wm.read_factory_settings(use_empty=True)` so there is no stray default cube, lamp, or camera.
- **Loading Poly Haven `.blend` assets:** Append collections or materials cleanly without replacing the current scene:

```python
with bpy.data.libraries.load(str(blend_path), link=False) as (data_from, data_to):
    data_to.objects = list(data_from.objects)
for obj in data_to.objects:
    if obj:
        bpy.context.scene.collection.objects.link(obj)
```

- **Render settings ownership:** `scripts/render-blender` configures engine, OptiX/CUDA GPU, resolution, fps, frame range (when `--duration` is passed), `AgX`, alpha transparency, and sample count after running `scene.py`. Focus `scene.py` on scene construction, materials, lighting, camera, and animation keyframes.
