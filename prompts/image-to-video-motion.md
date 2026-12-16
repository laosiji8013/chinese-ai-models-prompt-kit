# Image-to-Video Motion Prompt Templates

Five copy-ready motion templates designed for **Seedance** and **Gemini Omni** image-to-video workflows, separating subject action, environmental motion, and camera choreography to avoid warping and flicker.

> Reference guides: [Image to Video: Prompts, Settings and Fixes](https://docs.huifengai.us/en/image-to-video/) · [Control Motion and Camera Movement](https://docs.huifengai.us/en/video-motion/) · [Plan a Short AI Video with a Storyboard](https://docs.huifengai.us/en/storyboard-workflows/)

---

## 1. Slow Dolly Push-In (Product Reveal)

```text
Starting from the reference hero frame of [PRODUCT_NAME], keep the product stationary and upright on the tabletop. The camera executes a smooth, slow straight dolly push-in from a medium shot toward the front label over 5 seconds. Soft natural window light shimmers gently across the packaging surface while background dust motes drift subtly; zero object deformation, stable typography.
```

## 2. Locked-Off Subtle Ambient Motion (Calm Hero Loop)

```text
Camera locked completely still on a tripod. The [PRODUCT_SUBJECT] remains sharp and motionless in the foreground while [AMBIENT_ELEMENT, e.g., gentle steam rising from a ceramic cup / soft breeze swaying linen curtains in the background] moves at a natural unhurried pace. Consistent exposure, no flicker, crisp edges preserved throughout.
```

## 3. 90-Degree Tabletop Orbit (3D Depth Showcase)

```text
Smooth motorized 90-degree arc orbit moving slowly from the front three-quarter view to the right profile of [PRODUCT_NAME], keeping the product centered in frame on a matte stone plinth. Specular studio rim highlights glide naturally across the surface contours as the angle shifts. Steady focus, realistic parallax against the soft-focus studio wall.
```

## 4. Macro Detail Pan (Material & Texture Proof)

```text
Slow horizontal slider pan from left to right across the surface texture of [MATERIAL_OR_PRODUCT, e.g., stitched leather / brushed metal dial / woven fabric] at macro distance with shallow depth of field. Crisp micro-texture stays locked in focus while highlights roll smoothly along the bevels. No morphing, natural motion blur.
```

## 5. Two-Shot Continuity Handoff (Scene Transition)

```text
Use the starting reference frame as the initial beat and smoothly resolve into the ending keyframe composition: [SUBJECT_OR_HAND] gently places [PRODUCT_NAME] onto the counter as the camera settles slightly downward into a clean medium close-up. Clothing color, product proportions, label layout, and ambient lighting remain strictly continuous from start to finish.
```

---

## Anti-Warping & Anti-Flicker Checklist

- **Anchor the Camera First**: State whether the camera is locked, pushing in, panning, or orbiting—never mix competing camera moves in one short clip.
- **Lock High-Detail Labels**: When packaging text is visible, keep camera speed slow and avoid fast rotations that force the model to hallucinate back-side details.
- **Separate Subject vs. Environment Motion**: Specify which element stays rigid (the product chassis or bottle) and which element moves (steam, light sweep, fabric, hand).
- **Validate Keyframes Before Video**: Verify identity, outfit, and typography on static keyframes first; fix broken stills before spending video credits.
