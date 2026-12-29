# Tools

The MCP server is available at `/mcp` , [authorization](authorization.md) is required to use the server tools.

| Tool                 | What it returns                                                                                                                          |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `get-latest-result`  | The most recent result, with the same filters as list-results                                                                            |
| `get-result`         | One result by `id`                                                                                                                       |
| `list-results`       | Results filtered by date, status, healthy, scheduled, ping and Mbps ranges, with sorting and paging (page size capped like the REST API) |
| `get-stats`          | Average, min and max ping, download and upload, plus a count, over an optional date range                                                |
| `list-ookla-servers` | Nearby Ookla servers; also needs the `ookla:list-servers` token ability, and calls Ookla's API                                           |
