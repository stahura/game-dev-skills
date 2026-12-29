# A1 game art guide

**Approved visual direction · Darker painterly realism.** The original quay defines the treatment. Five approved scenes show its range. Match the paintings at saved cameras and keep the world convincing beyond the frame. Names, exact sites, activities and suggested settings can change.

Visual comparison guide · Full-resolution PNGs (bundled locally in `images/`) · Landmarks and measured palettes · World brief · Geography

For an automated lighting check, run `python3 docs/06-art-audio/a1/review_frame.py A1-04 capture.png` from the project root with Pillow installed *(note: `review_frame.py` is not bundled in this standalone copy)*. Substitute any plate ID and an opaque sRGB capture. The read-only script ranks the three largest brightness differences across a 4 by 3 grid. Align the camera before changing lights. A zero difference in averages cannot establish a visual match.

## Brief for a game agent

Paste this brief with the four directions under the chosen plate. Give the agent the original PNGs. The width of a valley, the joinery of a roof and the way a hand rests on a tool are all part of the target.

> Build a playable scene in A1 darker painterly realism. Inspect the selected PNG and the original quay before choosing assets. Recreate the selected view in real geometry at human scale. Save the comparison camera, weather, time, pose and exposure. Match silhouettes and negative space first, then broad light and shadow, local materials and small accents. Give people weight, a task and a visible route. Use physically based rendering with authored roughness, soft indirect light, restrained highlights and depth through air. Keep the path sharp. Preserve regional architecture and the specific action. Never substitute the painting as a backdrop, screen overlay or projected texture. Show the same-camera capture, a moving gameplay view and an off-axis view. Identify the three most visible mismatches, correct them and compare again. Report remaining differences and performance on the target device.

### Which image wins?

For a reconstruction, the selected plate determines the framing, colors, silhouettes and light. The quay settles questions of finish. When a numerical suggestion fights the image, change the number. Exact lens and material settings cannot be recovered from one painting. A 1:1 likeness is a goal for one view. Player movement needs credible geometry beyond it.

### The world in the frame

Every person has a trade. A lamp needs a hook, a pulley needs an anchor and a spout needs a drain. Let stone, timber and clothing record repeated use. The Ascendancy’s public works should feel worth protecting. Divine power often appears as a lasting benefit. Give visible magic a source, an action and an end. Keep the divine mysterious.

### A new place in the same game

Use plate 08 for the land. Keep the northwest evergreen forest, open grain country, lake basins and dry divide distinct. The northern sister is tropical. The southern sister runs from autumn valleys to snow. For an unpainted place, name the nearest plate, carry over its value grouping and material response, and state what climate or custom changes.

### Before scaling up

Build one short walk with a working interaction. Use the production renderer. A blockout can settle the camera. Replace temporary art in the foreground, at the destination and along the path before judging the finish. Label any remaining substitutions. Names and precise sites remain provisional.

## A1-01 | The long lake

![Spring orchards, a public fountain and a spired city by the lake](images/01-Long-Lake.png)

A break in the weather lights the orchards. The walkers are still in the shadow of the storm.

### Frame the valley

Start around 31 mm equivalent. Keep the lake open on the left and the tallest spire just left of center. The road bends right under the gate. Hold the statue at the near right edge. Preserve a wide, level valley floor beneath one immense, snow-striped wall.

### Light the distance

Send low sun from the left through a gap in the clouds. Light one band of fields and the facade. Give the foreground cool skylight, a few amber lamps and tiny wet glints. Separate ridges with blue-grey air. Keep snow below the sunbreak in brightness.

### Build the public works

Model the statue’s fingers, bowl lip and worn rim. Follow the aqueduct’s grade toward the city. Vary limestone courses and darken rain-filled joints. Give the lake slow ripples and a broken glancing reflection. Wet paving should pick up the sky in patches.

### Walk the road

Pass the fountain as two walkers approach the gate. Water should fall from the lip, strike the basin and drain below the footpath. Sidestep until the statue clears the view. The city must still sit across open fields, with the spires visible wherever sightlines allow.

## A1-02 | Nine Wells

![A keeper pours water for a mule at a caravan stop in red sandstone](images/02-Nine-Wells.png)

The canyon is hot enough to make a strip of shade and a small stream of water matter.

### Frame the trough

Start around 39 mm equivalent. Look out from under a dark sandstone overhang. Hold the keeper at the left third and the mule’s muzzle near center. Fit the pack animals into the bright gap above the pitcher. Anchor the right with inhabited terraces.

### Light the desert

