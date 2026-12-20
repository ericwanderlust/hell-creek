# Dawn at Hell Creek

A fossil-informed, interactive T. rex reconstruction in Three.js. Follow a step from the ripples on the water to the tendons beneath the skin.

**Open the live demo:** [English](https://ericwanderlust.github.io/hell-creek/?lang=en) · [简体中文](https://ericwanderlust.github.io/hell-creek/?lang=zh) · [ModelScope / 中国大陆入口](https://modelscope.cn/studios/ericwanderlust/hell-creek)

**[Try the ford preview](https://ericwanderlust.github.io/hell-creek/ford-preview/?lang=en)** · [Two 8-second clips](https://github.com/ericwanderlust/hell-creek/releases/tag/v4.8-ford.1) · [Source diff](./ford-preview/ford.patch)

Watch the toes at quarter speed. The short waves, drifting silt and droplets are an interpretation of shallow-water contact.

**Watch the V4.8 demo (25 s, 1080p60):** [English MP4](https://github.com/ericwanderlust/hell-creek/releases/download/v4.8/Tyrannosaurus-V4.8-Eng.mp4) · [中文 MP4](https://github.com/ericwanderlust/hell-creek/releases/download/v4.8/Tyrannosaurus-V4.8-Chs.mp4)

[![Dawn at Hell Creek: click the image to open the English V4.8 video](./cover.jpg)](https://github.com/ericwanderlust/hell-creek/releases/download/v4.8/Tyrannosaurus-V4.8-Eng.mp4)

[Field notes](https://ericwanderlust.github.io/hell-creek/field-notes.html?lang=en) · [V4.8 release and offline HTML](https://github.com/ericwanderlust/hell-creek/releases/tag/v4.8) · [中文 README](./README.zh-CN.md)

## Try this first

- Tap the water in front of the T. rex. Watch the eye turn before the neck follows.
- Pause the gait and try the [jaw](https://ericwanderlust.github.io/hell-creek/?lang=en#jaw), [head turn](https://ericwanderlust.github.io/hell-creek/?lang=en#neck) and [forelimb flexion](https://ericwanderlust.github.io/hell-creek/?lang=en#flexor) independently.
- Open the [V4.8 calf study](https://ericwanderlust.github.io/hell-creek/?lang=en#calf), slow the step and follow the two tendon paths past the ankle.

## From fossil evidence to the browser

1. **Collect the evidence.** Start with [adult specimen measurements](https://doi.org/10.1371/journal.pone.0026037), [published skeletal meshes](https://doi.org/10.6084/m9.figshare.2008977) and the [Hell Creek trackway](https://researchonline.ljmu.ac.uk/id/eprint/29394/). Use comparative anatomy to locate muscle attachments and [fossil skin impressions](https://doi.org/10.1098/rsbl.2017.0092) to guide the surface. The skeleton is a composite, not a scan of one intact animal.
2. **Build anatomy that can move.** Scale and align the bones, rearticulate the joints, then lay out the muscle and tendon paths. In Three.js, 104 rig controls and 51 deformation channels drive the model. The jaw, head and forelimb can move separately even with the gait paused.
3. **Turn a trackway into a step.** Use the footprint spacing as a starting point. Choose a 3.79 m stride for the walk, animate the body passing over the supporting foot, then stage the splash and the toe push-off. For the skin, use deforming scale geometry close up and shader detail farther away. We used GPT‑6.3 Astra in Codex to iterate from natural-language briefs, inspect rendered motion and revise.
4. **Check the animation against itself.** Sample the middle toes at 1,000 Hz and use an independent Rust program to reconstruct footfalls from position and time. Check that the outer calf muscle and deep toe flexor remain separate across 477 sampled poses. These checks describe the digital model. They do not establish the real animal’s gait, muscle forces or speed.

The sections below explain the stride and implementation in more detail. The [interactive field notes](https://ericwanderlust.github.io/hell-creek/field-notes.html?lang=en) let you compare the gait frames and anatomical layers yourself.

## The researchers behind the reconstruction

A shout-out to the palaeontologists and biomechanists whose published work made this project possible. They gave us measurements and anatomical evidence to work from. What you see moving in the browser is our interpretation, not a result they reviewed or endorsed.

- **Peter Falkingham and colleagues** [documented the Hell Creek trackway](https://researchonline.ljmu.ac.uk/id/eprint/29394/) that helped us choose the spacing of the walking steps.
- **John R. Hutchinson and colleagues** [published specimen-based body and limb measurements](https://doi.org/10.1371/journal.pone.0026037) that helped us set the proportions of the composite skeleton. **William Sellers and Stu Pond** [shared the skeletal meshes](https://doi.org/10.6084/m9.figshare.2008977) we adapted.
- **Matthew T. Carrano and John R. Hutchinson** [reconstructed the hindlimb musculature](https://doi.org/10.1002/jmor.10018). Their work helped us place the leg muscles and their attachments. **Casey M. Holliday** [guided the jaw anatomy](https://doi.org/10.1002/ar.20982), and **Eric Snively and Anthony P. Russell** [informed the neck muscle layout](https://doi.org/10.1002/ar.20563).
- **Phil R. Bell and colleagues** [described fossil skin impressions](https://doi.org/10.1098/rsbl.2017.0092) that informed our scale treatment. The full-body pattern and colour are our choices.

## Why this stride?

We began with fossil measurements, muscle reconstructions and a short [trackway from the Hell Creek Formation](https://doi.org/10.1080/02724634.2026.2706201). The likely trackmaker was an adult tyrannosaur. One stride spans roughly four metres. We chose a 3.79 m stride at 5.7 km/h. A variable-height pendulum guides the body over the supporting foot. The foot breaks the surface, then presses a print into the bed. Water and sediment respond at different times.

For the jog and sprint we asked how the legs could change pace while one foot always stays down. A [bone stress analysis](https://pubmed.ncbi.nlm.nih.gov/28740745/) raised concerns about high speeds. A [2023 conference abstract](https://vertpaleo.org/wp-content/uploads/2023/10/2023_SVP_Program-Final-10032023.pdf#page=431) explored grounded running. We chose 5.4 m/s for the faster animation. The hip drops about 9 cm after touchdown. The trailing leg folds and the toes draw in as the foot swings forward.

| Gait | Speed | Stride | Overlap per step |
| --- | ---: | ---: | ---: |
| Walk | 5.7 km/h | 3.79 m | 143 ms |
| Jog | 12.8 km/h | 3.79 m | 29 ms |
| Sprint | 19.4 km/h | 4.67 m | 8 ms |

## How it works

We fitted a composite skeleton using [adult measurements](https://doi.org/10.1371/journal.pone.0026037) and built a continuous surface around it. Three.js drives 104 weighted rig controls. Changes in muscle span, joint angle and support drive 51 deformation channels. At close range, 42,111 pieces of raised geometry follow the skin. Each represents a scale or a cluster. In the wide shot, a shader preserves variations in local tilt and gloss as the [tiny scales](https://pmc.ncbi.nlm.nih.gov/articles/PMC5493735/) fall below pixel size.

Each sole has a central pad and three weight-bearing toes. As the foot takes weight, the contact area grows. On the way out, the two side toes lift ahead of the middle toe. Select a footprint in the foot view to follow one side. Gold marks actual contact in the animation. It does not measure pressure.

We tracked the skin under each middle toe at 1,000 samples per second. A separate Rust program reconstructed footfalls from positions and times alone. The swing toe rose about 22 cm in the jog and 32 cm in the sprint. These measurements describe the animation. The browser runs the scene with JavaScript and GLSL.

In the [calf study](./index.html?lang=en#calf), follow the two tendons past the ankle. Only the deep flexor reaches toe III. Press **U** for 28 paired groups. Open the [jaw study](./index.html?lang=en#jaw) to see the depressor shorten as a closer lengthens. In the [neck study](./index.html?lang=en#neck), turn the head and compare the left and right paths. You can move both joints with a step paused. In the [forearm study](./index.html?lang=en#flexor), flex the fingers to follow a tendon around the wrist and into digit II. **5** opens the [tail](./index.html?lang=en#tail).

We used [jaw attachment sites](https://doi.org/10.1002/ar.20982), [tyrannosaur neck anatomy](https://doi.org/10.1002/ar.20563) and [hindlimb reconstructions](https://doi.org/10.1002/jmor.10018) to place landmarks. All 76 paths share one mesh. A shader draws fibre detail. The percentage compares the length of a path, including tendon, with its neutral length. Shortening and lengthening compare successive poses. These measurements cannot tell us muscle force.

We reconstructed the distal carpal using the [joint diagram of BHI 6230](https://zenodo.org/records/3942835). The reduced third metacarpal sits inside the palm. In the [hand view](./index.html?lang=en#hands), compare bone, clay and skin. Flexing the resting hand displaces the two claw tips by 6.0 and 10.4 cm relative to the palm. The range is inferred.

## Explore

Drag to orbit. Scroll or pinch to zoom. Sound starts muted. Choose nature for ambience and footsteps. Only the music option fetches the score. With reduced motion enabled, press Play to start.

Click **Chs** to switch to Simplified Chinese. Choose **Eng** to return. The scene and field notes carry the current language in their links.

| Key | Action |
| --- | --- |
| Space / W | Pause time / halt or walk |
| J / S | Jog / sprint, press the same key again to walk |
| V | Quarter speed with sole contact patches |
| T / R | Startle the birds / call |
| 0 / C / B | Body / head / feet |
| G / U / L / M | Skeleton / muscles / clay / wireframe |
| A / ← → | Anatomy notes / previous and next |
| H / F / I | Hide controls / full screen / sources |
| 4 | Open the hand view and try flexion |
| . | Pause and advance 1/60 s |

The live scene requires WebGL 2. Native gzip decompression is preferred; a bundled inflate-only fallback handles browsers without DecompressionStream. If the live scene cannot start, the field notes remain available. The field notes include a stride player, a four-layer anatomical comparison, a lighting slider and the research behind the work. Both are available in English and Chinese.

## Limits

The composite draws on several specimens. The two running gaits and optional filaments are hypotheses. Colour and calls are artistic choices. The animation approximates soft tissue and balance. Some internal skeletal elements overlap. The model does not solve for muscle forces or bone stress.

## Credits

Skeletal meshes adapted from William Sellers and Stu Pond, [Kinect controlled dinosaur simulations for education and public outreach](https://doi.org/10.6084/m9.figshare.2008977), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We scaled, registered and simplified the meshes, mirrored limbs, rearticulated joints and modelled new teeth.

Acknowledgment to Stu Pond and the NERC 50th Anniversary Summer of Science.

Three.js r187 is distributed under the MIT licence. The score *The Ford* uses [VSCO 2 CE](https://versilian-studios.com/vsco-community/) instruments. Joseph Sardin recorded the water sounds on BigSoundBank ([0690](https://bigsoundbank.com/shoes-in-the-water-s0690.html), [1519](https://bigsoundbank.com/splash-big-1-s1519.html), [1529](https://bigsoundbank.com/splash-small-1-s1529.html)). The instrument samples and water recordings are CC0.
