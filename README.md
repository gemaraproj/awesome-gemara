# Awesome Gemara [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources, tools, and projects related to Gemara - the GRC Engineering Model for Automated Risk Assessment

## Which tool do I need?

| If you want to... | Start with |
|---|---|
| Validate Gemara documents against the official schemas | The `cue` CLI with the [Gemara schemas](https://gemara.openssf.org/schema/) |
| Use Gemara documents in Go | [go-gemara](https://github.com/gemaraproj/go-gemara) |
| Use Gemara documents in Python | [gemara-python](https://github.com/gemaraproj/gemara-python) |
| Create and manage artifacts through an MCP server | [gemara-mcp](https://github.com/gemaraproj/gemara-mcp) |
| Install Gemara's integrated AI authoring workflow | [gemara-ai](https://github.com/gemaraproj/gemara-ai) |
| Render Gemara artifacts in React | [gemara-react](https://github.com/gemaraproj/gemara-react) |
| Validate, package, publish, and verify registry bundles from the CLI | [grcli](https://github.com/gemaraproj/grcli) |
| Publish Gemara artifact bundles through GitHub Actions | [gemara-publish-action](https://github.com/gemaraproj/gemara-publish-action) |
| Automate end-to-end compliance workflows | [complyctl](https://github.com/complytime/complyctl) (ComplyTime) |
| Run automated security and compliance evaluations | [Privateer](https://privateerproj.com/) |
| Assess GitHub repositories against the OSPS Baseline | [OSPS Baseline GitHub Action](https://github.com/marketplace/actions/open-source-project-security-baseline-scanner) |


## Contents

- [Project Resources](#project-resources)
- [Tools](#tools)
- [Libraries & SDKs](#libraries--sdks)
- [Documentation & Learning](#documentation--learning)
- [Examples & Implementations](#examples--implementations)
- [Contributing](#contributing)

## Project Resources

*General resources from Gemara project under OpenSSF.*

- [Gemara Website](https://gemara.openssf.org/) - Official Gemara documentation and resources ([Source Code](https://github.com/gemaraproj/website))
- [The Model](https://gemara.openssf.org/model/) - Foundational layer model describing the seven categorical layers of GRC activities (Guidance, Controls, Policy, Evaluation, Enforcement, and Audit)
- [GitHub Repository](https://github.com/gemaraproj/gemara) - Official Gemara source code repository
- [Community](https://github.com/gemaraproj/community) - Gemara community meetings, notes, and governance

## Tools

*Tools that implement or use Gemara for GRC automation.*

- [gemara-mcp](https://github.com/gemaraproj/gemara-mcp) - MCP server for creating, iterating on, and validating Gemara artifacts with AI-assisted workflows
- [gemara-ai](https://github.com/gemaraproj/gemara-ai) - Gemara's AI skills, OpenPackage bundles, and MCP configurations
- [grcli](https://github.com/gemaraproj/grcli) - Command-line interface for Gemara
- [gemara-publish-action](https://github.com/gemaraproj/gemara-publish-action) - GitHub Action for publishing Gemara artifact bundles to OCI registries
- [gemara-mcp-eval-infra](https://github.com/gemaraproj/gemara-mcp-eval-infra) - Output-determinism evaluation harness for gemara-mcp
- [ComplyTime](https://github.com/complytime) - Engineering-first, API-driven framework designed to automate and unify compliance across the modern, cloud-native landscape; includes [complyctl](https://github.com/complytime/complyctl) and [complytime-policies](https://github.com/complytime/complytime-policies)
- [Privateer](https://privateerproj.com) - Plugin harness for Layer 5 compatible evaluations
- [OSPS Baseline GitHub Action](https://github.com/marketplace/actions/open-source-project-security-baseline-scanner) - Open Source Project Security Baseline Scanner for GitHub Repositories (built using Privateer)

## Libraries & SDKs

*Language-specific libraries and SDKs for working with Gemara.*

- [go-gemara](https://github.com/gemaraproj/go-gemara) - Go SDK for parsing, reading, writing, and manipulating Gemara documents
- [gemara-python](https://github.com/gemaraproj/gemara-python) - Python SDK for working with Gemara
- [gemara-react](https://github.com/gemaraproj/gemara-react) - TypeScript/React components for Gemara interfaces
- [grc-store-clientkit](https://github.com/gemaraproj/grc-store-clientkit) - Shared Go library for tools publishing assets to a gemara-compatible registry

## Documentation & Learning

*Documentation, guides, and learning resources for understanding and using Gemara.*

- [Gemara Model Documentation](https://gemara.openssf.org/model/) - Comprehensive guide to the Gemara model layers
- [Schema Reference](https://gemara.openssf.org/schema/) - Complete CUE schema documentation and validation guides
- [Quick Start Guide](https://gemara.openssf.org/) - Getting started with Gemara based on your needs (building tools, validating documents, or understanding GRC structure)

## Examples & Implementations

*Real-world implementations and examples using Gemara in production environments.*

- [Open Source Project Security Baseline](https://baseline.openssf.org/) - Layer 2 security baseline for open source projects
- [FINOS Common Cloud Controls](https://www.finos.org/common-cloud-controls-project) - Layer 2 controls for cloud environments

## Contributing

Your contributions are always welcome! Please take a look at the [contribution guidelines](CONTRIBUTING.md) first.