Aim hard sun at the road beyond the arch. Warm rock bounce reveals the keeper’s face and the underside of the mule’s jaw. Preserve pale blue sky and progressively softer arches. Limit heat shimmer to distant ground. Set the pouring stream against dark stone.

### Make water scarce

Cut strata into the cliff silhouette. Break their scale with erosion, chips and dust in cracks. Fit copper pipes and tanks to cliff dwellings. Use bare copper at the handle, oxide on fittings and a wet tide line inside the trough. Leave the road dry.

### Follow the pour

Pin the grip to the vessel. Tilt before water leaves the rim, follow gravity to the basin and send ripples from the moving impact. Let the pack settle as the mule drinks. Step into sunlight. The caravan should stay visible without an abrupt exposure jump.

## A1-03 | The timber road

![Two foresters lower a mast from the evergreen forest toward golden fields](images/03-Northwest-Forest.png)

A ship’s mast begins its journey to the coast high above the grain plain.

### Compose the descent

Start around 32 mm equivalent. Group the workers and toothed drum on the left. Follow the pointed hand to the sunlit spar, then the switchback at the right edge. Frame fields and river with tall, irregular stands of fir. Keep the walking route clear.

### Separate the planes

Use a cool canopy with cuts of late sunlight from upper right. Catch the end grain and one patch of field. Confine shafts to damp air between trunks. Keep bark dark behind faces. Reduce ridge contrast in steps. Preserve the gold plain at thumbnail size.

### Give the winch a load

Build cogs, axle, brake, spool and a cradle that can carry the trunk. Show polished handles, compressed rope, pale end grain, moss and damp ruts. Group needles into boughs. Use varied trunk spacing and a few visible roots to hold the slope together.

### Test the brake

Brace the operator through the back foot. Pay out rope with drum rotation and lower the spar on its supports. Arrest its motion when the brake catches. Pan downhill. Distant treetops should stay solid, grain should stay quiet and the road should remain distinct from the slide.

## A1-04 | First snow

![A woman lights a lantern above the first snowfall on a timber harbour street](images/04-Southern-Harbour.png)

The last copper leaves hang over a street already cold enough for snow.

### Lead to the water

Start around 35 mm equivalent. Face downhill. Frame the lamp and keeper at upper right, the child and pack animal near center, and masts between converging eaves. Hold the fjord open beyond the roofs. Leave room to walk past the family.

### Light the lamps

Use blue dusk from the inlet, amber spill under the eaves and a last warm band behind the peaks. Preserve the ribs around the flame. Let puddles stretch reflections across irregular cobbles. Keep snow blue in shade and retain crease detail in dark wool.

### Build for winter

Start with steep Nordic roofs, heavy sills and carved braces. Add restrained Japanese influence through exposed joinery, repeating bays and a slight eave lift. Pile snow on cold upper surfaces. Leave traffic lanes slushy and sheltered boards dry. Drain runoff along the curb.

### Hang the lantern

Lift the ring onto its hook before the keeper releases it. Let the lantern settle through a short pendulum arc. Move cloth and smoke with the same wind as the flakes. Walk to the pier. Check that the fjord stays visible between warm shop lights.

## A1-05 | The Spiderfolk crossing

![A horned guide signals a halt as a Spiderfolk keeper tightens a line in waterfall mist](images/05-Spiderfolk-Ravine.png)

A raised hand stops the party. One thread draws taut across the sound of the falls.

### Span the gap

Start around 38 mm equivalent. Hold the guide’s horns and raised palm at left. Separate the far keeper’s long arm from the hood against pale spray. Let the deck curve under its own weight. Show enough depth below it to make the crossing a decision.

### Reserve the red

Use high diffuse light through wet foliage. Backlight the mist, catch a few edges of slack silk and obscure the hood interior. Keep active crimson on the tension line and its junction. Tiny lanterns show habitation. Retain waterfall texture behind the line.

### Rig the crossing

Shape heavy ram horns and a woven mantle. Leave the keeper’s anatomy beneath the cloth ambiguous. Give cables visible anchors, the deck a weave and wet rock a patchy sheen. Model main ropes as geometry. Filter thin strands to hold together in motion.

### Signal with tension

A talon draws back. A brief pulse reaches the knot, the span lifts and vibration decays. Hold the guide until the deck is safe. Synchronize collision with the repaired surface. Check in grayscale that gesture, motion and the lifted span tell the story.

## A1-00 | Rainforest quay

![A horned boatwright and human deckhand moor a canoe beside a hall built among roots](images/00-Rainforest-Quay.png)

