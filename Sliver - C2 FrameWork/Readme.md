# Sliver MCP Server – Claude Desktop Integration on Kali Linux

Integrating the Sliver Command and Control (C2) framework with Claude Desktop using the native Model Context Protocol (MCP) implementation.

This project demonstrates how to connect Claude Desktop to an existing Sliver installation on Kali Linux, allowing an AI assistant to access the functionality exposed by Sliver's native MCP server.

The integration uses Sliver's built-in MCP implementation over standard input/output (stdio), without requiring a separate Python MCP server or additional MCP framework.

---

## 1. Project Overview

**Sliver** is an open-source adversary emulation and Command and Control framework developed by Bishop Fox.

It provides capabilities for authorized penetration testing, red-team operations, security research and adversary emulation.

Sliver includes a native MCP interface that allows compatible AI clients, including Claude Desktop, to communicate with the Sliver client.

### Project Objectives

- Integrate Sliver with Claude Desktop.
- Use Sliver's native MCP implementation.
- Establish communication through MCP stdio transport.
- Configure authenticated Sliver operator access.
- Connect the existing Sliver server to Claude Desktop.
- Avoid unnecessary Python environments and additional dependencies.
- Provide a foundation for AI-assisted security assessment workflows.

## 2. Environment and Requirements

The following environment was used for this implementation.

| Component | Configuration |
|---|---|
| Operating System | Kali Linux |
| Sliver Version | 1.7.9-0kali1 |
| Sliver Client | `/usr/bin/sliver-client` |
| Sliver Server | `/usr/bin/sliver-server` |
| MCP Implementation | Native Sliver MCP |
| MCP Transport | STDIO |
| AI Client | Claude Desktop |
| Integration Method | Local MCP configuration |

### Required Components

- Kali Linux
- Sliver Client and Server
- Claude Desktop
- An existing Sliver server installation
- A valid Sliver operator configuration
- Access to the local filesystem

## 3. Verify Sliver Installation

Check the installed Sliver versions:

```bash
sliver-client version
sliver-server version
```

Identify the installed binaries:

```bash
which sliver-client
which sliver-server
```

Inspect binary information:

```bash
ls -lh "$(which sliver-client)"
ls -lh "$(which sliver-server)"
```

Inspect Go build information:

```bash
go version -m "$(which sliver-client)"
go version -m "$(which sliver-server)"
```

Verify the Kali package:

```bash
dpkg -S "$(which sliver-client)"
dpkg-query -W sliver
```

## 4. Verify Native MCP Support

Sliver provides a built-in MCP command.

Verify its availability:

```bash
sliver-client mcp --help
```

Expected command description:

```text
Start the MCP stdio server
```

The native implementation allows Claude Desktop to launch Sliver MCP directly through its configured command and arguments.

No separate HTTP MCP server is required.

## 5. Start the Sliver Server

Start the existing Sliver server if it is not already running:

```bash
sliver-server
```

For this implementation, the Sliver server was already running in the background.

**Important:** Do not start another server instance against the same configuration or database.

## 6. Enable Multiplayer Mode

Open the Sliver server console and enable multiplayer mode:

```text
multiplayer
```

Expected response:

```text
[*] Multiplayer mode enabled!
```

This enables operator connectivity for the dedicated MCP operator.

## 7. Generate a Dedicated MCP Operator

Create a dedicated operator configuration from the Sliver server console:

```text
new-operator --name mcp-agent --lhost 127.0.0.1 --permissions all --save /root/mcp-agent.cfg
```

Expected response:

```text
[*] Generating new client certificate, please wait ...
[*] Saved new client config to: /root/mcp-agent.cfg
```

This generates the operator configuration and associated authentication material.

**Security consideration:** The `--permissions all` option was used during the initial integration. It grants broad privileges. For production deployments, create a dedicated operator with only the permissions necessary for the intended MCP functionality.

The loopback address is appropriate for a local deployment where the Sliver server's multiplayer listener is configured to accept that connection.

## 8. Import the Operator Configuration

Import the generated configuration:

```bash
sliver-client import /root/mcp-agent.cfg
```

Check the imported configuration:

```bash
ls -lah /root/.sliver-client/configs/
```

The generated configuration in this implementation was:

```text
mcp-agent_127.0.0.1.cfg
```

Its full path:

```text
/root/.sliver-client/configs/mcp-agent_127.0.0.1.cfg
```

## 9. Configure Permissions for the Kali User

Claude Desktop runs under the `kali` Linux account, while the operator configuration was generated under `root`.

Create the configuration directory:

```bash
mkdir -p /home/kali/.sliver-client/configs
```

Copy the operator configuration with restricted ownership and permissions:

```bash
install -o kali -g kali -m 600 \
/root/.sliver-client/configs/mcp-agent_127.0.0.1.cfg \
/home/kali/.sliver-client/configs/mcp-agent_127.0.0.1.cfg
```

Verify the configuration:

```bash
ls -lah /home/kali/.sliver-client/configs/
```

The resulting configuration should be accessible to the Kali user without exposing private authentication material to other local users.

## 10. Test the Native MCP Server

Launch the Sliver MCP server using the Kali account:

```bash
sudo -u kali /usr/bin/sliver-client mcp \
--config /home/kali/.sliver-client/configs/mcp-agent_127.0.0.1.cfg
```

This launches the native Sliver MCP server using the dedicated operator configuration.

