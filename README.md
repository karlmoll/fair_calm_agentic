# FINOS CALM Representation of AI Governance Framework with Agentic Controls

This repository contains a unified FINOS CALM (Common Architecture Language Model) representation of the FINOS AI Governance Framework, with embedded controls specifically designed for agentic AI systems using the Model Context Protocol (MCP).

## Overview

This project unifies work across multiple efforts:
- **FINOS AI Governance Framework PR #218**: Agentic risks and mitigations for AI agents
- **Agentic Architecture Pattern**: Enterprise-ready MCP architecture with security and governance
- **CALM Specification Compliance**: Following feedback from CALM maintainers on proper structure

## Repository Structure

```
.
├── architectures/
│   └── agentic-mcp-pattern.json          # Main agentic AI architecture with MCP
├── controls/
│   ├── requirements/
│   │   └── air-control-requirement.json  # Control requirement schema
│   └── configurations/
│       ├── air-prev-001-config.json      # Risk Assessment
│       ├── air-prev-002-config.json      # Data Filtering
│       ├── air-prev-003-config.json      # Model Access Control
│       ├── air-det-004-config.json       # System Observability
│       ├── air-det-005-config.json       # Audit Trail
│       ├── air-corr-001-config.json      # Incident Response
│       ├── air-prev-018-config.json      # Agent Authority Least Privilege (NEW)
│       ├── air-prev-019-config.json      # Tool Chain Validation (NEW)
│       ├── air-prev-020-config.json      # MCP Server Security (NEW)
│       ├── air-det-021-config.json       # Agent Decision Audit (NEW)
│       └── air-prev-022-config.json      # Multi-Agent Isolation (NEW)
├── file-mappings.json                    # CALM tooling file mappings
└── README.md                             # This file
```

## Agentic Architecture Components

The architecture represents an enterprise-ready agentic AI system with the following components:

### Core Components

1. **AI Agent Application** (`ai-agent`)
   - The AI agent that processes user requests and orchestrates tool calls
   - Implements observability, audit, and incident response controls
   
2. **MCP Security Proxy** (`mcp-proxy`)
   - Security and governance layer for MCP communications
   - Enforces agent authority least privilege
   - Provides centralized policy enforcement using OPA
   - Audits all agent decisions and tool invocations

3. **MCP Servers** (Multiple)
   - **Database MCP Server**: Secure database access with query validation
   - **Filesystem MCP Server**: Controlled file system access with data filtering
   - **API MCP Server**: External API integration with validation
   - Each server runs in isolation with resource quotas

4. **Enterprise Systems**
   - **Enterprise Database**: PostgreSQL with confidential data
   - **Document Repository**: S3-compatible document storage
   - **External APIs**: Third-party services
   - **Audit Log Storage**: Immutable audit trail storage

## New Agentic Controls (From PR #218)

The architecture incorporates five new controls addressing agentic-specific risks:

### AIR-PREV-018: Agent Authority Least Privilege Framework
**Risk Mitigated**: AIR-OP-024 (Agent Action Authorization Bypass)

Implements least privilege principles for AI agent actions:
- OPA-based policy engine with explicit permissions
- Scope-based, time-limited, and revocable agent permissions
- Whitelist-only tool access with parameter validation

### AIR-PREV-019: Tool Chain Validation and Sanitization
**Risk Mitigated**: AIR-OP-025 (Tool Chain Manipulation and Injection)

Validates and sanitizes all tool inputs and outputs:
- Input validation with injection prevention (SQL, command, prompt)
- Output sanitization with PII redaction and secret detection
- Tool integrity verification with signature checking

### AIR-PREV-020: MCP Server Security Governance
**Risk Mitigated**: AIR-OP-026 (MCP Server Supply Chain Compromise)

Establishes MCP server supply chain security:
- Provenance verification and SBOM requirements
- Network segmentation and resource quotas
- Mutual TLS with certificate validation

### AIR-DET-021: Agent Decision Audit and Explainability
**Risk Mitigated**: AIR-OP-027 (Agent State Persistence Poisoning)

Comprehensive audit trail for agent decisions:
- Decision point and tool invocation logging
- Context capture with reasoning and confidence scores
- Real-time monitoring with anomaly detection

### AIR-PREV-022: Multi-Agent Isolation and Segmentation
**Risk Mitigated**: AIR-OP-028 (Multi-Agent Trust Boundary Violations)

Implements isolation between multiple agents:
- Namespace, memory, and process isolation
- Explicit communication channels with validation
- Resource boundaries (CPU, memory, storage, network)

## CALM Compliance

This architecture follows CALM best practices and incorporates feedback from CALM maintainers:

### Controls Structure
- **Externalized Controls**: Controls are defined in separate files under `controls/`
- **Control Requirements**: JSON Schema defining control structure (`controls/requirements/`)
- **Control Configurations**: Specific control implementations (`controls/configurations/`)
- **URL References**: Nodes and relationships reference controls via URLs in `controls[]` arrays

### File Mappings
The `file-mappings.json` file enables CALM tooling like `calm docify` to resolve control URLs to actual files, supporting documentation generation and validation.

### Multi-Document Format
The architecture uses CALM's multi-document format:
- Main architecture in `architectures/`
- Controls in `controls/`
- File mappings at root level

## Using CALM Tooling

### Validate Architecture
```bash
calm validate architectures/agentic-mcp-pattern.json --file-mappings file-mappings.json
```

### Generate Documentation
```bash
calm docify architectures/agentic-mcp-pattern.json --output docs/ --file-mappings file-mappings.json
```

### Visualize Architecture
```bash
calm visualize architectures/agentic-mcp-pattern.json --file-mappings file-mappings.json
```

## Control Implementation Requirements

Each control configuration includes `implementation-requirements` that specify:
- Technical requirements (e.g., policy engines, authentication methods)
- Configuration parameters (e.g., timeouts, retention periods)
- Security controls (e.g., encryption, isolation mechanisms)

These requirements can be mapped to:
- Infrastructure-as-Code templates
- Policy-as-Code definitions
- Configuration management systems
- Compliance frameworks

## Risk and Mitigation Mapping

The architecture addresses the following agentic risks from the FINOS AI Governance Framework:

| Risk ID | Risk Name | Mitigation | Control |
|---------|-----------|------------|---------|
| AIR-OP-024 | Agent Action Authorization Bypass | MI-18 | AIR-PREV-018 |
| AIR-OP-025 | Tool Chain Manipulation and Injection | MI-19 | AIR-PREV-019 |
| AIR-OP-026 | MCP Server Supply Chain Compromise | MI-20 | AIR-PREV-020 |
| AIR-OP-027 | Agent State Persistence Poisoning | MI-21 | AIR-DET-021 |
| AIR-OP-028 | Multi-Agent Trust Boundary Violations | MI-22 | AIR-PREV-022 |

## References

- [FINOS CALM Specification](https://github.com/finos/architecture-as-code)
- [FINOS AI Governance Framework](https://github.com/finos/ai-governance-framework)
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io)
- [FINOS AI Governance Framework PR #218](https://github.com/finos/ai-governance-framework/pull/218) - Agentic Risks & Mitigations

## Contributing

This is a living architecture that will evolve as:
- New agentic risks and mitigations are identified
- MCP specification evolves
- CALM specification is enhanced
- Real-world implementation patterns emerge

Contributions following CALM specification and FINOS governance practices are welcome.

## License

This work is licensed under the same license as the FINOS AI Governance Framework.