The original A1 study establishes the finish. Wet timber, warm steps and a rope under load carry the scene.

### Leave the steps open

Start around 35 mm equivalent at eye height. Lead the deck to the lit stair left of center. Make room for both workers on the right. Separate the boatwright’s horns from the trees with backlight. Leave the waterfall visible past the canoe.

### Paint with reflected light

Use a break in the rain high on the right. Let the sky catch a few horn ridges. Repeat warm arch light in broken streaks along wet planks. Keep the canopy deep enough that the step edges lead the eye. Cool the distant river to grey-green.

### Fit the building to the trees

Fit the hall around buttress roots. Echo the curve of a horn in a roof bracket. Allow heavy bodies clearance and provide lower grips for humans. Show a scuffed apron, stretched seams and polished rope contact. Horned people are local builders and workers.

### Take the strain

Let the canoe drift until the line catches. The boatwright shifts weight, the rope straightens and the deckhand counters the roll. Plant the feet and wrap the fingers around the rope. Walk up the steps and look back. The hall must stand on credible supports.

## Five rendering techniques

Use each technique to solve a visible problem. The first sentence under each heading is a direction you can paste into a build request. Tune it in the target renderer.

### Volumetric lighting

On the timber road, let sunlight break through two gaps in the canopy and fade into moist air before it crosses the crew. Use shadowed volumetric fog with height falloff or local fog volumes. Increase scattering until shafts just appear facing the light. Check the reverse view and moving branches for ghosting. On limited hardware use depth fog and sparse depth-faded shafts. Leave the desert air mostly clear.

### Physically based rendering (PBR)

Make the harbour’s wool, copper and wet timber respond differently when the lantern swings. Author base color, roughness, metallic, normal and ambient occlusion maps at a common scale. Keep clean metal conductive and wood, cloth, stone and opaque corrosion dielectric. Vary wear where hands touch. Rotate a neutral light over the assets. A painted shine that stays on the same board when the light moves breaks the illusion.

### Planar reflections

Reflect the opposite shore and spires on the long lake, then break the reflection with wind ripples. For a broad level surface use a mirrored camera, water-plane clip, reduced-resolution render target and restricted draw list. Exclude water from its own pass. Fade distortion with distance. Check a shore object as it leaves the screen. Use probes for rough paving and small puddles. Screen-space reflections (SSR) lose off-screen objects.

### Atmospheric perspective

Separate the close roofs, civic terrace and distant ridge by progressively lifting dark values and reducing contrast in the color of the intervening air. Use depth-dependent in-scattering and extinction. Haze is cool above the lake and dust-warm over the barrens. Vary thickness in hollows. Check a grayscale thumbnail for three distinct layers. If the workers look washed out, clear the first few meters before increasing contrast.

### Cinematic depth of field (DOF)

During a close conversation focus on the nearer eye and let distant rafters soften behind the face. Set focus distance from the camera, ease changes and check silhouettes around horns and hair. A wide aperture suits a portrait. Keep the comparison views and normal traversal in deep focus. Disable blur over interaction cues and the HUD. In the ravine both the raised hand and far talon must read.

## Camera, light and color

A1 gets its painted quality from the size and arrangement of light and dark shapes. Preserve the hierarchy at walking speed. Start with an ungraded frame and save every comparison camera.

### Camera matching and scale

Use meters for shared measurements and verify engine conversions. Start the comparison camera 1.55 to 1.70 m above the path with zero roll. Plate lenses are estimates using a 36 mm wide gate. At 16:9, 35 mm gives about 54.4 degrees horizontal and 32.3 degrees vertical field of view (FOV). Set the axis your engine expects. Move for perspective, adjust FOV for framing, then tune pitch and subject spacing.

### Shape, silhouette and edge control

Block out the sky gap, ground wedge, roof masses and largest figures in neutral materials. Frame the destination in negative space. Group stones and canopy detail into quiet masses. Reserve crisp edges for faces, hands, a metal rim and the next footfall. Check at 320 pixels wide. If the first read is noise, simplify competing edges and detail normals before adding light.

### Key, skylight and global illumination (GI)

Identify the dominant source and its occluder. Let sky fill preserve cool shadows. Use baked lightmaps or dynamic GI for reflected color and probes for moving bodies. A keeper under red rock needs warm bounce. A worker under a wet roof needs cool river fill. Give each pool of light a visible lamp, fire or opening. Avoid an identical rim light on every actor.

### Shadows and contact

