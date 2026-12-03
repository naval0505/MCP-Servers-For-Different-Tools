# Maltego Premium + Claude Desktop MCP Integration on Kali Linux

### Browser-Based OSINT Automation Using Firefox MCP and Claude Desktop

## 1. Project Overview

This project explores the integration of **Maltego One Premium, Mozilla Firefox, Claude Desktop and Model Context Protocol (MCP)** to create an AI-assisted OSINT investigation environment on Kali Linux.

The objective is to allow Claude Desktop to interact with an authenticated Maltego browser session through Firefox MCP, navigate the Maltego interface, assist with investigations, inspect graph relationships and generate structured intelligence reports.

Instead of manually navigating every stage of an investigation, the goal is to use natural-language instructions to coordinate browser interaction and OSINT analysis.

### Project Architecture

```text
                 KALI LINUX
                     |
          +----------+----------+
          |                     |
     Claude Desktop         Firefox ESR
          |                     |
          |                  Maltego One
          |                  Premium
          |                     |
          +----------+----------+
                     |
                Firefox MCP
                     |
             Model Context
                Protocol
                     |
             Browser Control
                     |
             Maltego Interface
                     |
             OSINT Investigation
                     |
             Graph Analysis
                     |
              Intelligence
                 Report
```

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Kali Linux | Operating system |
| Claude Desktop | AI assistant and MCP client |
| Mozilla Firefox ESR | Browser automation target |
| Maltego One Premium | OSINT investigation platform |
| Firefox MCP | Browser interaction through MCP |
| Node.js | Runtime for Firefox MCP |
| npm / npx | Package execution |
| Model Context Protocol | Communication between Claude and tools |

## 3. Environment

The following environment was used during implementation:

| Component | Version |
|---|---|
| Operating System | Kali Linux |
| Firefox | 140.15.0 ESR |
| Node.js | v24.22.2 |
| npm | 12.2.2 |
| Firefox MCP | `@mozilla/firefox-mcp@latest` |
| Claude Desktop | Installed |
| Maltego | Maltego One Premium |

## 4. Verify the Environment

First, verify that Firefox is installed.

```bash
firefox --version
```

Check Node.js:

```bash
node --version
```

Check npm:

```bash
npm --version
```

Verify Claude Desktop is installed.

The environment used in this project returned:

```text
Mozilla Firefox 140.15.0esr
v24.22.2
12.2.2
```

## 5. Install and Verify Firefox MCP

Firefox MCP is the browser automation integration used to expose Firefox functionality to Claude Desktop.

Check the available package options:

```bash
npx -y @mozilla/firefox-mcp@latest --help
```

The package provides several browser interaction capabilities, including:

- Page navigation
- Browser snapshots
- User input
- Network inspection
- Console inspection
- Screenshots
- Downloads
- Browser utilities
- Tab and page management

The package also supports connecting to an already-running Firefox session through Marionette.

### Important Connection Options

```text
--connectExisting
--marionettePort
--toolPreset
```

The available tool presets include:

```text
slim
basic
developer
mozilla
all
```

For this implementation, the initial configuration uses the `slim` preset.

## 6. Configure Firefox for MCP

Firefox MCP supports connecting to an existing Firefox instance rather than always launching a new browser.

The required interfaces are:

| Interface | Port |
|---|---|
| Marionette | 2828 |
| Remote debugging / BiDi | 9222 |

Firefox must be launched with both interfaces enabled.

Example launch configuration:

```bash
firefox --no-remote \
  -P firefox-mcp \
  --marionette \
  --remote-debugging-port 9222
```

The dedicated profile is recommended to separate automation from normal browsing.

Log into Maltego One manually using this Firefox session.

### Verify Marionette

```bash
ss -lntp | grep 2828
```

Expected output:

```text
LISTEN 0 1 127.0.0.1:2828
```

### Verify Remote Debugging

```bash
ss -lntp | grep -E '2828|9222'
```

The working environment returned:

```text
LISTEN 0 1 127.0.0.1:2828
LISTEN 0 37 127.0.0.1:9222
```

Both interfaces were confirmed listening on localhost.

## 7. Configure Claude Desktop

Claude Desktop uses a JSON configuration file to register local MCP servers.

Configuration location:

```bash
~/.config/Claude/claude_desktop_config.json
```

Inspect the existing configuration:

```bash
CONFIG="$HOME/.config/Claude/claude_desktop_config.json"

mkdir -p "$HOME/.config/Claude"

if [ -f "$CONFIG" ]; then
    cat "$CONFIG"
else
    echo "No existing configuration found"
fi
```

### Existing MCP Server

The environment already contained a Sliver MCP configuration.

