# Create plant icons

The AuraLinc dashboard shows plants as icons in My plants and Growing plans.
We welcome icon submissions from the community. Why not make an icon for a plant you grow?

## How icons are used

- The operator bundles submitted SVGs into an icon font (`auralinc-icons`) and adds it to the dashboard.
- Each icon gets a lowercase **key** (for example `tomato`) that is assigned to a plant type.
- On the dashboard, icons are shown in a single color at about 36–96 px.

## SVG specification

| Item | Specification |
| --- | --- |
| Format | SVG (one icon per file) |
| Canvas | Square, `viewBox="0 0 24 24"` |
| Color | Single color (black `#000000`). No gradients, transparency, or multiple colors |
| Shapes | Draw with filled paths. Convert strokes to outlines |
| Structure | Combine into a single `<path>` where possible. No `<image>`, `<text>`, clipping, masks, or filters |
| Padding | Leave about 1–2 units of padding on each side |
| File name | Same as the key, in lowercase kebab-case (for example `sweet-potato.svg`), 32 characters or fewer |
| License | Your own work that you can provide under CC BY 4.0 |

Tip: keep it a simple silhouette with little detail so the shape is recognizable at small sizes.

### Example SVG

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
  <path d="M12 3c-1.5 2-4 3-4 6a4 4 0 0 0 8 0c0-3-2.5-4-4-6zm0 9a2 2 0 1 1 0-4 2 2 0 0 1 0 4zM11 15h2v6h-2z"/>
</svg>
```

### Tips for making icons

- You can use [Inkscape](https://inkscape.org/) (free), Illustrator, Figma, and similar tools.
- If you drew with strokes, convert them to paths (outline the strokes) and combine all shapes before exporting.
- Open the exported file in a text editor and remove extra metadata and `style` attributes to be safe.

## How to submit

1. Open the [Community plaza](/en/community/) (GitHub Discussions)
2. Start a new discussion titled "Plant icon: (plant name)"
3. Write the following and attach the SVG file (if GitHub will not accept the SVG directly, put it in a ZIP)

```text
Plant name: Sweet potato
Key: sweet-potato
Category: Root vegetable (fruit vegetable / leaf vegetable / root vegetable / flower & ornamental / other)
Comment: A design combining the leaves and the tuber
License: Provided under CC BY 4.0
```

4. The operator reviews it and may ask for changes
5. Accepted icons are added to the dashboard in the next icon update

## Existing icons

The following keys already exist. Alternative designs for the same plants and icons for new plants are welcome.

| Category | Keys |
| --- | --- |
| Fruit vegetables | `tomato`, `sweet-pepper`, `chili-pepper`, `eggplant`, `cucumber`, `pumpkin`, `peapod`, `strowberry`, `watermeron`, `meron` |
| Leaf vegetables | `cabbage`, `lettuce`, `spinach`, `broccoli`, `asparagus`, `coriander`, `onion`, `garic` |
| Root vegetables | `carrot`, `potato`, `yam` |
| Fruit trees | `apple`, `apple-seed`, `blueberrie`, `avocado` |
| Mushrooms | `mushroom`, `shiitake`, `maitake` |
| Flowers & ornamentals | `flower`, `tulip`, `daffodil`, `trillium` |
| Other | `leaf`, `sprout` |

::: info
Some keys (`strowberry`, `watermeron`, `meron`, `garic`, `blueberrie`) keep this spelling for compatibility with existing data.
:::