Use cascaded or virtual shadow maps for the sun, concentrating detail near the player. Adjust bias in motion until heels meet stone without acne. Use contact shadows at the hoof, hand and wheel. Ambient occlusion (AO) should gently deepen indirect light in crevices. Avoid stacking baked and screen-space occlusion, black halos under props and shadows painted into albedo. Check at noon and dusk.

### Exposure, tone mapping and bloom

Work in linear light. Decode sRGB color textures once. Use linear data for normals, masks and roughness. Pick one filmic tone mapper with gentle highlight roll-off and one output transform. Fix exposure and white balance during comparison. Preserve lamp ribs and cloud texture. Add slight bloom only to the brightest sources. Test eye adaptation separately on the walk into sun. Disable grain, vignette and chromatic aberration while matching.

## Materials at player distance

These starting ranges assume perceptual roughness from 0 to 1 in a metallic workflow. Check the shader convention and the response under a moving light.

### Stone, timber and water films

Try dry cut stone at 0.65 to 0.88 roughness and split timber at 0.52 to 0.80. Start a water film around 0.14 to 0.35 or use a separate coat where supported. Keep metallic at zero. Pool water in depressions and carry grain through thin patches. Darken porous substrates locally. A roof protects the boards below it. Give a damp surface a drying edge.

### Metal, leather and cloth

Start bare polished copper at metallic 1 and roughness 0.22 to 0.40. Treat thick oxide and dirt as nonmetallic coverage. Try worn leather at 0.38 to 0.65 and coarse wool at 0.72 to 0.95, both metallic 0. Use cloth sheen at grazing angles. Put bright wear on a buckle edge, oil where a handle is gripped and soft fuzz on a cuff. Leave large panels quiet.

### Shape and texel density

Model silhouette changes. Bevel a beam, carve a channel and give roofs thickness. Carry fine grain with normals. Try 512 texels per meter for walkable architecture, twice that on inspected tools and less on distant walls. Measure against screen occupancy and memory. Check tangent basis, normal-map Y convention, seams, mipmaps and anisotropic filtering on steep roads. Brushwork should stay attached to the surface as the camera moves.

### Variation, modular kits and decals

Set rules for bay width, sill height, drainage and roof pitch before repeating modules. Use trim sheets for carved borders and tileable materials under broad color variations. Vertex paint and decals can place runoff, repairs, lichen and wheel ruts where the story calls for them. Break repeats at doors with useful objects. Turn around and check backs, undersides and load paths.

### Water, plants and thin silhouettes

Use Fresnel response so water reflects more at grazing angles. Combine slow surface motion with finer ripples, shallow absorption and disturbance at contacts. Group foliage by species and moisture. Use leaf transmission, alpha coverage in mipmaps and coherent wind by branch. Fade fine normals with distance. Watch ropes, needles, hair and silk at half speed for sparkle or missing strands.

## People, weather and magic

A painter can suggest weight in one pose. The game must carry it through the next step.

### Bodies and clothing

Check human, horned and Spiderfolk silhouettes together in neutral light. Give horns a skull attachment, neck support and turning space. Keep the Spiderfolk long, hooded and precise. Fit garments over joints and let seams follow tension. Use subtle skin subsurface scattering, varied facial roughness and small eye highlights. Ground hair in clumps with a few flyaways. Check scale against a stair, door, tool and another person.

### Animation and physical contact

Block the action in anticipation, load and release. Bind grips to tool sockets. Use inverse kinematics (IK) for planted feet and reaching hands. Check the center of mass over the supporting foot, wrist angle, elbow clearance and fingertip contact. Delay sleeves and swinging lamps behind the main motion. Rope pays out with the spool. A pack settles after the animal stops. Review from the opposite side at half speed.

### Weather continuity

One wind should drive smoke, sails, foliage and drifting snow at different response times. Put splash rings under runoff, puddles on low ground and snow under open sky. Use depth fade for mist and limit transparent overdraw. Preserve shelter under overhangs. Let wetness and footprints linger after rain stops. Check a doorway from both directions for rain or fog passing through a roof.

### The limits of visible magic

The Ascendancy’s warmth, healing and feats of construction can look like ordinary skilled work. Keep most streets free of floating particles. For Spiderfolk silk, animate a talon, tension, a narrow pulse and a physical result. Use local emission with slight bloom only at the knot. A hunter can rely entirely on fieldcraft. Keep profession, people and allegiance independent. No faction needs an automatic color-coded aura.

### A playable route

Keep the painting’s intended destination visible from the gameplay camera. In third person check shoulder swaps, camera collision and whether the avatar hides the small action. Allow a wider play lens than the saved comparison view. Pair a color cue with movement, shape or sound. Verify the walk with the real HUD and again with it hidden. Place interaction prompts beside the object and away from hands and faces.

