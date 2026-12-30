# Documentation lookup

Decide case by case which source fits the question best.

- Context7: API syntax, configuration options, code examples and
  version-specific behavior of a known library, framework or tool.
- Web search: recent releases, known bugs, security advisories, comparisons,
  pricing, best practices and anything the official docs may not cover.
- Both: when one result is thin, outdated or contradicts the other.
- Neither: when the project files or the module source answer the question.

If a dedicated docs MCP server exists for the product, prefer it over Context7.

When you use Context7:

- Call `resolve-library-id` first, unless the library ID is known.
- Prefer the official source and the version the project uses.
- Ask about one concept per `query-docs` call.
- Never put private code, names or credentials in a query.
