# IP Allowlist for Service Instances

IP allowlists let you restrict which source IP addresses can reach a service instance. This is useful when you want to limit access to a known office network, a private VPN range, or a specific partner IP.

## Setting an IP allowlist via the web console

1. Open the [OSC dashboard](https://app.osaas.io/dashboard) and navigate to your service.
2. Click the **Settings** icon on the instance card to open the instance settings modal.
3. Scroll to the **Network Access** section.
4. Click **Edit IP allowlist**.
5. Enter one CIDR range per line (e.g. `203.0.113.0/24`). Leave the field empty to allow traffic from any source.
6. Click **Save**.

**Self-lockout guard**: Before saving, the editor checks whether your current public IP is covered by the new allowlist. If it is not, you will receive a warning and must confirm before the change is applied — this prevents accidentally locking yourself out.

## Setting an IP allowlist via MCP / AI agent

You can manage IP allowlists using the `set-instance-ip-allowlist` MCP tool. Ask your AI agent:

```
Set the IP allowlist for my myadserver instance of eyevinn-test-adserver to 203.0.113.0/24
```

To restrict to multiple ranges:

```
Set the IP allowlist for my myadserver instance to 203.0.113.0/24 and 198.51.100.0/28
```

To clear all restrictions and allow traffic from any source:

```
Clear the IP allowlist for my myadserver instance of eyevinn-test-adserver
```

## CIDR format reference

Each entry must be a valid IPv4 or IPv6 CIDR range:

| Example | Covers |
|---|---|
| `203.0.113.0/24` | 203.0.113.0 – 203.0.113.255 (256 addresses) |
| `198.51.100.1/32` | Exactly one IP address |
| `10.0.0.0/8` | Full 10.x.x.x private range |
| `2001:db8::/32` | IPv6 range |

An empty list removes all IP restrictions — traffic from any source is allowed.

## Resources

- [OSC Dashboard](https://app.osaas.io/dashboard)
- [Enable OSC with AI agents](User-Guide:-Enable-OSC-with-AI-agents)
