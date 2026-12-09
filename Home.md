# RigMetric documentation

RigMetric finds the best model, engine and GPU combination for your hardware. It runs the same speed, load and quality tests on every model and engine on the machines that have your GPUs, records every request, hardware detail and sensor reading in a database, and lets you explore the results live in a browser, through an API, or from an AI command line over MCP.

## Start here

- [Getting started](getting-started): bring the stack up and run a first test in about ten minutes.
- [Architecture](architecture): the parts, how data flows and why it is built this way.

## Using it

- [Cloud providers](cloud-providers): paid API endpoints, a dedicated agent, prices, estimates and optional budgets.
- [Tests](tests): every test, what it measures and the definitions behind the numbers.
- [Quality tests](quality-tests): generated tool calling, instruction following, coding, reasoning and long-context sets.
- [Reference model check](reference-check).
- [FrontierHarness evaluation](frontierharness-evaluation): why RigMetric does not integrate the coding-agent harness benchmark.
- [Dashboards](dashboards): trade-off, standings, comparisons and the legacy archive.
- [Live updates](live-updates): what updates without a reload and how to pause it.
- [Scheduling and jobs](scheduling): run now, run once at a set time, or repeat.
- [Outages and power cycling](watchdog-power): detect a dead host and recover it through Home Assistant.
- [AI Assistant](ai-assistant): ask questions about benchmarks and run jobs through the chat interface.
- [Importing existing results](importing-results): bring earlier JSON result files in.

## Running it

- [Deployment](deployment): compose stack, settings, backups and upgrades.
- [Environments and safe updates](environments): changing the server, web, database or agents without disturbing a running test.
- [Agent](agent): install and configure the agent on each GPU machine.
- [Access, accounts and tokens](accounts): open, shared-password and multi-user modes, roles, API tokens and the audit log.
- [Security](security): accounts, secrets and the code sandbox.

## Integrating

- [MCP server](mcp): connect Claude Code and other AI command lines.
- [API](api): the REST endpoints and the live event stream.

## Contributing

- [Development](development): layout, tests, continuous integration and conventions.
- [Known limits](known-limits): what is not done or not verified yet.

