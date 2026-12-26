# SketchMonkey Design Studio for Claude

![SketchMonkey](.claude-plugin/icon.png)

SketchMonkey Design Studio 1.4.0 brings guided product design into Claude. Describe a product or start from an idea, and Claude works with your SketchMonkey account to take it from brief to launch: explore five design directions, review designs like a studio lead, build colour-material-finish boards, prepare design-intent briefs for engineering, save your brand rules and lay out editable launch campaigns. Everything is guided in plain language, so you don't need design software or design training.

## After the studio overhaul

Choose Industry Pro, Casual Explorer or Adapt as we go when guidance helps. Start with fixed constraints and proportions, then style, part-specific CMF and details. Use `/sketchmonkey:one-studio` to continue hands-on sketching, reshaping and presentation in [One Studio](https://www.sketchmonkey.design/studio). The browser-local sheet is separate from your connected account projects. Its picture export is not CAD.

This edition keeps the existing 10-tool Studio connector for directions, brand rules and layouts. Website drawing controls, cloud image/video generation and the separate Sketch Pad are not silently added to that connection.

## What you can do

| Ask for | Skill | What you get |
|---|---|---|
| "What can SketchMonkey do for my product?" | `/sketchmonkey:studio` | A friendly start that points you to the right workflow |
| "Show me five directions for a desk lamp" | `/sketchmonkey:explore-concepts` | Five design directions side by side, then the favourite written up as a clear direction |
| "Give me three colourways for my headphones" | `/sketchmonkey:cmf-board` | Part-by-part colour, material and finish options, saved as an editable CMF sheet |
| "Make a launch campaign for my product" | `/sketchmonkey:campaign` | Poster, square, story and banner layouts with real copy, editable afterwards |
| "Set up our brand colours and voice" | `/sketchmonkey:brand-kit` | Saved brand rules, on-brand headline options and typography alternatives |
| "Take my kettle idea all the way to launch" | `/sketchmonkey:design-program` | A phased studio program with checkpoints and a design log |
| "Critique this concept before the client sees it" | `/sketchmonkey:design-review` | A focused studio crit with the top three changes |
| "Get this ready for a manufacturer" | `/sketchmonkey:engineering-handoff` | A design-intent brief: dimensions, parts, materials, processes and open questions |

You don't have to type the commands. Ask in your own words and Claude picks the right workflow.

## Get started

1. **Add the plugin**
   - **Claude app (web, desktop, mobile):** open **Customize → Plugins** and add SketchMonkey Design Studio from the plugin directory.
   - **Claude Code:** open the plugin directory with Claude Code's plugin manager and add SketchMonkey Design Studio there. Claude Code's own [plugin guide](https://code.claude.com/docs/en/plugins/install) explains how.
2. **Connect your SketchMonkey account**
   - **Claude app:** open the plugin's **Connectors** tab, select **Connect**, sign in to SketchMonkey and approve access.
   - **Claude Code:** use `/mcp`, choose the SketchMonkey server from this plugin and select **Authenticate**.
3. **Try a prompt**
   - "Explore five design directions for a compact recycled-aluminium desk lamp."
   - "Give me three colourways for my ceramic pour-over dripper with a walnut base."
   - "Make square and story launch layouts for it, with the headline 'Slow coffee, done right'."

You need a SketchMonkey account; sign up at [sketchmonkey.design](https://www.sketchmonkey.design).


## Use SketchMonkey in Cursor and VS Code

The same SketchMonkey connector works in other MCP apps. Select a button to add it, then sign in when the app asks.

[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=sketchmonkey&config=eyJ1cmwiOiAiaHR0cHM6Ly9za2V0Y2htb25rZXktbmV1cmFsZGVlcG5ldC5vbi5hZGFwdGl2ZS5haS9hcGkvbWNwL3N0dWRpbyJ9) [![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-007ACC?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=sketchmonkey&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//sketchmonkey-neuraldeepnet.on.adaptive.ai/api/mcp/studio%22%7D)

Server address for any other MCP app: `https://sketchmonkey-neuraldeepnet.on.adaptive.ai/api/mcp/studio`

## Good to know

- **Words, palettes and layouts.** This plugin works with design directions, colour-material-finish tables, brand rules and typographic campaign layouts. It doesn't create images or videos.
- **Exports.** Campaign and CMF layouts are saved in your SketchMonkey project, where you can open and export them. The plugin doesn't produce PNG or PDF files itself.
- **Plans.** Plans and billing are managed only on the SketchMonkey website; this plugin never asks for payment details.
- **Concepts, not engineering.** Design directions, material suggestions and design-intent briefs are design proposals, not certified CAD, engineering analysis, print-ready artwork, measured drawings, safety or type approval, or manufacturing approval.

## What the plugin runs and sends

This plugin contains no executable code. It has two parts:

- **Skills:** written instructions that guide Claude through each workflow.
- **One remote connector:** SketchMonkey's design-studio MCP server at `https://sketchmonkey-neuraldeepnet.on.adaptive.ai/api/mcp/studio`, operated by Neural Deep Network Ltd. It offers only the direction, brand and layout tools; it has no image or video generation tools. Claude connects to it only after you sign in with OAuth 2.1 (PKCE), granting the scopes `account:read`, `creative:read` and `creative:write`.

When you use the plugin, Claude sends SketchMonkey the design briefs, project names, brand rules, copy and layout edits needed for your request. SketchMonkey stores your projects, brand rules and layouts in your account. SketchMonkey rejects sensitive personal data such as identity documents, health records, payment card numbers, credentials and real-person biometric data. Operational connector logs keep only the tool name, status, duration, an error code and a pseudonymous network hash, and are deleted after 24 hours.

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `get_account_status` | Shows the connected account and plan | No |
| `enhance_prompt` | Suggests colour, material and finish language for a product | No |
| `generate_directions` | Compiles five design directions from a brief | No |
| `inspect_artboard` | Reads a layout's text, style and layers | No |
| `generate_variants` | Suggests copy or typography alternatives for a layout | No |
| `create_project` | Creates a design project | Creates |
| `create_campaign` | Creates campaign layouts in a project | Creates |
| `select_direction` | Sets a project's design direction | Overwrites |
| `apply_brand_dna` | Saves brand rules to a project and checks copy | Overwrites |
| `edit_artboard` | Edits a layout's text, font, alignment or accent colour | Overwrites |

## Privacy policy

SketchMonkey's privacy policy is at [sketchmonkey.design/privacy](https://www.sketchmonkey.design/privacy) and its terms are at [sketchmonkey.design/terms](https://www.sketchmonkey.design/terms). It covers what SketchMonkey collects, how it's used and stored, sharing with third parties, retention and how to contact Neural Deep Network Ltd.

## Support

Visit [sketchmonkey.design/support](https://www.sketchmonkey.design/support) or email [3d@neuraldeep.net](mailto:3d@neuraldeep.net). You can disconnect Claude at any time from SketchMonkey's connections page or from the plugin's Connectors tab.

## License

The skills and files in this plugin are open source under the [MIT License](LICENSE); you're welcome to adapt them. Using the SketchMonkey service itself is governed by the [SketchMonkey Terms of Service](https://www.sketchmonkey.design/terms).

Contributions are welcome: open an issue or pull request on [GitHub](https://github.com/NeuralDEEPnet/sketchmonkey-claude-plugin).
