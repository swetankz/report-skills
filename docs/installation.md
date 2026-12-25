# Install Report Z in Codex

**Report Z is the public name.** [v0.2.0 on GitHub](https://github.com/swetankz/report-skills/releases/tag/v0.2.0) uses `swetankz/report-skills`, the display name **Report Skills** and plugin ID `report-skills`. Keep those names in paths and commands. No renamed package is required.

## Install one skill

For a first report, paste this into a Codex task with the skill installer available. This adds a personal skill. Skip it if you already have the complete plugin.

```text
$skill-installer Install only https://github.com/swetankz/report-skills/tree/v0.2.0/skills/evidence-first-report into my personal Codex skills directory. Keep the exact tag and stop if a copy already exists.
```

Restart Codex, open a new task and [try the survey](../README.md#try-one-finding-in-codex). For another specialist, change only the last folder to its [skill name](skill-catalogue.md) without the dollar sign. Each skill stands alone. The coordinator does not install the specialists.

## Install the complete plugin in Codex

Choose this for all 11 skills. You will verify a ZIP, create a local marketplace folder, register it and install the plugin. Allow local file and Codex configuration changes only on a machine where you have permission.

## Before you begin

Use Codex with the plugin CLI. The commands follow CLI 0.166.0. Check `codex plugin --help` if your version differs. The manual route needs no creator skill.

Download **report-skills-0.2.0.zip** and **report-skills-0.2.0.zip.sha256** from the [same release](https://github.com/swetankz/report-skills/releases/tag/v0.2.0). Skip the source ZIP. Save both to Downloads or adjust the directory in each block.

1. Follow only your platform below. Stop on any error or checksum mismatch. Download both files again if verification fails.
2. Copy the extracted folder path into the [wrapper setup](#add-the-plugin-to-a-personal-marketplace).
3. Use the **wrapper** path to [register](#register-the-manual-marketplace), then [install](#install-the-plugin) and [test](#test-the-installation).

## Windows

<details>
<summary>PowerShell · verify and extract</summary>

### Verify the checksum

```powershell
$version = "0.2.0"
$downloadDirectory = Join-Path $env:USERPROFILE "Downloads"
$pluginZip = Join-Path $downloadDirectory "report-skills-$version.zip"
$pluginSidecar = "$pluginZip.sha256"

$expectedHash = (
    ((Get-Content -Raw -LiteralPath $pluginSidecar).Trim() -split '\s+')[0]
).ToLowerInvariant()

$actualHash = (
    Get-FileHash -LiteralPath $pluginZip -Algorithm SHA256
).Hash.ToLowerInvariant()

if ($actualHash -ne $expectedHash) {
    throw "Checksum verification failed. Do not install this archive."
}

"Checksum verified: $actualHash"
```

If verification fails, stop. Download the ZIP and sidecar again from the same GitHub release.

### Extract the plugin

```powershell
$version = "0.2.0"
$downloadDirectory = Join-Path $env:USERPROFILE "Downloads"
$pluginZip = Join-Path $downloadDirectory "report-skills-$version.zip"
$destination = Join-Path $downloadDirectory "report-skills-$version"

if (Test-Path -LiteralPath $destination) {
    throw "The destination already exists. Inspect it or choose a new empty folder."
}

Expand-Archive -LiteralPath $pluginZip -DestinationPath $destination

$manifest = Join-Path $destination ".codex-plugin\plugin.json"
if (-not (Test-Path -LiteralPath $manifest)) {
    throw "Plugin manifest not found. Confirm that you downloaded the plugin archive."
}

"Plugin extracted to:"
(Resolve-Path -LiteralPath $destination).Path
```

Copy the absolute path printed by the final command. Use it to create the wrapper.

</details>

## macOS and Linux

<details>
<summary>Terminal · verify and extract</summary>

Run this in Terminal. Continue only if the named ZIP prints `OK`.

```bash
cd "$HOME/Downloads" && (
  if command -v sha256sum >/dev/null; then
    sha256sum --check report-skills-0.2.0.zip.sha256
  else
    shasum -a 256 -c report-skills-0.2.0.zip.sha256
  fi
)
```

### Extract the plugin

```bash
set -e
version="0.2.0"
download_directory="$HOME/Downloads"
archive="$download_directory/report-skills-${version}.zip"
destination="$download_directory/report-skills-${version}"

if [ -e "$destination" ]; then
    echo "The destination already exists. Inspect it or choose a new empty folder."
    exit 1
fi

mkdir "$destination"
unzip "$archive" -d "$destination"

if [ ! -f "$destination/.codex-plugin/plugin.json" ]; then
    echo "Plugin manifest not found. Confirm that you downloaded the plugin archive."
    exit 1
fi

echo "Plugin extracted to:"
cd "$destination" && pwd
```

Copy the absolute path printed by the final command.

</details>

## Add the plugin to a personal marketplace

You can create a local marketplace without `$plugin-creator`. Use a new wrapper directory containing a Codex catalog and an unchanged copy of the checksum-verified, extracted plugin. The plugin ZIP is not itself a Codex marketplace: its root `marketplace.json` is the ZCode catalog, not the nested catalog Codex discovers. Do not rename that file or change the plugin payload.

Keep the wrapper directory after installation; Codex needs it to refresh the local source. The example below uses `report-skills-local` as the marketplace name and creates this layout:

```text
report-skills-marketplace/
  .agents/plugins/marketplace.json
  plugins/report-skills/
    .codex-plugin/plugin.json
    skills/
```

The catalog's `source.path` is relative to the wrapper root, not to `.agents/plugins/`. Creating the wrapper only writes local files. Registering or installing it later changes Codex configuration/cache; none of these actions publishes the plugin.

<details>
<summary>Create the wrapper on Windows</summary>

Replace the quoted source marker with the absolute extracted plugin path from the checksum/extraction steps. Run this in PowerShell. It stops instead of overwriting an existing wrapper:

```powershell
$ErrorActionPreference = "Stop"
$pluginSource = (Resolve-Path -LiteralPath "PASTE_THE_ABSOLUTE_EXTRACTED_PATH_HERE").Path
$marketplaceRoot = Join-Path $env:USERPROFILE "report-skills-marketplace"
$sourceManifest = Join-Path $pluginSource ".codex-plugin/plugin.json"

if (-not (Test-Path -LiteralPath $sourceManifest -PathType Leaf)) {
    throw "The source is not an extracted Report Skills plugin."
}
if (Test-Path -LiteralPath $marketplaceRoot) {
    throw "The marketplace directory already exists. Inspect it or choose a new empty path."
}

$catalogDirectory = Join-Path $marketplaceRoot ".agents/plugins"
[System.IO.Directory]::CreateDirectory($catalogDirectory) | Out-Null
[System.IO.Directory]::CreateDirectory((Join-Path $marketplaceRoot "plugins")) | Out-Null
Copy-Item -LiteralPath $pluginSource -Destination (Join-Path $marketplaceRoot "plugins/report-skills") -Recurse -Force

$catalogJson = @'
{
  "name": "report-skills-local",
  "interface": {"displayName": "Report Skills local"},
  "plugins": [
    {
      "name": "report-skills",
      "source": {"source": "local", "path": "./plugins/report-skills"},
      "policy": {"installation": "AVAILABLE", "authentication": "ON_INSTALL"},
      "category": "Productivity"
    }
  ]
}
'@
$catalogPath = Join-Path $catalogDirectory "marketplace.json"
[System.IO.File]::WriteAllText($catalogPath, $catalogJson + [Environment]::NewLine, [System.Text.UTF8Encoding]::new($false))
"Marketplace root: $marketplaceRoot"
```

The catalog is written as UTF-8 without a byte-order mark. Confirm that `plugins/report-skills/.codex-plugin/plugin.json` exists beneath the printed root before registering it.

</details>

<details>
<summary>Create the wrapper on macOS or Linux</summary>

Replace the source marker with the absolute extracted plugin path. This block stops on a missing source or an existing wrapper, including a dangling link:

```bash
set -eu
plugin_source='PASTE_THE_ABSOLUTE_EXTRACTED_PATH_HERE'
marketplace_root="$HOME/report-skills-marketplace"

case "$plugin_source" in
  /*) ;;
  *) printf '%s\n' "Use the absolute extracted plugin path."; exit 1 ;;
esac
if [ ! -f "$plugin_source/.codex-plugin/plugin.json" ]; then
    printf '%s\n' "The source is not an extracted Report Skills plugin."
    exit 1
fi
if [ -e "$marketplace_root" ] || [ -L "$marketplace_root" ]; then
    printf '%s\n' "The marketplace directory already exists. Inspect it or choose a new empty path."
    exit 1
fi

mkdir -p "$marketplace_root/.agents/plugins" "$marketplace_root/plugins"
cp -R "$plugin_source" "$marketplace_root/plugins/report-skills"
catalog_path="$marketplace_root/.agents/plugins/marketplace.json"
cat > "$catalog_path" <<'JSON'
{
  "name": "report-skills-local",
  "interface": {"displayName": "Report Skills local"},
  "plugins": [
    {
      "name": "report-skills",
      "source": {"source": "local", "path": "./plugins/report-skills"},
      "policy": {"installation": "AVAILABLE", "authentication": "ON_INSTALL"},
      "category": "Productivity"
    }
  ]
}
JSON
printf 'Marketplace root: %s\n' "$marketplace_root"
```

Confirm that `plugins/report-skills/.codex-plugin/plugin.json` exists beneath the printed root before registering it.

</details>

### Register the manual marketplace

Use the wrapper **directory**, not the JSON file or the extracted plugin directory, as the marketplace source. Replace the root marker below with the exact absolute `Marketplace root` printed by the creation step. If you chose an alternate location, use that new location here; do not reset it to an older default wrapper. Run the matching block in the operating-system shell. Registration writes Codex configuration/cache but does not install or publish the plugin.

On Windows:

```powershell
$ErrorActionPreference = "Stop"
$marketplaceRoot = (Resolve-Path -LiteralPath "PASTE_THE_ABSOLUTE_MARKETPLACE_ROOT_HERE").Path
$catalogPath = Join-Path $marketplaceRoot ".agents/plugins/marketplace.json"
$pluginManifest = Join-Path $marketplaceRoot "plugins/report-skills/.codex-plugin/plugin.json"
if (-not (Test-Path -LiteralPath $catalogPath -PathType Leaf) -or
    -not (Test-Path -LiteralPath $pluginManifest -PathType Leaf)) {
    throw "This is not the completed wrapper root printed by the creation step."
}
codex plugin marketplace add "$marketplaceRoot" --json
if ($LASTEXITCODE -ne 0) {
    throw "Codex could not register the marketplace. Resolve the reported error before continuing."
}
codex plugin marketplace list
codex plugin list --marketplace report-skills-local --available --json
```

On macOS or Linux:

```bash
set -eu
marketplace_root='PASTE_THE_ABSOLUTE_MARKETPLACE_ROOT_HERE'
case "$marketplace_root" in
  /*) ;;
  *) printf '%s\n' "Use the absolute wrapper root printed by the creation step."; exit 1 ;;
esac
if [ ! -f "$marketplace_root/.agents/plugins/marketplace.json" ] ||
   [ ! -f "$marketplace_root/plugins/report-skills/.codex-plugin/plugin.json" ]; then
    printf '%s\n' "This is not the completed wrapper root printed by the creation step."
    exit 1
fi
codex plugin marketplace add "$marketplace_root" --json
codex plugin marketplace list
codex plugin list --marketplace report-skills-local --available --json
```

Read back the results: the marketplace should resolve to the wrapper root and expose `report-skills`. Stop on a command error or a missing plugin; do not infer success from files existing on disk. This setup has not established activation or behavioral qualification. For an organization-managed restriction, ask the administrator rather than bypass the policy.

After registration, [install the plugin](#install-the-plugin). Skip the alternative below.

### Optional creator-assisted setup

If `$plugin-creator` is available, it can create the personal marketplace instead. Do not run both setup routes for the same plugin unless you deliberately want separate marketplace sources.

Open a new Codex task. This step happens in Codex, not in PowerShell or Terminal.

Paste the following prompt and replace the quoted marker with the absolute extracted path printed during extraction:

```text
$plugin-creator Add the existing Report Skills plugin at
"PASTE_THE_ABSOLUTE_EXTRACTED_PATH_HERE"
to my personal local marketplace for testing.

Preserve the plugin contents unchanged. Do not publish or share it.
```

## Install the plugin

### ChatGPT desktop app

1. Fully quit and reopen the ChatGPT desktop app.
2. Open the **Plugins Directory**.
3. Select the local marketplace created above, or **Personal** for the creator-assisted route.
4. Open **Report Skills**.
5. Select the plus button to install it.
6. Start a new Codex task after installation.

The restart reloads the local marketplace. A new task makes the newly installed skills available.

### Codex CLI

For the manual marketplace above, run these commands in Terminal or PowerShell, outside an interactive Codex session:

```text
codex plugin add report-skills@report-skills-local --json
codex plugin list --marketplace report-skills-local --json
```

Stop if installation reports an error. Read back the installed entry and record the installed version and cache/source information actually returned by the client. Do not count the earlier `--available` listing as an installation. If you used the creator-assisted route, substitute the marketplace name it reported; do not assume it is `report-skills-local`.

## Test the installation

Restart Codex and open a new task. Look for `$evidence-first-report` or, for the complete plugin, all [11 skills](skill-catalogue.md). Run the [first prompt](../README.md#try-one-finding-in-codex). Confirm the draft cites SYN-S1 and you can trace 81% through the three registers. A marketplace listing alone only shows availability.

## Troubleshooting

- **Installer unavailable** — Check that your client exposes `$skill-installer`. If absent, use the complete plugin route if permitted.
- **Wrong ZIP or missing manifest** — Check the download directory and the extracted root for `.codex-plugin/plugin.json`. Stop if it is missing.
- **Marketplace missing** — Run `codex plugin marketplace list`. Check the printed wrapper root and its nested catalog before retrying registration. Keep the extracted source and wrapper paths distinct.
- **No skill in a new task** — Confirm the installed version in the plugin list, check that it is enabled and fully restart. Check for an existing standalone copy before reinstalling. If policy blocks plugins, ask your workspace administrator.
- **Draft blocked** — Check write access and the [helper requirements](#bundled-helper-runtimes). Ask for the specific missing input or failed validation. Keep the gate in place.

## Uninstall the plugin

Select **Report Skills** in the plugin browser and choose **Uninstall plugin** if available. Start a fresh session. This leaves the local wrapper and any independently installed skills in place.

## Bundled helper runtimes

The bundled `.ps1` CSV writers and derivative-package validator require PowerShell 7 (`pwsh`); Windows PowerShell 5.1 (`powershell.exe`) is not a supported interpreter for those scripts. The bundled Python helpers require Python 3.11 or later. These are helper prerequisites, not proof of plugin installation or platform qualification.

If a required interpreter is unavailable or execution policy blocks a helper, do not install a runtime, launch a nested shell to bypass policy, or change the main client environment without separate approval. Use a permitted existing Python helper or equivalent structured serializer and strict readback that satisfies the complete contract. If no permitted runtime can do so, report the artifact blocked or not verified rather than weakening validation.

## Platform validation status

The approved v0.2.0 verification target is Codex on Windows plus standalone packages. Check the [GitHub release entry](https://github.com/swetankz/report-skills/releases/tag/v0.2.0) for the results for its exact tag and assets.

- Complete Codex-on-Windows marketplace installation and activation from the actual plugin ZIP.
- Representative standalone skills installed from the exact release tag, including helper execution without the source checkout.

ZCode installation/activation and end-to-end macOS/Linux flows are documented but unverified; they are not additional claimed support or automatically added release-verification scope. Record the exact candidate, client version, operating system, and observed results before claiming a supported release path.

## Install in ZCode

For a pinned local test, verify and extract the same ZIP. Check for `.zcode-plugin/plugin.json` and `marketplace.json` at its root. In **Settings → Plugin Management → Discover**, select **+** and choose that extracted directory as the local marketplace. Install `report-skills` and look for `report-skills:evidence-first-report` under **Settings → Skills**. This flow remains unverified.
