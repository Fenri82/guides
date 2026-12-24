# NextDNS Linked IP Auto-Updater for Linux

A lightweight, event-driven solution for automatically
updating NextDNS Linked IPv4 using NetworkManager Dispatcher.

## Overview

When using NextDNS with conventional IPv4 DNS servers,
the public IP address must be linked to the corresponding
NextDNS configuration.

This can become inconvenient when switching between
Wi-Fi networks, mobile hotspots or Ethernet connections.

Instead of using a dedicated background service,
periodic cron job or external DDNS provider, this solution
uses native NetworkManager events to automatically
update the linked IP address.

## Features

- Automatic Linked IPv4 updates
- Event-driven execution
- No additional background daemon
- No external DDNS provider
- No scheduled tasks
- No modifications to the system DNS resolver
- Secure storage of the update URL
- Logging through the system journal
- Minimal dependencies

## How It Works

```mermaid
flowchart TD
    A[Network connection changes] --> B[NetworkManager Dispatcher]
    B --> C[NextDNS update script]
    C --> D[NextDNS Linked IP endpoint]
    D --> E{Request successful?}
    E -->|Yes| F[Log success]
    E -->|No| G[Log failure]
```

## Requirements

- Linux distribution using NetworkManager
- Bash
- curl
- logger
- Active NextDNS configuration
- Working IPv4 internet connectivity
- Root or sudo access

### Testing Requirements

All VPN connections, network tunnels and alternative
DNS routing mechanisms must be disabled during initial
testing and validation.

Active VPN connections may interfere with Linked IP
updates or prevent NextDNS from identifying the expected
configuration.

### Compatibility

Tested on Fedora Linux.

Other Linux distributions using NetworkManager
are expected to work but have not been tested.

## Installation

### 1. Obtain the NextDNS update URL

Open the NextDNS administration interface:

https://my.nextdns.io/

Select the desired configuration and navigate to
the Linked IP section on the Setup page.

Locate the Linked IP update URL.

The URL should follow this format:

```
https://link-ip.nextdns.io/PROFILE_ID/UPDATE_TOKEN
```

Where:

- `PROFILE_ID` is your NextDNS configuration ID.
- `UPDATE_TOKEN` is your configuration-specific
  authorisation token.

Use the complete URL provided by NextDNS.

### 2. Create the configuration file

```bash
sudo install -m 600 /dev/null /etc/nextdns-link.conf
sudo nano /etc/nextdns-link.conf
```

Insert the following configuration:

```ini
url = "https://link-ip.nextdns.io/PROFILE_ID/UPDATE_TOKEN"
```

Replace `PROFILE_ID` and `UPDATE_TOKEN` with your
actual values, or paste the complete update URL
obtained in the previous step.

The configuration file contains sensitive information
and must not be shared or committed to a public repository.

### 3. Create the dispatcher script

```bash
sudo nano /etc/NetworkManager/dispatcher.d/90-nextdns
```

Insert the following script:

```bash
#!/bin/bash

case "$2" in
    up|down|vpn-up|vpn-down|dhcp4-change|connectivity-change)
        if curl -4 -fsS \
            --connect-timeout 5 \
            --max-time 10 \
            --config /etc/nextdns-link.conf >/dev/null 2>&1; then
            logger -t nextdns-link "Linked IP updated"
        else
            logger -t nextdns-link "Linked IP update failed"
        fi
        ;;
esac
```

### 4. Set file permissions

```bash
sudo chown root:root /etc/NetworkManager/dispatcher.d/90-nextdns
sudo chmod 700 /etc/NetworkManager/dispatcher.d/90-nextdns

sudo chown root:root /etc/nextdns-link.conf
sudo chmod 600 /etc/nextdns-link.conf
```

No additional service needs to be enabled.

## Configuration Reference

### NetworkManager events

| Event | Description |
|---|---|
| `up` | Network connection activated |
| `down` | Network connection deactivated |
| `vpn-up` | VPN connection activated |
| `vpn-down` | VPN connection deactivated |
| `dhcp4-change` | IPv4 DHCP configuration changed |
| `connectivity-change` | Network connectivity state changed |

The inclusion of VPN-related events does not guarantee
compatibility with active VPN connections.

These events allow the script to attempt an update
when the network routing state changes, including
after a VPN connection is disconnected.

### Connection parameters

| Parameter | Default | Description |
|---|---|---|
| `-4` | Enabled | Forces IPv4 connectivity |
| `--connect-timeout` | 5 seconds | Maximum connection establishment time |
| `--max-time` | 10 seconds | Maximum request execution time |

These values can be adjusted according to individual
network conditions.

## Testing

### Preparation

Before performing the following tests:

- Disconnect all active VPN connections.
- Disable active network tunnels.
- Ensure that IPv4 internet connectivity is available.
- Ensure that the system uses the intended NextDNS
  IPv4 DNS servers.

This establishes a baseline without interference
from alternative routing or DNS resolution mechanisms.

### Manual execution

```bash
sudo /etc/NetworkManager/dispatcher.d/90-nextdns manual up
```

### View logs

```bash
journalctl -t nextdns-link
```

Expected successful log message:

```
nextdns-link: Linked IP updated
```

If the update request fails, the following message
will be recorded:

```
nextdns-link: Linked IP update failed
```

A successful log message indicates that the update
request completed without a curl error.

Verify the actual linked IP address in the NextDNS
administration interface to confirm the update.

### Real-time monitoring

```bash
journalctl -f -t nextdns-link
```

Switch between available network connections, preferably
connections with different public IPv4 addresses,
and monitor the generated log messages.

Verify that the linked IP address is updated in the
NextDNS administration interface:

https://my.nextdns.io/

Temporary failures during network transitions may occur
before internet connectivity is fully established.

