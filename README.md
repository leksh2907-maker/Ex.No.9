# Ex. No. 9 – Exploration of Prompting Techniques for Video Generation

**Date:** 08/12/2026  
**Register No.:** 212224040015

## Aim
To explore prompting techniques for generating images and videos with AI models, and demonstrate how simple and detailed prompts influence visual quality, coherence, and style.

## Note on the Experiment Setup
No original video was attached. This report therefore uses an illustrative mountain-river sunset scene instead of claiming to reproduce a supplied video. To compare prompt detail visually, one still image was generated from a simple prompt and one from a detailed prompt. One detailed-prompt video sample was also generated and inspected. The report does not claim a direct video-to-video comparison between simple and detailed prompts.

## Tools Used
- Manus AI image-generation tool for the simple-prompt and detailed-prompt still images.
- MiniMax H3 text-to-video model for one five-second video sample.
- FFmpeg and ffprobe for extracting a preview frame and checking video properties.

## Procedure
1. Select a consistent subject: a mountain river valley at sunset.
2. Write a short basic prompt describing only the subject and setting.
3. Refine the prompt with composition, colors, lighting, style, and scene details.
4. Generate a still image using the simple prompt and another using the detailed prompt.
5. Create one video using the detailed prompt, including visible action and camera direction.
6. Inspect the generated images and video, noting subject, composition, style, motion, and consistency.
7. Record similarities, differences, and limitations.

## Prompts Used

### Basic Prompt
> A sunset over mountains and a river.

### Detailed Still-Image Prompt
> Wide cinematic storybook digital painting of a calm alpine river valley at sunset. The river begins in the lower center foreground and winds into the center distance, reflecting coral pink and golden light. A prominent violet mountain peak stands just right of center, with layered lavender and indigo ridges on both sides. A small pale sun sits low left of center beneath soft pink clouds in a warm apricot-gold sky. Dark evergreen trees line the right riverbank; rounded rocks and golden grasses frame the foreground. Atmospheric perspective, painterly brush texture, warm sunset highlights against cool purple shadows, serene mood, balanced wide composition, no people, buildings, text, or watermark.

### Detailed Video Prompt
> A single continuous cinematic storybook-style shot of a peaceful alpine river valley at sunset. The camera makes a very slow forward push from a rocky, grass-framed riverbank toward the winding reflective river and layered violet mountains. A small golden sun hangs low just left of center; soft pink clouds drift subtly across an apricot sky. The river surface ripples gently and carries shimmering coral and gold reflections. Dark evergreen trees on the right bank remain steady, with warm light on the foreground grasses and cool indigo shadows in the mountains. Maintain the same composition and painterly texture throughout; calm, coherent, natural motion, no scene cuts, no people, no buildings, no text.

## Generated Still Images

### Simple Prompt Result
<img width="2816" height="1584" alt="ex9_simple_prompt_image" src="https://github.com/user-attachments/assets/d27ec00a-bcac-4b6e-ae92-dc03d0553b6b" />

### Detailed Prompt Result
<img width="2816" height="1584" alt="ex9_detailed_prompt_image" src="https://github.com/user-attachments/assets/7170966b-c7c2-47c9-93c2-7722866be3de" />


## Generated Video Sample


https://github.com/user-attachments/assets/8ed75167-bf6d-4ad0-bfd7-54b7501e5038









## Preview of Video Sample

![Preview frame from the detailed-prompt video](https://private-us-east-1.manuscdn.com/sessionFile/JO0cOSFs9vJRV4FnJY0aWx/sandbox/814e4jlZ4lfvblzS2Av9ya-images_1796724557307_na1fn_L2hvbWUvdWJ1bnR1L0V4OV9HaXRIdWJfU3VibWlzc2lvbi9leDlfdmlkZW9fcHJldmlldw.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvSk8wY09TRnM5dkpSVjRGbkpZMGFXeC9zYW5kYm94LzgxNGU0amxaNGxmdmJselMyQXY5eWEtaW1hZ2VzXzE3OTY3MjQ1NTczMDdfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwwVjRPVjlIYVhSSWRXSmZVM1ZpYldsemMybHZiaTlsZURsZmRtbGtaVzlmY0hKbGRtbGxkdy5wbmciLCJDb25kaXRpb24iOnsiRGF0ZUxlc3NUaGFuIjp7IkFXUzpFcG9jaFRpbWUiOjE3OTg3NjE2MDB9fX1dfQ__&Key-Pair-Id=K2QY5QTL8JSY6C&Signature=MEQCIBB3a~of2vsvvKneVU8oR924-vmIBx7ISWO5aBEfu7ycAiBvtU0MgBVnaaVRGyfeHA0l~Zsmx2wSm32JVqBjjI-zlA__)


## Comparison Report

| Feature | Simple-prompt image | Detailed-prompt image | Detailed-prompt video observation |
|---|---|---|---|
| Subject | Sunset, mountains, and river are present | Valley, winding river, mountain peak, evergreens, foreground rocks and grasses are specified | A river valley, layered mountains, trees, rocks, and sunset are visible |
| Composition | Broad, realistic landscape with few placement constraints | Clearer river path, central valley, right-of-center peak, and foreground framing | Wide, steady composition; model used a stationary viewpoint rather than the requested slow push-in |
| Color and style | Naturalistic golden light and dark mountain silhouettes | Pink-gold sky, violet ridges, painterly storybook style | Warm sunset against cool shadows; slightly stylized digital-art appearance |
| Motion / coherence | Not applicable to still image | Not applicable to still image | River ripples and reflections move; clouds and grasses shift subtly; scene remains visually consistent with no abrupt cuts |

### Observations
The simple prompt produced a recognizable sunset mountain-and-river scene but left the style and placement open; the result is more naturalistic. Adding exact locations, colors, foreground details, and painterly style produced a more controlled still image with stronger visual specificity. The detailed video stayed coherent and showed gentle environmental motion, but it did not perform the requested forward camera push. This shows that detailed prompts can guide style and scene content, while specific motion instructions may still be interpreted differently by the model.

Because only one video was generated for this experiment, a measured simple-versus-detailed video comparison was not performed. The still-image pair illustrates prompt specificity, while the single video provides an observed detailed-prompt example.

## Conclusion
Prompt structure affects how much control the model has over subject details, composition, palette, and style. Detailed prompts made the still-image result more specific and the video scene coherent, but the intended camera movement was not fully followed. Comparing video prompt structures rigorously would require generating and evaluating multiple videos under otherwise consistent conditions.

## Result
Simple and detailed prompts were tested with still images, and one detailed-prompt video sample was generated and inspected.  
The detailed prompt improved scene and style specificity; the video remained coherent but did not fully follow the requested camera movement.
