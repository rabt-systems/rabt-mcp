# Rabt

Rabt (نظام ربط) is a customer service platform. The `rabt` MCP server acts as the signed-in Rabt member, with that member's permissions, in every organization they belong to.

- Start with the guide resources: `rabt://guide/index` and `rabt://guide/product`.
- With several organizations, call `list_my_organizations` and pass `organization_id` once.
- Each area has `<area>_read` for reads and `<area>` for changes. When no tool fits, call `find_tools`.
- Sending a message reaches a real customer: send only what the person asked for.