Subsequent successful updates should be verified
in the administration interface.

### Verify DNS configuration

Ensure that all VPN connections and network tunnels
remain disabled before performing this test.

Execute the following command:

```bash
curl -4 -L https://test.nextdns.io
```

The `-L` option is required to follow the HTTP redirect
to the NextDNS diagnostic endpoint.

Without this option, the command may return an empty
response body.

For conventional IPv4 DNS using Linked IP, the expected
JSON response should contain the following information:

| Field | Expected value |
|---|---|
| `status` | `ok` |
| `protocol` | `UDP` or `TCP` |
| `profile` | Identifier corresponding to the intended NextDNS configuration |

The profile identifier returned by the diagnostic
endpoint may differ in format from the configuration
ID displayed in the administration interface.

A response containing `status: unconfigured` indicates
that the expected NextDNS configuration has not been
identified for the DNS request.

Possible causes include:

- Incorrect or outdated linked IPv4 address.
- Active VPN connection or network tunnel.
- Alternative DNS resolver.
- DNS queries and HTTP requests using different
  network routes or public egress addresses.

This test verifies the active DNS configuration,
not the Linked IP update operation itself.

To confirm a successful Linked IP update, check
the linked address in the NextDNS administration
interface.

## VPN and Network Tunnel Compatibility

VPN connections and network tunnels may modify the
default route, public egress IP address or system
DNS configuration.

As a result, the Linked IP update request may:

- Fail to reach the NextDNS update endpoint.
- Register the public IPv4 address of the VPN gateway
  instead of the local internet connection.
- Complete successfully while DNS queries are routed
  through a different resolver or public IP address.

During practical testing, Linked IP update failures
were observed with an active VPN connection.

Normal operation was verified after disabling
the interfering network tunnel.

Successful operation with active VPN connections
is therefore not guaranteed.

If VPN compatibility is required, validate the routing
and DNS behaviour of the specific VPN implementation
before relying on this solution.

## Troubleshooting

| Symptom | Possible cause | Recommended action |
|---|---|---|
| No log entries | Incorrect script permissions or dispatcher execution issue | Verify script ownership and permissions, then execute the script manually |
| Linked IP update failed | Connectivity issue, invalid update URL or VPN interference | Disable VPN connections and verify connectivity and configuration |
| Temporary failures during network switching | Internet connectivity not yet established | Monitor subsequent dispatcher events |
| Incorrect linked IP | VPN routing or alternative public egress address | Disable VPN connections and verify the linked address |
| Empty diagnostic response | HTTP redirect not followed | Execute curl with the `-L` option |
| Diagnostic status is unconfigured | Incorrect linked IP or alternative DNS resolver | Verify DNS configuration, routing and Linked IP |
| Linked IP is not updated after a public IP change | No corresponding NetworkManager event | Execute the dispatcher script manually |

Always establish a working baseline without VPN
connections or network tunnels before investigating
more complex network configurations.

## Known Limitations

- Temporary update failures may occur during network
  transitions before connectivity is established.
- Multiple updates may occur during a single network
  transition due to overlapping NetworkManager events.
- Public IP changes without a corresponding
  NetworkManager event will not trigger an update.
- The script does not implement automatic retries
  independently of NetworkManager events.
- Active VPN connections may cause update failures
  or register an unintended public IPv4 address.
- VPN events depend on how the VPN client integrates
  with NetworkManager.
- VPN clients may override the system DNS configuration.
- With split tunnelling, the update request and DNS
  queries may use different public egress addresses.
- Multiple devices using the same NextDNS configuration
  from different public IPv4 addresses may overwrite
  each other's linked IP.
- Shared public IPv4 addresses, including CGNAT,
  may limit reliable IP-based identification.
- The solution does not configure or enforce the
  use of NextDNS DNS servers.

## Security Considerations

The NextDNS update URL contains an authorisation token.

- Never publish your actual update URL.
- Never commit the configuration file containing
  the token to a public repository.
- Keep the configuration file owned by root with
  permissions set to `600`.
- Keep the dispatcher script writable only by root.
- Remove sensitive information from diagnostic outputs
  before sharing them publicly.

Diagnostic outputs may contain public IP addresses,
profile identifiers and other network-related information.

The update URL is stored separately from the dispatcher
script to prevent accidental exposure when sharing
or maintaining the script.

This solution updates the linked IP address only.
It does not configure or encrypt DNS traffic.

## When Is This Solution Needed?

This solution is primarily intended for systems using
conventional IPv4 DNS with NextDNS Linked IP.

When using DNS-over-HTTPS, DNS-over-TLS or DNS-over-QUIC
with a configuration-specific endpoint, Linked IP
updates are generally not required.

## Uninstallation

Remove the dispatcher script and its configuration:

```bash
sudo rm /etc/NetworkManager/dispatcher.d/90-nextdns
sudo rm /etc/nextdns-link.conf
```

No additional services or scheduled tasks need
to be removed.

Removing these files does not modify the existing
system DNS configuration or remove the currently
registered Linked IP from NextDNS.

## References

- [NextDNS](https://nextdns.io/)
- [NextDNS Administration](https://my.nextdns.io/)
- [NextDNS Diagnostic Endpoint](https://test.nextdns.io/)
- [NetworkManager Dispatcher Documentation](https://networkmanager.dev/docs/api/latest/NetworkManager-dispatcher.html)

## Contributing

Suggestions, improvements and compatibility reports
from other Linux distributions are welcome.

When reporting issues, include relevant information
about the operating system, NetworkManager version
and network configuration.

Do not include authorisation tokens, actual update URLs
or other sensitive information.

This guide aims to provide a simple and maintainable
solution without introducing unnecessary dependencies.
