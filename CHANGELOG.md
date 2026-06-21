# Changelog

All notable changes to the WPWriter MCP server's public surface are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [2.0.0] - 2026-06
### Changed
- Migrated to **stateless Streamable HTTP** as the canonical transport at
  `https://mcp.wpwriter.com/mcp`.
- **OAuth 2.0** (Dynamic Client Registration + PKCE) is now the default, keyless connection method;
  `wpw_` Bearer API keys remain supported as a fallback.
- Tool catalog expanded to **163 tools across 33 categories** (content generation, SEO, Search
  Console rankings, AI images, autoblogging, WooCommerce, menus, editorial, analytics, and more).

### Deprecated
- The legacy `/sse` transport now returns HTTP 410. Use the Streamable HTTP endpoint.

## [1.0.0]
- Initial public MCP server listing (`com.wpwriter/wordpress`).
