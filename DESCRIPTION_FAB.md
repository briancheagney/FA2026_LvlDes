# Telescope — Fab

## Title
Telescope — Static Astronomy Prop

## Description
One static astronomical telescope with a navy blue tube, finder scope, dark optical glass, mechanical mount and three-legged tripod. Intended as a decorative game scene prop for interiors, science rooms, balconies and outdoor viewpoints. Dimensions: 0.868666 × 1.182126 × 1.490159 m (Blender X/Y/Z). Height: 1.490159 m. Visible geometry: 11,296 triangles; 60 editable mesh parts in Blender; one combined visible mesh in each engine build; five product materials. No rig, animations, LOD variants or gameplay scripts. This is a visual prop, not an optical simulation.

## Product Type / Category
3D Models / Tools, Objects & Decor / Recreational (confirm current portal choice)

## Technical details
Five uniform surface materials, using fifteen 16 × 16 PNG maps: BaseColor, Metallic and Roughness for each material. These maps intentionally contain solid values; they are not detailed 4K textures. No normal or AO map. UV0 is provided; UV sharing between components is intentional for uniform materials. Optical glass is an opaque reflective approximation, not physical lens refraction.

Native Blender/FBX/OBJ geometry has no collision objects. Engine builds include nine convex hulls approximating the optical tube, dew shield, tripod head, three upper and three lower legs. The lens opening is blocked by collision; finder, handle and small controls are excluded. No articulated or interactive parts.

Unreal Engine 5.8.3 content project: one Static Mesh, five product Materials, five BaseColor Texture2D assets, one Overview map. Metallic and Roughness are explicit material constants matching the uniform source maps. One additional backdrop material and one studio reflection cubemap belong only to Overview. Nine simple convex collision shapes. Centimetres; +Z up; pivot at ground; no Blueprints, C++, rig, animation, extra LODs, Nanite or Substrate. Only the base mesh is supplied. SourceArt inside the project retains local reimport sources. Windows Editor is verified; other target platforms and engine versions are not claimed.

## Import and use
Blender: open source/Telescope.blend or export/Telescope.blend in Blender 5.0.1; maps are packed. FBX: import export/Telescope.fbx, with textures if the target importer does not extract embedded maps. OBJ: import export/Telescope.obj and keep Telescope.mtl beside it; keep textures as the sibling directory referenced by ../textures/. OBJ/MTL PBR support differs between applications; map_refl is metallic and map_Ns is roughness in this delivery, so review shader assignments in your importer.

Unreal: extract Telescope_Unreal_Engine.zip; open Telescope/Telescope.uproject in Unreal 5.8.3. Open Content/Telescope/Maps/Overview. Add Meshes/SM_Telescope to any empty level. To use in another project, migrate Content/Telescope with dependencies through the Content Browser. All material, texture and map dependencies remain within that product folder or the Engine content. No code/runtime plugin is needed. Standard movable lighting is used; no light bake or Lumen support is claimed.

## Created with AI
Yes. Initial telescope and texture exploration used Tencent Hunyuan 3D and an OpenAI image reference. The delivered regular geometry and materials were rebuilt using AI-authored Blender Python scripts, then modified by the owner in Blender. Exports, UVs, normals and engine adaptations were checked. The original Hunyuan mesh and its generated 4K maps are not included in customer files. This is AI-assisted content; no hand-sculpted or hand-authored claim is made.

## License type
Standard License (Free or Paid); pricing tiers require owner selection.

## Tags
telescope, astronomy, science, optical, tripod, observatory, instrument, prop, equipment, static, realistic, game-ready

## Mature content
No, this listing does not contain mature content.

## Project file link
Pending owner upload of packages/Telescope_Unreal_Engine.zip. Keep parent folders restricted. Share only that ZIP with Anyone with the link / Viewer, with downloads enabled. Use a direct file share URL, not the folder URL. Verify access without login and retain availability through publication. No upload or access change has been performed.

## Submission notes
Requirements checked 2026-10-16: https://assetstore.unity.com/publishing/submission-guidelines ; https://dev.epicgames.com/documentation/fab/asset-file-format-and-structure-requirements-in-fab ; https://support.superhivemarket.com/article/311-superhive-market-ai-policy . Portal-specific fields must be checked again before submission. Local tests do not guarantee marketplace approval.
