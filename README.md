# SketchMonkey Design Studio for Claude

![SketchMonkey](.claude-plugin/icon.png)

Turn line work into studio design sketches inside Claude. Draw in the chat or drop in a drawing you already have, and SketchMonkey returns a finished sketch that keeps your silhouette and proportions.

## What you can do

| Ask for | What you get |
|---|---|
| "Open the sketch pad" | A pad in the conversation to draw on or drop a drawing onto |
| "Marker render my chair drawing" | The drawing shaded with marker and white highlights on warm grey paper |
| "Try it in blueprint" | The same drawing in another finish: pencil, dark studio or blueprint |

## Get started

1. Add **SketchMonkey Design Studio** from the plugin directory (**Customize → Plugins** in the Claude app).
2. Open the plugin's **Connectors** tab and select **Connect**. The free allowance needs no sign-in.
3. Say "open the sketch pad".

A picture attached to the chat cannot be passed to the connector, so add your drawing through the sketch pad.

## Use it in Cursor and VS Code

[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=sketchmonkey&config=eyJ1cmwiOiAiaHR0cHM6Ly9za2V0Y2htb25rZXktbmV1cmFsZGVlcG5ldC5vbi5hZGFwdGl2ZS5haS9hcGkvbWNwL3NrZXRjaCJ9) [![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-007ACC?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=sketchmonkey&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//sketchmonkey-neuraldeepnet.on.adaptive.ai/api/mcp/sketch%22%7D)

Server address for any other MCP app: `https://sketchmonkey-neuraldeepnet.on.adaptive.ai/api/mcp/sketch`

## What the plugin runs and sends

This plugin contains no executable code: one skill and one remote connector at `https://sketchmonkey-neuraldeepnet.on.adaptive.ai/api/mcp/sketch`, operated by Neural Deep Network Ltd.

SketchMonkey uses an AI image model to render the drawing you provide. It needs a drawing and does not make images from words alone. When you select **Render**, your drawing, the subject you typed and the finish are sent to SketchMonkey, and the finished sketch is stored on its image server. Sketches made without a paid plan carry a small SketchMonkey watermark, and a daily allowance applies. Do not submit drawings of real people or sensitive personal data.

| Tool | What it does | Changes data |
|---|---|---|
| `open_sketch_pad` | Shows the sketch pad | No |
| `render_line_work` | Renders a drawing as a studio sketch | Creates |
| `get_job` | Checks a render | No |

Sketches are design concepts, not engineering drawings or certified CAD.

## Privacy, support and licence

[Privacy policy](https://www.sketchmonkey.design/privacy) · [Terms](https://www.sketchmonkey.design/terms) · [Support](https://www.sketchmonkey.design/support) · [3d@neuraldeep.net](mailto:3d@neuraldeep.net)

The files in this plugin are open source under the [MIT License](LICENSE).
