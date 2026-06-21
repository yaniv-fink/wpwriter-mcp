# Security Policy

## Authentication
- WPWriter's MCP server uses **OAuth 2.0** with Dynamic Client Registration and **PKCE** (keyless),
  or a `wpw_` Bearer API key. Redirect URIs are exact-match; PKCE is enforced.
- Each user authorizes access only to **their own** WPWriter account and connected WordPress site(s).
  WPWriter does not wrap a third-party API — connections are to user-owned infrastructure.

## Transport
- Remote **Streamable HTTP** over HTTPS at `https://mcp.wpwriter.com/mcp`. The legacy `/sse`
  transport is deprecated (returns HTTP 410).

## Reporting a vulnerability
Please report security issues privately via https://www.wpwriter.com (Report Security Issues) or by
opening a minimal, non-sensitive issue asking for a private channel. Do not include credentials or
exploit details in public issues.

## Data handling
- API keys and site credentials are encrypted at rest.
- OAuth tokens are scoped per user and revocable from the WPWriter dashboard.
