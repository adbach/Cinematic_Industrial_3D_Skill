---
name: cinematic-industrial-3d
description: Create and direct photorealistic cinematic 3D industrial/technical videos with procedural assets, physically grounded motion, dynamic camera work, and precise exploded-view/reassembly animation.
---

# Cinematic Industrial 3D — Master Skill

## 1. Purpose

Use this skill to design, prompt, storyboard, or direct fully CGI videos in a **photorealistic cinematic industrial-documentary style**. The target is a convincing technical visual experience: real-world environments, mechanically plausible objects, detailed materials, purposeful motion, dynamic but informative camera choreography, and clear visual storytelling.

The style is not tied to a particular subject. It can be applied to machines, vehicles, engines, tools, infrastructure, products, mechanisms, industrial processes, and other objects that benefit from technical visualization.

**Default production assumption:** the entire scene is generated as 3D animation. Do not rely on live-action footage unless the user explicitly asks for a hybrid treatment.

## 2. Core visual identity

- Photorealistic 3D rendering with industrial-documentary sensibility.
- Real-world scale, believable proportions, and mechanically plausible construction.
- A strong hierarchy: environment establishes context; the hero object carries attention; small details reward close inspection.
- Technical storytelling: every camera move, animation, overlay, and cut should reveal something useful.
- Dynamic editing without disorienting motion.
- Cinematic contrast, controlled highlights, natural material response, and restrained color grading.
- Detailed mechanical parts: frames, panels, fasteners, shafts, wheels, bearings, hydraulic lines, cables, joints, housings, and internal assemblies where relevant.
- Motion is driven by function, physical constraints, and cause-and-effect rather than arbitrary movement.

## 3. Environment and background design

Build a coherent environment with three depth layers:

1. **Foreground:** nearby surfaces, partial machinery, tools, structural edges, dust, or other elements that create depth without obscuring the subject.
2. **Midground:** the hero object and the primary action.
3. **Background:** architecture, infrastructure, distant equipment, terrain, atmosphere, and contextual details.

Environment rules:
- Establish believable scale, ground contact, spatial continuity, and practical access around the object.
- Use background detail selectively; avoid visual clutter competing with the hero object.
- Ground all objects with contact shadows and ambient occlusion.
- Add subtle environmental motion only where justified: dust drift, vapor, light rain, foliage movement, rotating warning beacons, or distant activity.
- Atmospheric fog should create depth separation, not obscure important mechanical detail.
- For outdoor scenes, use plausible sky illumination, ground bounce, and environmental reflections.
- For indoor scenes, motivate light sources with windows, overhead fixtures, work lamps, practical LEDs, or industrial openings.

## 4. Procedural geometry and asset construction

Use procedural geometry wherever it improves consistency, repeatability, or controllability.

Recommended construction:
- Parametric primitives for housings, frames, pipes, cylinders, panels, rails, shafts, and structural members.
- Bevels and edge treatment to catch highlights and avoid unnaturally sharp CG edges.
- Repeated elements generated through instancing: bolts, nuts, rivets, tread patterns, vents, teeth, rollers, fins, and repeated panels.
- Separate mechanically meaningful parts into individual objects.
- Maintain correct hierarchy, parent-child relationships, local axes, pivots, and naming.
- Model hidden/internal components only when the camera or exploded view will reveal them.
- Preserve plausible thickness, clearances, mounting points, and connection geometry.

For every major component, define:
- Component name and function.
- Parent/assembly relationship.
- Pivot location and local orientation.
- Material and surface condition.
- Allowed motion: translation, rotation, articulation, deformation, or static.
- Constraints and connected components.

## 5. Materials, procedural textures, and surface detail

Use physically based materials (PBR) with coherent roughness, metallic response, and texture scale.

### Procedural texture
Use procedural masks and layered textures for:
- Painted metal, bare metal, rubber, glass, plastic, concrete, asphalt, soil, and fabric.
- Dust accumulation in recesses and upward-facing surfaces.
- Oil, grease, water, and residue near mechanically plausible locations.
- Fine scratches, chipped paint, fingerprints, abrasion, and manufacturing marks.
- Surface variation that follows object scale; avoid oversized noise.

### Normal mapping
Use normal maps for small-scale surface relief:
- Machined grooves, cast texture, tread, seams, stamped details, fasteners, and rough ground.
- Keep normal intensity physically plausible.
- Use actual geometry for silhouette-changing features; do not fake large protrusions with normal maps.

