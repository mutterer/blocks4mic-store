# Blocks4Mic Store

Reusable blocks for [Blocks4Mic](https://github.com/mutterer/blocks4mic), the Fiji plugin for visual microscopy workflows.

Open the **Store** category in Blocks4Mic to browse available blocks by category, search their titles/authors/descriptions, review their code, and add one to your workspace. Before import, a security dialog warns that blocks contain arbitrary unsandboxed code which can access files, the network, and connected hardware when run. Confirm with **Add block**, or choose **Cancel** to leave the canvas unchanged. Imported blocks are editable and are saved with the workflow. Importing does not execute code. A network connection is needed to browse or refresh the catalogue; saved workflows keep their imported code and do not need the store to run.

## Available blocks

| Category | Block | Input | Output |
| --- | --- | --- | --- |
| Image processing / Fiji | [Find Maxima](image-processing/fiji/find-maxima.json) | Current image; bright spots on a dark background | `results` JSON: pixel positions, object count, `coordinate_system: image_pixels` |
| Image processing / Python | [Object detection](image-processing/python/object-detection.json) | Current 2D intensity image | `result`: pixel positions, areas, object count; mask as `image` |

Use **get result key → positions** after either block. Converting pixel positions into stage positions requires the acquisition's Micro-Manager pixel-size and affine calibration. Adding a block or reading results does not move the stage.

Both processing blocks use Blocks4Mic's internal 60-second timeout. Acquisition is a separate block; these entries contain only the processing block.

## Repository layout

Folders define categories automatically. No catalogue or index file needs to be maintained:

```text
image-processing/
  fiji/
    find-maxima.json
  python/
    object-detection.json
```

The browser reads `.json` block entries recursively from the `main` branch. Category labels come from the parent folders. Each refresh reads a single repository revision. Invalid entries are skipped and reported in the browser.

## Add a block

Create a JSON file in the category folder where it should appear. Use a unique `id` and include:

```json
{
  "schema_version": 1,
  "id": "python-example",
  "title": "Example measurement",
  "author": "Your name",
  "description": "Describe what this block does and which image input it expects.",
  "version": "1.0.0",
  "block": {
    "type": "python_processing",
    "fields": {"LABEL": "Example measurement"},
    "extraState": {"code": "result = {\"mean\": float(image.mean())}\n"}
  }
}
```

- `schema_version`: currently `1`.
- `id`: stable, globally unique identifier; keep it when updating a block.
- `title`, `author`, `description`: nonempty text displayed in the browser.
- `version`: version string for the block, independent of Blocks4Mic's version.
- `block`: one serialized Blockly block, not a workflow or experiment head. It may have supported input blocks but must not have a top-level `next` chain. The block type must exist in the user's Blocks4Mic version.

For Fiji use `type: fiji_processing`. Its macro must assign a JSON object string to lowercase plural `results`. Python uses `type: python_processing` and assigns a JSON-compatible dictionary to singular `result`. Keep processing code in `extraState.code`; the label is in `fields.LABEL`. Do not include an acquisition block, workspace IDs, or a timeout field.

Describe required image dimensions, calibration, parameters to edit, and outputs in the description or code comments. All files needed by a processing block should be embedded in its JSON code or documented as requirements; files next to a JSON entry are not automatically installed. Imported code runs only when its block is executed in a workflow.

Blocks4Mic preserves the entry's metadata and source path in the imported block's serialized data. A later store update does not silently change code already saved in a workflow; import the new version explicitly.

## License

[BSD-2-Clause](LICENSE). Contributions should retain their author and license information.