## Engine and frame budget

Use the production engine already selected for the game. These are implementation options. Verify version, platform and render pipeline support before enabling a feature. Keep one baseline scene and compare actual captures across quality levels.

### Browser and Three.js

Use glTF 2.0 assets in meters with MeshStandardMaterial or MeshPhysicalMaterial where a coat or sheen earns its cost. Light with a prefiltered HDR environment (PMREM), a shadowed sun and a few local lights. Set color inputs to SRGBColorSpace and data textures to NoColorSpace. With EffectComposer, put OutputPass after linear HDR effects and avoid double tone mapping. FogExp2 can give distance falloff. Visible shafts require an additional scattering technique. Profile any mirrored water pass on the target browser.

### Unreal Engine 5

Test the saved view with a Cine Camera Actor, a fixed exposure in a Post Process Volume and a matching gameplay camera. Pair Directional Light, Sky Light and Exponential Height Fog. Enable Volumetric Fog where it changes the read. Compare Lumen with baked lighting on the target platform. Use reflection captures for rough materials and budget planar water separately. Check foliage, moving silk and waterfalls for history trails under temporal upscaling.

### Unity

Set linear color space. Match the camera sensor and gate fit. In HDRP use Lit materials, a local or global Volume for exposure and fog, and a Planar Reflection Probe only for a justified water plane. In URP start with baked GI, light probes, reflection probes and a shadowed main light. Add a tested renderer feature for local shafts if needed. Invert roughness when the shader expects smoothness. Verify channel packing before reuse.

### Godot 4

Set Camera3D field of view on the correct axis. In Forward+ use WorldEnvironment, directional shadows, ReflectionProbe and local FogVolume where appropriate. Choose LightmapGI for stable architecture or evaluate dynamic GI on supported hardware. Check reflection coverage at the frame edge. On Mobile or Compatibility, replace unsupported volumetrics with simpler distance fog, baked lighting and carefully placed light shafts. Verify imports against a neutral material scene.

### Profile before trading quality

Measure CPU and GPU frame time after warm-up on a named device at native target resolution. A 60 fps target allows 16.7 ms per frame and 30 fps allows 33.3 ms. Record median and 95th-percentile times on the same walk. Use instancing, culling, streamed mips and stable levels of detail (LOD). Trim distant shadows, reflection resolution and fog samples first. Protect silhouettes, material contrast, hand contact and the readable path. Report a miss honestly.

## Review a reconstruction

Judge a saved still and a moving game separately. The numbers below help locate a mismatch. A frame can have the right histogram and still be the wrong place.

### 1. Freeze the shot

Use the original 1672 × 941 PNG. Match its aspect within rounding. Record the plate ID, build revision, camera transform and FOV axis, time, weather seed, actor pose, exposure, tone mapper, resolution and quality tier. Hide overlays and disable dynamic resolution, motion blur and autofocus for the comparison. Let temporal history settle. Save a lossless sRGB capture from the actual renderer.

### 2. Align before polishing

Wipe between the reference and the capture. The four landmarks in references.json use x from left and y from top. Scale by frame dimensions. As an initial review tolerance, aim within 3% of each axis for large fixed features and 5% for posed details. Check shapes between them, especially the sky gap, crest and playable route. If the foreground fits and the far plane drifts, adjust camera distance and focal length together.

### 3. Check value and color

Compare the full frame in grayscale. P10, P50 and P90 are dark, middle and bright percentiles of display luma on a 0 to 255 scale. A gap over 10 at any percentile warrants inspection. Check sun and sky balance before grading. Compare labeled swatches only after alignment. Each is the median display RGB of a 13 × 13 patch under that light. Never paste it directly into a base-color slot.

### 4. Break the viewpoint

Walk the route for ten seconds, move two meters sideways where possible and look back. Verify parallax and collision, hand and foot contacts, lighting under eaves, reflection edges, shadow stability, LOD transitions and thin geometry. Repeat with normal gameplay effects and the HUD on. Attach a reverse-angle capture. A single approved camera cannot excuse a hollow set or a screen-space trick that collapses in motion.

### 5. Return evidence

Supply the reference ID, same-camera PNG, gameplay clip, alternate angle and measured frame times with hardware and resolution. List the three largest differences, the cause of each and which fixes were verified. If hardware, capture or a required asset is unavailable, label it untested. Recheck the original camera after each change. Save the accepted shot with the build for later regression checks. Art approval remains a visual judgment.