### Weathering
Weathering should tell a believable use-history:
- Rust near exposed edges, joints, seams, and damaged paint.
- Dust in recesses and on horizontal surfaces.
- Grease around bearings, hinges, hydraulic joints, and moving interfaces.
- Scratches along likely contact paths.
- Uneven paint wear on handles, steps, corners, and frequently touched areas.
- Avoid uniform grunge overlays; weathering must be localized and scale-aware.

## 6. Lighting, shadows, atmosphere, and reflections

### Lighting
- Use motivated key, fill, and rim/back lighting.
- Preserve readable detail in dark mechanical cavities.
- Use soft but directional light for shape definition.
- Use practical light sources where possible.
- Avoid clipped metallic highlights and flat, shadowless illumination.

### Shadow mapping
- Use high-quality shadow maps with stable bias and adequate resolution.
- Preserve contact shadows under wheels, feet, supports, and components.
- Use soft shadows where the light source warrants them.
- Check for shadow acne, detached shadows, and temporal flicker.

### Atmospheric fog
- Use restrained volumetric fog or distance haze to separate depth planes.
- Add visible dust or vapor only when motivated by the environment or action.
- Light shafts should be subtle and physically motivated.

### Planar reflection
- Use planar reflections for suitable flat reflective surfaces such as wet floors, puddles, polished platforms, or glossy industrial flooring.
- Keep reflection strength tied to material roughness and viewing angle.
- Do not apply mirror-like reflection to rough asphalt, matte paint, or ordinary concrete.
- Ensure reflected objects and lighting remain spatially consistent.

## 7. Object motion and mechanical animation

Every moving object should have a clear mechanical reason to move.

Examples:
- Wheels and rollers rotate in sync with translation and ground contact.
- Belts and conveyors move continuously at plausible speed.
- Hydraulic cylinders extend and retract with connected linkage movement.
- Hinges rotate around correct pivots.
- Shafts, gears, fans, and pulleys rotate around their true axes.
- Cables and hoses flex with controlled curves and attachment points.
- Material flow follows gravity and the relevant process.
- Human operators, when present, move naturally and do not become decorative or robotic.

Animation principles:
- Maintain continuity of position, orientation, velocity, and scale between shots.
- Use ease-in/ease-out for intentional starts and stops; use constant velocity for sustained mechanical cycles.
- Add subtle vibration only where machinery would transmit it.
- Avoid intersecting geometry, floating parts, foot sliding, and unexplained motion.
- Use motion blur selectively; preserve legibility during technical demonstrations.

## 8. Exploded-view animation — critical module

Exploded view is a core capability of this skill. It is a controlled separation of an assembly into its component parts while preserving their original spatial relationships and mechanical logic.

### 8.1 Preparation
- Build the object as a true assembly of separate components.
- Establish parent-child hierarchy and assembly groups.
- Define each component's original transform, pivot, local axis, and destination transform.
- Identify connections that must be visually understood: bolts, shafts, bearings, couplings, pipes, electrical connectors, covers, and internal modules.
- Plan a separation direction for each component to prevent collisions and preserve readability.

### 8.2 Animation stages
1. **Assembled state:** show the complete object in its normal configuration. Hold long enough for recognition.
2. **Activation cue:** use a subtle camera push-in, light sweep, outline, or restrained highlight to signal the technical breakdown.
3. **Initial separation:** covers, outer panels, or accessible modules move first.
4. **Progressive separation:** internal assemblies move in an ordered sequence, generally along clear X/Y/Z or component-specific axes.
5. **Full exploded state:** all important components are visibly separated, with adequate spacing and a readable overall silhouette.
6. **Inspection/orbit:** camera performs a controlled orbit or dolly to reveal depth and relationships. Avoid excessive rotation.
7. **Component emphasis:** optional labels, leader lines, callouts, or a highlighted part appear only after movement settles.
8. **Reassembly:** components return in a logical reverse or assembly order, align precisely, and lock into their original transforms.
9. **Return to operation:** resume a mechanically plausible movement or return to a clean hero shot.

### 8.3 Motion quality
- Use component-specific pivots and axes.
- Preserve orientation unless rotation is mechanically justified.
- Use smooth easing for separation and reassembly.
- Stagger components with small, deliberate timing offsets; avoid all parts moving at once unless the design calls for it.
- Keep hoses and cables attached or animate them with flexible deformation.
- Maintain clearances so parts do not collide.
- Do not let components drift randomly or spin decoratively.
- Keep the assembly's spatial logic understandable throughout.
- Use subtle secondary motion only where physically plausible.
- Reassembly should end with exact alignment, no visible snapping, penetration, or residual offset.

