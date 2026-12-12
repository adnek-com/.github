# adnek

**Privacy-first web analytics you run yourself — with an API and an MCP server built in.**

[adnek.com](https://adnek.com) · [Documentation](https://github.com/adnek-com/adnek/blob/main/docs/README.md) · [Releases](https://github.com/adnek-com/adnek/releases)

adnek counts visitors without cookies, keeps every event on your own servers, and answers questions about your
traffic the same way everywhere: in the web app, through the REST API, from the command line, or from an AI assistant
over MCP.

> **0.0.1 — early release.** It works and is tested, but it is young. Expect breaking changes before 1.0 and pin the
> version you run.

### Why adnek

- **Private by default.** No cookies, no stored IP addresses, consent modes and privacy presets built in.
- **Your data, your servers.** One binary with PostgreSQL and ClickHouse — from a single VPS to Kubernetes.
- **Answers, not just charts.** Goals, funnels, segments and comparisons apply retroactively to all stored data.
- **Ready for AI.** Connect Claude, ChatGPT or any MCP client with OAuth — read-only by default, same permissions as
  the UI.
- **Built for teams and agencies.** Organizations, roles, per-site access, single sign-on (OIDC and SAML), audit log.
- **Open source.** AGPL-3.0 licensed, developed in the open.

### Get started

| I want to… | Start here |
| --- | --- |
| Try it on one server | [Docker Compose on a VPS](https://github.com/adnek-com/adnek/blob/main/docs/install/docker-compose-vps.md) |
| Use my PaaS | [Coolify](https://github.com/adnek-com/adnek/blob/main/docs/install/coolify.md) · [Dokploy](https://github.com/adnek-com/adnek/blob/main/docs/install/dokploy.md) |
| Run it on Kubernetes | [k3s](https://github.com/adnek-com/adnek/blob/main/docs/install/k3s.md) · [Helm](https://github.com/adnek-com/adnek/blob/main/docs/install/kubernetes-helm.md) |
| Add tracking to my site | [Tracking guide](https://github.com/adnek-com/adnek/blob/main/docs/tracking/README.md) |
| Connect an app or an AI assistant | [API and MCP](https://github.com/adnek-com/adnek/blob/main/docs/api-and-mcp.md) |
| Read everything | [Documentation](https://github.com/adnek-com/adnek/blob/main/docs/README.md) |

### Repositories

| Repository | What it is |
| --- | --- |
| [**adnek**](https://github.com/adnek-com/adnek) | The analytics server, web app, tracker, Helm chart and documentation |
| [**landing**](https://github.com/adnek-com/landing) | The website at [adnek.com](https://adnek.com) |

### Get involved

- **Questions and ideas:** open an [issue](https://github.com/adnek-com/adnek/issues) — see
  [support](https://github.com/adnek-com/adnek/blob/main/SUPPORT.md) for where to ask what.
- **Contribute:** read the [contributing guide](https://github.com/adnek-com/adnek/blob/main/CONTRIBUTING.md) and our
  [code of conduct](https://github.com/adnek-com/adnek/blob/main/CODE_OF_CONDUCT.md).
- **Security:** please report vulnerabilities privately as described in our
  [security policy](https://github.com/adnek-com/adnek/blob/main/SECURITY.md).
