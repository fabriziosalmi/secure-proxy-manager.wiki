# Secure Proxy Manager Wiki

A self-hosted secure web gateway: forward proxy, WAF inspection over ICAP, and DNS sinkholing in one stack of five containers, with a web UI in front.

This wiki is the operational companion to the [documentation site](https://fabriziosalmi.github.io/secure-proxy-manager/). The docs are the reference: introduction, getting started, configuration, architecture, blacklists, security and the API. The wiki carries what you need once it is running, and what is currently known to be broken.

## In this wiki

- **[Known issues](Known-Issues)**: open bugs that will affect you before you find them yourself, including one that silently does not do what the UI says it did
- **[Ports and networking](Ports-And-Networking)**: what listens where, which ports are host-bound, why the proxy refuses some clients, and the port conflict that stops a first install
- **[Day-two operations](Day-Two-Operations)**: updating, backup and restore, health checks, and the end-to-end suite
- **[Driving it from an agent](Driving-It-From-An-Agent)**: the bundled MCP server, its tools, and which of them change live proxy behaviour

## Reference material

- **[Documentation site](https://fabriziosalmi.github.io/secure-proxy-manager/)**: [getting started](https://fabriziosalmi.github.io/secure-proxy-manager/guide/getting-started.html), [configuration](https://fabriziosalmi.github.io/secure-proxy-manager/guide/configuration.html), [architecture](https://fabriziosalmi.github.io/secure-proxy-manager/guide/architecture.html), [security](https://fabriziosalmi.github.io/secure-proxy-manager/guide/security.html)
- **[DEPLOYMENT.md](https://github.com/fabriziosalmi/secure-proxy-manager/blob/main/DEPLOYMENT.md)**: deployment, reverse proxy and TLS
- **[BENCHMARKS.md](https://github.com/fabriziosalmi/secure-proxy-manager/blob/main/BENCHMARKS.md)** and the [CHANGELOG](https://github.com/fabriziosalmi/secure-proxy-manager/blob/main/CHANGELOG.md)
- **[Security advisories](https://fabriziosalmi.github.io/secure-proxy-manager/guide/security-advisories.html)**: upstream Squid CVEs and how this image handles them

## Three things to know on day one

**The backend refuses to start on a weak password or a known secret.** An empty, common, or shorter-than-8-character `BASIC_AUTH_PASSWORD` and a recognisable `SECRET_KEY` are rejected deliberately. A backend that will not boot is usually this, not a bug.

**HTTPS is not inspected until you enable SSL bump** and install the generated CA on your clients. Until then, HTTPS is filtered by host, IP and DNS only, and no WAF body rule ever sees it.

**The proxy accepts only RFC1918 and localhost sources by default.** If clients are not being filtered, check the source address before anything else.
