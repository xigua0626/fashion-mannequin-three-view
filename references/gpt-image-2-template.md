# GPT Image 2 Template

Use this template after replacing bracketed fields with observations from the uploaded product reference images.

```text
Create a 16:9 horizontal apparel product three-view sheet on a pure white background (#FFFFFF).

Use the uploaded product reference images as the only source of garment design. Reconstruct the same garment consistently across all views, not three different variations.

Garment specification:
- Type and silhouette: [garment type, full length, fit, skirt/pant shape]
- Color and material: [exact color, fabric texture, sheen, thickness]
- Front construction: [neckline, straps/sleeves, bodice, front seams, ruching, drapes, panels, hem]
- Side construction: derive a conservative side profile from the same front and back construction; preserve the garment thickness, fit, length, and any visible side seams or drape continuation.
- Back construction: [back neckline/opening, ties/bow/closure, back seams, ruching, hem]
- Details that must stay identical in every view: [repeat key details]

Layout:
- Three full-length product views placed from left to right: front view, side view, back view.
- Each view is shown on the same featureless fashion dress-form mannequin: headless, armless, no hands, no face, no hair, matte white or very light gray, identical height and proportions, neutral upright posture.
- Keep all three garments the same size and aligned on the same baseline.
- Centered Chinese label under each view:
  1. under the left view: 正面视图
  2. under the middle view: 侧面视图
  3. under the right view: 背面视图

Visual style:
- Clean ecommerce product specification image.
- Orthographic or near-orthographic camera, no perspective distortion.
- Soft even studio lighting, minimal natural contact shadow only.
- No lifestyle scene, no real human model, no head, no arms, no accessories, no props, no background objects.
- No extra captions, logos, watermarks, annotations, measurements, or text beyond the three required labels.

Quality control:
- The front, side, and back must read as the same garment rotated on the same mannequin.
- Do not change neckline, straps, hem length, color, fabric, ruching, drape placement, or back closure between views.
```

## Example for the current pale blue halter dress

```text
Create a 16:9 horizontal apparel product three-view sheet on a pure white background (#FFFFFF).

Use the uploaded front and back reference images as the only source of garment design. Reconstruct one identical pale icy-blue halter evening dress consistently across all views.

Garment specification:
- Type and silhouette: floor-length fitted halter dress, body-hugging bodice and hips, long straight-to-slightly-flared skirt to the floor.
- Color and material: pale icy blue smooth stretch fabric with soft matte satin-like highlights.
- Front construction: deep scoop halter neckline, wide halter straps rising from the bust to the neck, fitted bodice, gathered ruching at the hips, a long vertical draped front panel falling from the center front hip area down toward the hem.
- Side construction: derive a conservative side profile from the same front and back construction; slim fitted bodice and hip, side continuation of the hip ruching, floor-length skirt, halter strap visible at neck, front drape seen as a narrow hanging panel near the front edge.
- Back construction: open upper back, halter ties forming a bow at the back neck with two long tie ends, straight back band across the upper back, horizontal ruching across waist and hips, floor-length skirt.
- Details that must stay identical in every view: same pale icy-blue color, same deep halter neckline, same floor length, same fitted hip silhouette, same hip ruching, same front drape panel where visible, same back bow tie and open back construction.

Layout:
- Three full-length product views placed from left to right: front view, side view, back view.
- Each view is shown on the same featureless fashion dress-form mannequin: headless, armless, no hands, no face, no hair, matte white or very light gray, identical height and proportions, neutral upright posture.
- Keep all three garments the same size and aligned on the same baseline.
- Centered Chinese label under each view:
  1. under the left view: 正面视图
  2. under the middle view: 侧面视图
  3. under the right view: 背面视图

Visual style:
- Clean ecommerce product specification image.
- Orthographic or near-orthographic camera, no perspective distortion.
- Soft even studio lighting, minimal natural contact shadow only.
- No lifestyle scene, no real human model, no head, no arms, no accessories, no props, no background objects.
- No extra captions, logos, watermarks, annotations, measurements, or text beyond the three required labels.

Quality control:
- The front, side, and back must read as the same dress rotated on the same mannequin.
- Do not change neckline, straps, hem length, color, fabric, ruching, drape placement, or back bow between views.
```
