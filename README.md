# Modeler Preset Exporter

Portable automation scripts for extracting and documenting guitar modeler presets so they are easy to archive, share, and analyze.

## Structure
```text
modeler-preset-exporter/
├── quad-cortex/
│   ├── Export-QCPreset.ps1   # Extracts all 8 scenes (A–H) via QC Remote's local MCP server
│   ├── Run-Export.bat        # Double-click launcher (copies & opens the Markdown summary)
│   └── output/               # Generated CSV, JSON, and Markdown exports (gitignored)
└── helix-stadium/            # Reserved for future Helix Stadium scripts
```

## Quad Cortex Exporter

### Prerequisites
- Windows 10/11 with PowerShell 5.1 or PowerShell 7+
- **QC Remote** installed, connected to your Quad Cortex over USB, and its local MCP server enabled

### Usage
- **Easy (Windows):** Double-click `quad-cortex\Run-Export.bat` and tap footswitches **A–H** on the Quad Cortex when prompted. When the export finishes, it automatically copies the Markdown summary to your clipboard and opens the `.md` file.
- **CLI:**
  ```powershell
  .\quad-cortex\Export-QCPreset.ps1 -ShowChangesOnly -CopySummary -OpenSummary
  ```

### Optional Parameters
| Flag | Description |
|---|---|
| `-OutputDir <path>` | Custom folder for exported files (defaults to `quad-cortex\output`) |
| `-ShowChangesOnly` | Prints a table of scene-enabled parameters in the terminal |
| `-NoMarkdown` | Skips generating the `.md` summary file |
| `-CopySummary` | Copies the generated Markdown summary straight to the Windows clipboard |
| `-OpenSummary` | Opens the generated Markdown summary file with your default `.md` viewer |
| `-SkipPrompts` | Skips manual footswitch prompts (only if already syncing scenes externally) |

### Output Files
Every run writes three timestamped files to `quad-cortex\output\`:
- `<PresetName>_<timestamp>.json` — Full raw preset metadata from QC Remote
- `<PresetName>_scenes_<timestamp>.csv` — Complete parameter matrix across all 8 scenes
- `<PresetName>_summary_<timestamp>.md` — Compact Markdown summary containing **Signal Chain Blocks** and **Scene-Changing Parameters (A–H)**

## Analyzing a Preset with Gemini
1. Run `Run-Export.bat` (which copies the summary automatically), or open the generated `*_summary_<timestamp>.md` file in `quad-cortex\output\` and copy its contents.
2. Paste the Markdown table into Gemini (the compact table keeps only active blocks and parameters that vary across scenes, so you don't need to upload large CSVs).
3. Ask for specific help—for example:
   - *"Check my scene-to-scene output levels and flag any big jumps between clean and lead."*
   - *"My filter/drive scene sounds nasal—which parameters in this table should I adjust?"*