It is important to preserve existing MCP servers when adding another integration.

### Add Firefox MCP

The following script backs up the existing configuration and adds Firefox MCP without deleting the existing Sliver configuration.

```bash
python3 - <<'PY'
import json
import shutil
from pathlib import Path

config = Path.home() / ".config/Claude/claude_desktop_config.json"
backup = config.with_suffix(".json.backup")

npx = shutil.which("npx")

if not npx:
    raise SystemExit("ERROR: npx not found")

data = json.loads(config.read_text()) if config.exists() else {}

if config.exists():
    shutil.copy2(config, backup)

data.setdefault("mcpServers", {})

data["mcpServers"]["firefox"] = {
    "command": npx,
    "args": [
        "-y",
        "@mozilla/firefox-mcp@latest",
        "--connectExisting",
        "--marionettePort",
        "2828",
        "--toolPreset",
        "slim"
    ]
}

config.write_text(json.dumps(data, indent=2) + "\n")

print("Firefox MCP added successfully.")
print("Existing MCP servers preserved.")
print("Backup:", backup)
print("Configuration:", config)
PY
```

### Resulting MCP Configuration

The relevant structure is:

```json
{
  "mcpServers": {
    "sliver": {
      "command": "/usr/bin/sliver-client",
      "args": [
        "mcp",
        "--config",
        "/home/kali/.sliver-client/configs/mcp-agent_127.0.0.1.cfg"
      ]
    },
    "firefox": {
      "command": "/path/to/npx",
      "args": [
        "-y",
        "@mozilla/firefox-mcp@latest",
        "--connectExisting",
        "--marionettePort",
        "2828",
        "--toolPreset",
        "slim"
      ]
    }
  }
}
```

Note: The actual `npx` path is populated automatically by the configuration script.

## 8. Restart Claude Desktop

After saving the configuration:

1. Completely close Claude Desktop.
2. Restart Claude Desktop.
3. Navigate to Settings.
4. Open Developer settings.
5. Verify that Firefox MCP appears.
6. Confirm that the connection is established.

The existing Sliver MCP configuration should remain intact.

## 9. Test Firefox MCP

Once Firefox MCP is connected, use the following prompt in Claude Desktop.

```text
Use the Firefox MCP tools to connect to my
currently open Firefox session.

1. List all currently open browser tabs.
2. Identify the tab containing Maltego Premium.
3. Read the current page title.
4. Inspect the visible page content.
5. Take a screenshot if supported.
6. Do not modify anything.

Report the results.
```

The purpose of this test is to verify that Claude can access the authenticated Firefox session.

### Expected Capabilities

- Identify open browser tabs.
- Read accessible page content.
- Navigate between accessible pages.
- Interact with supported page elements.
- Capture screenshots where supported.

Actual functionality depends on the enabled Firefox MCP tools and the browser interface.

## 10. Maltego One Integration

The OSINT platform used in this project is Maltego One Premium.

Website:

https://app.maltego.com/

The platform provides an interface for starting investigations using different entity types.

The homepage Quick Start section provides:

- E-Mail
- Alias
- Phone Number
- Name
- Password
- Domain

It also includes the option:

**Also view in Maltego Graph**

This option allows the investigation to be opened in Maltego Graph.

### Investigation Workflow

The intended workflow is:

1. Open Maltego One in Firefox.
2. Select the appropriate entity type.
3. Enter the investigation target.
4. Enable Also view in Maltego Graph.
5. Click Search.
6. Wait for the investigation to process.
7. Open the resulting graph.
8. Examine the discovered entities and relationships.

## 11. Educational OSINT Investigation

The initial classroom demonstration uses:

```text
Target: test.com
Entity Type: Domain
Platform: Maltego One Premium
```

The objective is to demonstrate how an analyst moves from an initial domain indicator to a structured intelligence graph.

### Planned Investigation Areas

**Domain Intelligence**

- Domain registration information.
- WHOIS records.
- Registrar information.
- Domain creation and expiration information.

**DNS Intelligence**

- A records.
- AAAA records.
- MX records.
- NS records.
- TXT records.
- SPF and DMARC records.

**Infrastructure Intelligence**

- IP addresses.
- Hosting providers.
- Nameservers.
- Mail infrastructure.
- Publicly documented subdomains.

**Relationship Analysis**

- Domain-to-IP relationships.
- Domain-to-organization relationships.
- Infrastructure associations.
- Related public intelligence.

Only relevant and authorized passive intelligence transforms should be used for the initial classroom exercise.

## 12. Example Claude Investigation Prompt

Once the graph is available, the following prompt can be used.

