# OpenTWS

Open-source .NET tools for the Interactive Brokers [TWS API](https://interactivebrokers.github.io/).

The TWS API is callback-based and multithreaded: you send a request on one channel and the results arrive later on others. OpenTWS wraps that into plain async request/response methods, and builds tooling on top.

| Repository | Description | Distribution |
|---|---|---|
| [opentws-dotnet](https://github.com/OpenTWS/opentws-dotnet) | Async .NET client library for the TWS API | [`OpenTws`](https://www.nuget.org/packages/OpenTws/) on NuGet |
| [opentws-mcp](https://github.com/OpenTWS/opentws-mcp) | Read-only MCP server exposing TWS data to AI clients like Claude | [`ghcr.io/opentws/opentws-mcp`](https://github.com/OpenTWS/opentws-mcp/pkgs/container/opentws-mcp) |
| [ib-api-dotnet](https://github.com/OpenTWS/ib-api-dotnet) | Interactive Brokers' official C# client, repackaged for modern .NET | [`OpenTws.IbApi`](https://www.nuget.org/packages/OpenTws.IbApi/) on NuGet |

## Where to start

- Building a trading app or tooling in .NET → [opentws-dotnet](https://github.com/OpenTWS/opentws-dotnet)
- Letting Claude or another MCP client query your quotes, positions, and options chains → [opentws-mcp](https://github.com/OpenTWS/opentws-mcp)
- Need the raw official API as a NuGet package → [ib-api-dotnet](https://github.com/OpenTWS/ib-api-dotnet)

Using Python? [ib_async](https://github.com/ib-api-reloaded/ib_async) is the established library there.

---

OpenTWS is an unofficial, community-maintained project and is not affiliated with or endorsed by Interactive Brokers. Test against a paper trading account before touching a live one.