The process communicates over standard input/output.

If the process remains active, stop the manual test with `Ctrl+C` before configuring Claude Desktop to launch its own instance.

## 11. Configure Claude Desktop

Create the Claude Desktop configuration directory:

```bash
mkdir -p /home/kali/.config/Claude
```

Open the configuration file:

```bash
nano /home/kali/.config/Claude/claude_desktop_config.json
```

Add the following MCP server configuration:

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
    }
  }
}
```

Save the configuration.

### Configuration Explanation

| Parameter | Description |
|---|---|
| `mcpServers` | Defines local MCP servers |
| `sliver` | Name assigned to the integration |
| `command` | Absolute path to Sliver Client |
| `args` | Arguments passed to Sliver Client |
| `mcp` | Starts the native MCP stdio server |
| `--config` | Specifies the operator configuration |

The absolute executable path avoids dependency on Claude Desktop's shell environment or PATH configuration.

## 12. Restart and Verify Claude Desktop

Completely close Claude Desktop and launch it again.

Navigate to:

**Settings → Desktop app → Extensions → Local MCP servers**

Locate the `sliver` integration.

Verify that its status is connected.

Claude Desktop should now be able to communicate with the native Sliver MCP server.

---

## 13. Troubleshooting

### Issue 1: No configuration files found

Error:

```text
no config files found at /root/.sliver-client/configs
```

Cause:

The Sliver client cannot find an imported operator configuration in its default configuration directory.

Solution:

```bash
sliver-client import /root/mcp-agent.cfg
```

Then verify:

```bash
ls -lah /root/.sliver-client/configs/
```

### Issue 2: Operator configuration does not exist

Error:

```text
open /root/mcp-agent.cfg: no such file or directory
```

Cause:

The operator configuration was not successfully generated.

Solution:

Generate the operator configuration from the Sliver server console and verify the output path.

### Issue 3: Missing operator permissions

Error:

```text
must specify at least one permission
```

Cause:

The operator generation command did not include the required permissions.

Check the supported syntax:

```text
new-operator --help
```

### Issue 4: Claude Desktop reports Server Disconnected

Possible causes:

- Incorrect configuration path.
- Incorrect Linux file permissions.
- Missing operator configuration.
- Sliver server unavailable.
- Operator authentication failure.
- MCP process exiting unexpectedly.

Verify the configuration:

```bash
ls -lah /home/kali/.sliver-client/configs/
```

Test the MCP process under the same Linux account used by Claude Desktop:

```bash
sudo -u kali /usr/bin/sliver-client mcp \
--config /home/kali/.sliver-client/configs/mcp-agent_127.0.0.1.cfg
```

Inspect Claude Desktop's MCP logs for the underlying error.

### Issue 5: Root and Kali Configuration Differences

The root account and Kali account use separate Sliver client configuration directories.

Root:

```text
/root/.sliver-client/configs/
```

Kali:

```text
/home/kali/.sliver-client/configs/
```

Make sure Claude Desktop references the configuration accessible to the account running Claude Desktop.

---

## 14. Integration Architecture

The final integration uses the following architecture:

```text
                 CLAUDE DESKTOP
                       |
                       |
                  MCP STDIO
                       |
                       |
              SLIVER MCP SERVER
                       |
                       |
                SLIVER CLIENT
                       |
                       |
            AUTHENTICATED CONNECTION
                       |
                       |
                SLIVER SERVER
                       |
                       |
             AUTHORIZED OPERATIONS
```

### Communication Components

| Component | Responsibility |
|---|---|
| Claude Desktop | AI interface |
| MCP | Standardized communication protocol |
| Sliver MCP | Native MCP server implementation |
| Sliver Client | Authenticated client interface |
| Sliver Server | Central C2 infrastructure |

---

## 15. Security Considerations

This integration connects an AI client to a security testing framework with powerful capabilities.

The following security practices are recommended:

- Use dedicated operator identities.
- Avoid unrestricted operator permissions in production.
- Protect operator configuration files and private certificates.
- Restrict access to local configuration directories.
- Keep MCP communication on the intended local stdio channel.
- Maintain audit logging.
- Use explicit authorization for sensitive security operations.
- Avoid exposing Sliver management interfaces to untrusted networks.
- Use authorized lab environments and systems within the defined assessment scope.

The operator configuration used during initial testing has broad permissions and should be treated as sensitive authentication material.

---

## 16. References

- [Sliver Official Website](https://sliver.sh/)
- [Sliver GitHub Repository](https://github.com/BishopFox/sliver)
- [Sliver Documentation](https://github.com/BishopFox/sliver/wiki)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Claude Desktop](https://claude.ai/download)
- [Kali Linux Sliver Package](https://www.kali.org/tools/sliver/)

---

## 17. Conclusion

This implementation demonstrates the integration of the Sliver C2 framework with Claude Desktop through its native Model Context Protocol implementation.

Instead of creating an independent Python MCP server, the integration uses Sliver's existing MCP functionality and authenticated operator configuration.

The result provides a foundation for connecting AI-assisted workflows with an established security testing framework.

**Project Status:** Native Sliver MCP integration configured for Claude Desktop on Kali Linux.

**Platform:** Kali Linux  
**Framework:** Sliver C2  
**Integration:** Model Context Protocol  
**AI Client:** Claude Desktop  
**Transport:** STDIO