```text
Act as a professional OSINT analyst.

Use the existing Firefox MCP connection and
the authenticated Maltego Premium session.

Target: test.com

Inspect the existing Maltego investigation graph.

Explore relevant passive intelligence, including:

- WHOIS
- DNS
- MX records
- Nameservers
- IP addresses
- Subdomains
- Hosting infrastructure
- Public organizational associations

Use relevant available Maltego transforms.

Expand meaningful graph relationships.

Record:

1. Entities discovered.
2. Relationships identified.
3. Transform names.
4. Execution status.
5. Evidence sources.
6. Confidence levels.

Distinguish verified findings from inferred
relationships.

Prepare a structured OSINT report suitable
for university cybersecurity students.

Do not invent results or conduct intrusive
testing of third-party infrastructure.
```

## 13. Troubleshooting

### Problem 1: Firefox MCP Does Not Connect

Check Marionette:

```bash
ss -lntp | grep 2828
```

Check both required interfaces:

```bash
ss -lntp | grep -E '2828|9222'
```

Ensure Firefox was launched with the required interfaces.

### Problem 2: Claude Cannot Find Maltego

Ask Firefox MCP to list the currently open pages.

Confirm that Maltego is open in the same Firefox session to which MCP is connected.

### Problem 3: Quick Start Form Is Not Accessible

The Maltego Quick Start form was visible in screenshots, but its controls were not exposed in the browser's DOM snapshot during testing.

This prevented the browser automation agent from reliably targeting:

- Domain selection.
- Input field.
- Also view in Maltego Graph checkbox.
- Search button.

Keyboard navigation also proved unreliable.

A practical workaround is to perform the initial Quick Start submission manually and let Claude inspect the resulting graph.

### Problem 4: Maltego Graph Does Not Appear in Firefox

The checkbox labelled Also view in Maltego Graph may launch the native Maltego Graph application rather than another Firefox tab.

If the graph is opened in a separate desktop application, Firefox MCP alone cannot automatically control it.

Check running processes:

```bash
ps aux | grep -i '[m]altego'
```

Check open desktop windows:

```bash
wmctrl -lx
```

Check relevant Java processes:

```bash
ps aux | grep -Ei 'maltego|java' | grep -v grep
```

This helps determine whether Maltego Graph is running separately from Firefox.

## 14. Current Implementation Status

| Component | Status |
|---|---|
| Kali Linux environment | Completed |
| Firefox installation | Verified |
| Node.js installation | Verified |
| npm installation | Verified |
| Firefox MCP package | Verified |
| Marionette interface | Verified |
| Remote debugging interface | Verified |
| Claude Desktop installation | Confirmed |
| Firefox MCP configuration | Completed |
| Sliver MCP preservation | Completed |
| Claude Firefox connection | Working, confirmed by user |
| Maltego Premium login | Completed |
| Maltego Quick Start automation | Pending |
| Graph Desktop integration | Pending |
| Automated transform execution | Pending |
| OSINT report generation from live graph | Pending |

**Important:** No completed Maltego transform results or domain intelligence findings are claimed in this repository yet. The browser integration is established, but end-to-end automated graph investigation remains under development.

## 15. Security Considerations

- Keep browser automation restricted to localhost.
- Use a dedicated Firefox profile for automation.
- Do not expose Marionette or debugging ports to public networks.
- Keep authentication credentials out of MCP configuration files.
- Review available browser permissions before enabling additional tool presets.
- Use authorized investigation targets.
- Distinguish passive OSINT from active security testing.
- Protect investigation exports and collected intelligence.

## 16. Future Development

The next development stages are:

1. Improve interaction with Maltego One's Quick Start interface.
2. Integrate Maltego Graph Desktop automation.
3. Investigate supported Maltego APIs and integration capabilities.
4. Automate relevant transform execution.
5. Extract graph entities and relationships.
6. Generate structured OSINT reports.
7. Develop repeatable classroom investigation exercises.
8. Improve evidence tracking and graph visualization.

## 17. Project Objective

The long-term objective is to create an AI-assisted OSINT environment where students can learn how to:

- Use Maltego for investigations.
- Understand graph-based intelligence.
- Identify domain and infrastructure relationships.
- Evaluate intelligence sources.
- Validate discovered information.
- Document investigative methodology.
- Generate professional intelligence reports.

The project combines traditional OSINT investigation techniques with modern AI-assisted browser automation through MCP.

---

**Project Status:** Active Development

**Environment:** Kali Linux

**Browser:** Mozilla Firefox ESR

**AI Client:** Claude Desktop

**OSINT Platform:** Maltego One Premium

**Browser Integration:** Mozilla Firefox MCP