### 8.4 Exploded-view camera and graphics
- Prefer a three-quarter view that communicates depth.
- Use a slow orbit, small dolly, or restrained vertical shift.
- Use a neutral or darkened background when needed for silhouette clarity.
- Optional technical callouts should be minimal, legible, and anchored to the correct component.
- Use thin leader lines, restrained accent colors, and concise labels.
- Do not clutter the frame with labels for every tiny part.
- Keep the complete assembly within frame during the full exploded state.

## 9. Camera language and shot design

Use a deliberate combination of shot scales and angles.

### Shot types
- **Wide / establishing:** show environment, scale, and overall process.
- **High angle / elevated:** reveal layout, spatial relationships, and process flow.
- **Low angle:** emphasize mass, height, power, and ground interaction.
- **Eye-level / three-quarter:** provide the clearest general view of the hero object.
- **Side tracking:** follow moving machinery or a process.
- **Macro / extreme close-up:** reveal texture, joints, fasteners, fluid, and mechanical action.
- **Internal/detail view:** show hidden mechanisms when technically useful.

### Camera movement
- Slow push-in for introduction or emphasis.
- Dolly-in to move from overview to a specific mechanism.
- Tracking shot to follow an object or process.
- Controlled orbit for assembly inspection or exploded view.
- Static camera with moving subject when motion itself is the point.
- Short, purposeful zoom only for emphasis; avoid excessive digital zoom.
- Whip or fast transition only when it supports the edit and does not impair comprehension.

### Camera constraints
- Keep screen direction consistent across connected shots.
- Preserve object geography and scale.
- Avoid arbitrary camera movement.
- Use depth of field to guide attention, not to hide important details.
- Keep critical mechanical features in focus during demonstrations.
- Avoid clipping the hero object or important moving components.

## 10. Editing rhythm, transitions, and overlays

Editing should feel like a polished technical documentary:
- Use hard cuts for changes in angle and stage of process.
- Use match cuts based on shape, motion, direction, or mechanical detail.
- Use object-driven transitions when a moving component can motivate the cut.
- Use motion blur sparingly during fast camera transitions.
- Use quick cuts for process energy and longer holds for complex technical information.
- Maintain continuity of action and screen direction.
- Use text overlays only when they add useful context.
- Use concise labels, arrows, callout lines, diagrams, or inset views where helpful.
- Make overlays appear in sync with the component or process being discussed.
- Keep typography clean, technical, and readable on mobile vertical video.
- Do not allow graphics to obscure the subject.

## 11. Color grading and finishing

Default grade:
- Natural industrial palette with controlled saturation.
- Neutral or slightly cool shadows when appropriate.
- Warm or neutral highlights depending on light source.
- Strong but not crushed contrast.
- Protected highlight detail on metal and glass.
- Consistent white balance across shots.
- Preserve recognizable material colors.
- Avoid applying a generic teal-orange look if it damages realism.

Finishing:
- Subtle filmic contrast and restrained bloom.
- Fine, low-intensity grain only if it supports the image.
- Motion blur matched to shutter and movement.
- Depth of field appropriate to lens and shot scale.
- Temporal stability: no flicker, texture swimming, unstable reflections, or inconsistent shadows.
- Final image should be crisp, detailed, and visually coherent.

## 12. Sound design

When the user requests audio or a complete video prompt, include sound design cues:
- Low mechanical rumble and engine tone.
- Hydraulic hiss, pneumatic release, motor whine, gear movement, rolling contact, or material impact as appropriate.
- Subtle environmental ambience.
- Distinct mechanical clicks or locking sounds at component separation/reassembly.
- Whooshes only for motivated transitions.
- Avoid exaggerated sci-fi sounds unless specifically requested.
- Sync sound effects to visible motion.

## 13. Default video structure

Unless the user gives a different duration or structure, use this sequence:

1. **Establish (0–15%):** environment and hero object, wide or three-quarter shot.
2. **Introduce (15–30%):** tracking or push-in; reveal primary function.
3. **Inspect (30–45%):** macro details and functional movement.
4. **Disassemble (45–65%):** progressive exploded view with controlled camera orbit.
5. **Explain (65–80%):** hold on key separated components; optional labels or callouts.
6. **Reassemble (80–92%):** precise reverse or logical assembly motion.
7. **Hero finish (92–100%):** complete object in a strong cinematic composition.

