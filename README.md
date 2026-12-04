# F5 BIG-IP FAST/AS3 - Visual Template Builder

Build, validate and export **F5 BIG-IP FAST** templates by drag and drop, without hand-writing YAML.

The builder draws a FAST template as a canvas of blocks (virtual servers, pools, monitors, profiles, certificates, policies and more). Blocks are connected by "cables", so references such as a virtual server using a pool are visible at a glance. Each block's settings can be exposed as form fields for the people who deploy the template.

## Tested with

- F5 BIG-IP TMOS 17.5.1
- f5-appsvcs-templates-1.27.0-1
- f5-appsvcs-3.57.0-13

## Features

- **Visual canvas** – drag blocks from the palette, connect them, and arrange them in LTM order.
- **Inspector** – edit block and template settings, and choose which settings become form fields.
- **Live checks** – warnings and info messages for common FAST pitfalls (escaping, TLS 1.3 cipher groups, info fields, AS3 references).
- **Form preview** – see the input form that users of the template will get.
- **Outputs** – the FAST template (YAML), the rendered AS3 declaration (JSON), and a `.zip` template set ready to import into BIG-IP FAST.
- **Import** – load an existing template set (`.zip`) and continue editing it.
- **Projects** – save and reopen work in progress as a project file.
- **Starting points** – begin from a built-in F5 FAST template or from an empty canvas.
- **Undo / redo**.
- **Single file, no install** – one HTML file that runs in any modern browser, offline. No external scripts, fonts or network calls; a strict Content-Security-Policy enforces this.

## Screenshots

**Canvas and inspector** – blocks connected by cables; selecting a block shows its settings:

![Canvas overview](docs/screens/01-canvas-overview.png)

![Block selected](docs/screens/02-block-selected-inspector.png)

**Checks** – validation result with warnings and info messages:

![Checks](docs/screens/05-checks.png)

**Outputs** – the generated FAST template (YAML) and the rendered AS3 declaration:

![FAST template YAML](docs/screens/08-fast-template-yaml.png)

![Rendered AS3](docs/screens/09-rendered-as3.png)

**Built-in templates** – the FAST template set built into the builder, each marked as validated:

![F5 built-in templates](docs/screens/10-builtin-templates-top.png)

**Export** – sets the zip file name, version and template name that FAST will use:

![Export template set](docs/screens/12-export-dialog.png)

**Form preview window** – the form the operator sees in FAST, in its own window:

![Form preview window](docs/screens/14-form-preview-window.png)

All screenshots are at 2x resolution. The full set of feature screenshots, including scrolled and narrow-window views, is in [`docs/screens/`](docs/screens/).

## Quick start

1. Download `F5-BIG-IP-FAST-AS3-Visual-Template-Builder.html` from the [latest release](../../releases/latest), or use the copy in this repository.
2. Open it in a current browser (Edge, Chrome, Firefox).
3. Pick a starting point from **Start from…**, or drag blocks from the left palette onto the canvas.
4. Check the status bar for warnings, then review **FAST template (YAML)** and **Rendered AS3**.
5. Click **Export template set (.zip)** and import the zip into your BIG-IP's FAST application (or upload it through the FAST REST API).

## Repository layout

| Path | Content |
| --- | --- |
| `f5-bigip-fast-as3-visual-template-builder.html` | The builder (single self-contained file) |
| `docs/screens/` | Screenshots of all features (2x resolution) |

## Notes and limitations

- The builder validates the template structure and FAST rules it knows about. **Final validation happens when AS3/FAST deploys on the BIG-IP.** Always test a template in a lab first.
- Warnings such as "uses /Common/default.crt" are reminders to select the real certificate before production use.
- Passwords, API keys and SNMP community strings in templates are placeholders (`{{...}}`). Do not put real secrets into template files you share.

## License

**Freeware.** This software is free to use, including commercially, and free to share in its unmodified form, provided the file is distributed complete and this notice is kept. Modification and redistribution of modified versions require the author's permission. The software is provided "as is", without warranty of any kind. The author is not liable for any damage arising from its use.

Copyright © Markus Jupe.

## Disclaimer

This project is an independent tool. It is not affiliated with, endorsed by or sponsored by F5, Inc. F5, BIG-IP, AS3 and FAST are trademarks of F5, Inc.
