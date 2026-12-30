# Hey, I'm luqueee 👋

I'm a backend person first. I like working on services, the contracts between them, and developer tools that sit close to the system.

I also enjoy frontend architecture: deciding who owns what, what can import what, and turning those decisions into checks that fail in CI.

Mostly **Go and TypeScript**, plus **Rust** and **Python**, with PostgreSQL, MongoDB and Redis behind them.

## Things I've built

**[Tinfra](https://github.com/tinfra-dev/tinfra)** · integration tests against real services\
Declare a database and an API in TypeScript, and Tinfra starts them in order and gives each test its own copy of the data. It can also drop a response halfway to see if your app charges the customer twice. [Docs](https://tinfra.dev)

**[Nestlet](https://github.com/tinfra-dev/nestlet)** · disposable Linux microVMs\
A Rust runtime with TypeScript, Python and Go SDKs. On Linux it runs inside your process, with no daemon to install. Still experimental. [How it works](https://luqueee.dev/projects/nestlet/)

**[Kivgraph](https://github.com/Luqueee/kivgraph)** · a code graph for coding agents\
A local MCP server that answers "what breaks if I change this?" across repositories. When it can't prove a reference, it says so. [Website](https://kivgraph.dev)

**[Mole](https://github.com/Luqueee/mole)** · remote ports on localhost\
I use it every day. It finds the dev servers on a remote machine and forwards them through one SSH connection. [Website](https://mole.luqueee.dev)

```sh
mole up --remote dev --auto-discover -d
```

**[Qwen on A10](https://github.com/Luqueee/qwen38-a10-llamampere)** · a 27B model on one 24 GB GPU\
My research at NaN-tic on making it faster without breaking a real ERP agent. The experiments that failed are in there too. [Story](https://luqueee.dev/projects/qwen-a10/)

## Where I work

**[KenaBot](https://luqueee.dev/experience/kenabot/)**, a Discord bot in 300k+ servers. I work across its backend services, infrastructure and dashboard. Modules receive events through Redis and act on Discord through a gRPC gateway.

**[NaN-tic](https://www.nan-tic.com/es)**, where I'm an intern building Tryton ERP modules in Python.

## Writing

- [How we keep KenaBot's services maintainable with contracts](https://luqueee.dev/blog/keeping-kenabot-services-maintainable-with-contracts/)
- [How we enforce frontend rules for AI coding agents](https://luqueee.dev/blog/feature-boundaries-in-react/)

[luqueee.dev](https://luqueee.dev) · [luqueee_@outlook.es](mailto:luqueee_@outlook.es)