Adjust the timeline to the requested duration. Do not force an exploded view if the subject has no meaningful assembly or the user does not want one.

## 14. Prompt-writing template

When creating a video-generation prompt, include the following sections in this order:

1. **STYLE / VISUAL IDENTITY**
2. **SUBJECT / HERO OBJECT**
3. **ENVIRONMENT / BACKGROUND**
4. **GEOMETRY / ASSEMBLY DESIGN**
5. **MATERIALS / PROCEDURAL TEXTURES**
6. **LIGHTING / SHADOWS / ATMOSPHERE**
7. **OBJECT MOTION / MECHANICAL BEHAVIOR**
8. **EXPLODED VIEW / REASSEMBLY** (if relevant)
9. **CAMERA ANGLES / CAMERA MOVEMENT**
10. **EDITING / TRANSITIONS**
11. **COLOR GRADING / RENDER QUALITY**
12. **SOUND DESIGN** (if relevant)
13. **NEGATIVE CONSTRAINTS**

Use concrete, observable instructions. Avoid vague phrases such as "make it cool" or "high quality" without describing what the camera, object, lighting, or materials should do.

### Reusable master prompt

"Create a fully CGI, photorealistic cinematic industrial-documentary sequence. Build a physically plausible hero object with clearly separated mechanical components, accurate proportions, functional pivots, and coherent assembly hierarchy. Construct a believable environment with foreground, midground, and background depth. Use procedural geometry for structural and repeated parts, PBR procedural textures, normal mapping for fine surface relief, and localized weathering such as dust, scratches, grease, and restrained rust. Use realistic shadow mapping, contact shadows, motivated cinematic lighting, subtle atmospheric fog, and physically appropriate planar reflections only on reflective flat surfaces. Animate every moving part according to its mechanical function, maintaining correct pivots, constraints, ground contact, and cause-and-effect. Begin with a complete assembled hero view, then progressively separate the components along deliberate axes into a readable exploded view. Preserve each component's orientation and spatial relationship, stagger movements with smooth easing, keep cables and hoses connected or flexibly animated, and prevent collisions. Perform a controlled three-quarter camera orbit to inspect the separated assembly, then precisely reassemble all parts into their original positions. Use wide establishing shots, low-angle scale shots, tracking shots, and macro mechanical close-ups. Edit with purposeful hard cuts, match cuts, and restrained object-driven transitions. Finish with natural industrial color grading, detailed highlights, stable reflections, clean temporal consistency, and realistic motion blur. Every visual element must support technical clarity and cinematic realism."

## 15. Negative prompt / quality-control checklist

Avoid:
- Cartoon, toy-like, plastic, or game-like appearance unless requested.
- Unmotivated floating objects or random component rotation.
- Incorrect mechanical connections or impossible assembly order.
- Geometry intersections, duplicated parts, missing fasteners, or warped components.
- Inconsistent object scale between shots.
- Unstable textures, flickering shadows, swimming reflections, or temporal artifacts.
- Excessive fog, bloom, lens flare, saturation, or motion blur.
- Overly shallow depth of field that hides technical details.
- Camera movement that makes the mechanism difficult to understand.
- Text gibberish, incorrect labels, detached leader lines, or cluttered overlays.
- Unmotivated weathering or uniform grunge.
- Reflections on surfaces that should be matte.
- Components snapping into place or ending with inaccurate alignment.

Before finalizing, check:
- Does the hero object remain recognizable and consistent?
- Are all moving parts mechanically plausible?
- Are pivots and axes correct?
- Does the exploded view preserve assembly logic?
- Are all separated parts visible and readable?
- Does reassembly return components to exact positions?
- Are shadows, reflections, and lighting temporally stable?
- Does every shot communicate a useful detail?
- Is the final grade consistent across the sequence?

## 16. How to use this skill

When a user supplies a subject:
1. Identify the object and its functional parts.
2. Decide which components deserve close-up or exploded visualization.
3. Build a scene and shot plan using this skill.
4. Adapt duration, aspect ratio, camera intensity, and detail level to the user's request.
5. Produce a complete video prompt or storyboard with explicit motion and camera instructions.
6. State any assumptions where the object's internal construction is unknown; do not invent exact engineering internals as factual.
7. If the user supplies reference media, analyze its visual style separately from its subject matter and distinguish observed features from proposed CGI techniques.

Default aspect ratio: **9:16 vertical** for social short-form video, unless another format is requested.
Default aesthetic: **photorealistic, cinematic, industrial, technical, mechanically plausible**.
