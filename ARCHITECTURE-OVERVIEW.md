# Agentic AI Architecture Overview

## Executive Summary

This document provides a comprehensive overview of the agentic AI architecture using Model Context Protocol (MCP) with embedded FINOS AI Governance Framework controls. The architecture represents an enterprise-ready pattern for deploying AI agents with proper security, governance, and compliance controls.

## Architecture Principles

### 1. Security by Design
- **Least Privilege**: Every component operates with minimum necessary permissions
- **Defense in Depth**: Multiple layers of security controls
- **Zero Trust**: Explicit verification at every interaction point

### 2. Governance by Default
- **Policy Enforcement**: Centralized policy engine (OPA) at the MCP Proxy
- **Audit Trail**: Comprehensive, immutable logging of all decisions and actions
- **Explainability**: Capture reasoning and confidence for all agent decisions

### 3. Isolation and Segmentation
- **MCP Server Isolation**: Each server runs in its own namespace
- **Resource Boundaries**: CPU, memory, and storage quotas enforced
- **Network Segmentation**: Controlled communication paths

## Architecture Layers

### Layer 1: User Interaction
```
User ←→ AI Agent Application
```
The AI agent is the user-facing component that:
- Processes natural language requests
- Determines which tools are needed
- Orchestrates tool calls through MCP
- Presents results to users

**Controls Applied**: Observability (DET-004), Audit Trail (DET-005), Incident Response (CORR-001), Decision Audit (DET-021)

### Layer 2: Security and Governance
```
AI Agent ←→ MCP Security Proxy ←→ MCP Servers
```
The MCP Proxy is the critical security layer that:
- Authenticates all requests (mTLS)
- Enforces authorization policies (OPA)
- Validates and sanitizes inputs/outputs
- Logs all policy decisions
- Rate limits and monitors traffic

**Controls Applied**: Agent Authority (PREV-018), Tool Chain Validation (PREV-019), Model Access Control (PREV-003), Observability (DET-004), Decision Audit (DET-021)

### Layer 3: Tool Execution
```
MCP Servers ←→ Enterprise Systems
```
MCP Servers provide isolated, controlled access to:
- **Database Server**: Executes validated SQL queries
- **Filesystem Server**: Reads/searches documents with content filtering
- **API Server**: Calls external APIs with response validation

**Controls Applied**: MCP Server Security (PREV-020), Tool Chain Validation (PREV-019), Multi-Agent Isolation (PREV-022), Observability (DET-004), Data Filtering (PREV-002)

### Layer 4: Data and Integration
```
Enterprise Systems: Databases, Documents, External APIs
```
Backend systems that:
- Store enterprise data with classification
- Enforce access controls
- Support compliance requirements

**Controls Applied**: Data Filtering (PREV-002), Model Access Control (PREV-003)

### Layer 5: Audit and Monitoring
```
All Components ←→ Audit Log Store
```
Centralized, immutable audit storage that:
- Captures all decisions and actions
- Stores for 365 days minimum
- Enables forensics and compliance
- Supports explainability requirements

**Controls Applied**: Audit Trail (DET-005), Decision Audit (DET-021)

## Data Flow Example

### Scenario: Agent Query to Database

1. **User Request**
   ```
   User: "What were our top products last quarter?"
   ```

2. **Agent Processing** (ai-agent)
   - Agent determines needs database query
   - Logs intent and reasoning
   - Calls MCP Proxy with tool request
   - **Controls**: DET-004, DET-005, DET-021

3. **Policy Enforcement** (mcp-proxy)
   - Validates agent authentication (mTLS)
   - Checks OPA policy for authorization
   - Validates query structure and parameters
   - Logs policy decision
   - Routes to Database MCP Server
   - **Controls**: PREV-018, PREV-019, PREV-003, DET-004, DET-021

4. **Tool Execution** (mcp-server-database)
   - Validates SQL query structure
   - Checks for injection patterns
   - Executes query with service account
   - Filters results based on data classification
   - **Controls**: PREV-020, PREV-019, PREV-022, DET-004

5. **Data Access** (enterprise-database)
   - Executes query with row-level security
   - Returns results
   - **Controls**: PREV-002, PREV-003

6. **Response Processing** (mcp-proxy)
   - Sanitizes response data
   - Checks for PII/secrets
   - Returns to agent
   - Logs complete interaction
   - **Controls**: PREV-019, DET-021

7. **Agent Response** (ai-agent)
   - Formats results for user
   - Logs final response
   - Returns to user
   - **Controls**: DET-004, DET-005, DET-021

8. **Audit Recording** (all components → audit-log-store)
   - Immutable log entry created
   - Includes: request, reasoning, policy decisions, tool calls, response
   - **Controls**: DET-005, DET-021

## Security Boundaries

### Trust Boundaries

1. **User ↔ Agent**: User authentication and session management
2. **Agent ↔ Proxy**: mTLS authentication, policy enforcement
3. **Proxy ↔ MCP Servers**: mTLS, authorization checks
4. **MCP Servers ↔ Data**: Service accounts, data classification
5. **Between MCP Servers**: Network isolation, no direct communication

### Network Segmentation

```
┌─────────────────────────────────────────────────┐
│  User Network                                   │
│  ┌──────────────┐                              │
│  │  AI Agent    │                              │
│  └──────┬───────┘                              │
└─────────┼──────────────────────────────────────┘
          │ mTLS
┌─────────┼──────────────────────────────────────┐
│  DMZ    │                                       │
│  ┌──────▼───────┐                              │
│  │  MCP Proxy   │                              │
│  └──────┬───────┘                              │
└─────────┼──────────────────────────────────────┘
          │ mTLS, Policy Enforcement
┌─────────┼──────────────────────────────────────┐
│  MCP    │                                       │
│  ┌──────▼─────────┬──────────────┬───────────┐│
│  │  DB MCP Server │ FS MCP Server│API Server ││
│  └──────┬─────────┴──────┬───────┴─────┬─────┘│
└─────────┼────────────────┼─────────────┼──────┘
          │                │             │
┌─────────┼────────────────┼─────────────┼──────┐
│  Data   │                │             │       │
│  ┌──────▼──────┐  ┌──────▼──────┐ ┌───▼────┐ │
│  │  Database   │  │  Documents  │ │External│ │
│  └─────────────┘  └─────────────┘ └────────┘ │
└──────────────────────────────────────────────┘
```

## Agentic Risk Mitigation

The architecture specifically addresses the five agentic risks identified in FINOS AI Governance Framework PR #218:

### 1. AIR-OP-024: Agent Action Authorization Bypass
**Mitigation Strategy**: 
- MCP Proxy with OPA policy engine
- Explicit permissions required for every tool
- Time-limited, scope-based authorization
- Continuous authorization checks

**Architecture Implementation**:
- AIR-PREV-018 control on MCP Proxy
- Policy enforcement on all proxy-to-server relationships

### 2. AIR-OP-025: Tool Chain Manipulation and Injection
**Mitigation Strategy**:
- Input validation with schema enforcement
- Injection pattern detection (SQL, command, prompt)
- Output sanitization with PII/secret detection
- Tool signature verification

**Architecture Implementation**:
- AIR-PREV-019 control on MCP Proxy and all MCP Servers
- Applied to all data flows

### 3. AIR-OP-026: MCP Server Supply Chain Compromise
**Mitigation Strategy**:
- Provenance verification for all MCP servers
- SBOM requirements
- Vulnerability scanning
- Trusted registry enforcement

**Architecture Implementation**:
- AIR-PREV-020 control on all MCP Servers
- Network segmentation and sandboxing

### 4. AIR-OP-027: Agent State Persistence Poisoning
**Mitigation Strategy**:
- Comprehensive audit of all decisions
- Context and reasoning capture
- Anomaly and drift detection
- Immutable audit storage

**Architecture Implementation**:
- AIR-DET-021 control on Agent and Proxy
- Dedicated audit-log-store with immutability

### 5. AIR-OP-028: Multi-Agent Trust Boundary Violations
**Mitigation Strategy**:
- Namespace isolation per MCP server
- Resource quotas (CPU, memory, storage)
- Explicit communication channels only
- Network policies between agents

**Architecture Implementation**:
- AIR-PREV-022 control on all MCP Servers
- Separate namespaces for each server

## Deployment Considerations

### Infrastructure Requirements

**Kubernetes Cluster**:
- Namespaces: One per MCP server + shared services
- Network Policies: Enforce communication boundaries
- Resource Quotas: CPU/memory limits per namespace
- Pod Security Policies: Sandboxing and privilege restrictions

**Policy Engine**:
- Open Policy Agent (OPA) deployed as sidecar to MCP Proxy
- Policy bundles loaded from secure repository
- Policy decision logs sent to audit store

**Observability Stack**:
- OpenTelemetry Collector for metrics and traces
- Centralized logging (e.g., ELK, Splunk)
- Alerting for security events

**Audit Storage**:
- Immutable storage (e.g., S3 with object lock)
- 365-day retention minimum
- Encryption at rest and in transit

### Scaling Considerations

**Horizontal Scaling**:
- AI Agent: Multiple replicas behind load balancer
- MCP Proxy: Multiple replicas with session affinity
- MCP Servers: Scale independently based on load

**Performance**:
- SLO targets: 99.9% availability, P95 latency < 300ms
- Circuit breakers prevent cascade failures
- Caching for repeated queries (with policy checks)

### Security Hardening

**Certificate Management**:
- mTLS certificates for all components
- 90-day rotation cycle
- Automated certificate provisioning

**Secret Management**:
- External secret store (e.g., Vault, AWS Secrets Manager)
- No secrets in code or config
- Short-lived credentials where possible

**Network Security**:
- Ingress firewall rules
- Egress control for external APIs
- DDoS protection at load balancer

## Compliance and Audit

### Regulatory Mapping

The architecture supports various regulatory requirements:

**GDPR**:
- Data classification and minimization (PREV-002)
- PII detection and redaction (PREV-019)
- Audit trail (DET-005)
- Right to explanation (DET-021)

**SOC 2**:
- Access controls (PREV-003, PREV-018)
- Audit logging (DET-004, DET-005, DET-021)
- Incident response (CORR-001)
- Security monitoring (DET-004)

**FFIEC**:
- Risk assessment (PREV-001)
- Access controls (PREV-003, PREV-018)
- Audit trail (DET-005, DET-021)
- Incident response (CORR-001)

### Audit Evidence

The architecture automatically generates audit evidence for:
- All agent decisions and reasoning
- Policy enforcement decisions
- Tool invocations and parameters
- Data access patterns
- Security events
- Configuration changes

### Compliance Reporting

Standard reports available:
- Agent activity by user/time/tool
- Policy violation attempts
- Data access by classification
- Security event timeline
- Performance and availability SLOs

## Evolution and Extensibility

### Adding New MCP Servers

To add a new MCP server:
1. Create new node definition in architecture
2. Apply appropriate controls (PREV-020, PREV-019, PREV-022 minimum)
3. Define isolation namespace
4. Create relationships through MCP Proxy
5. Define OPA policies for authorization
6. Update audit configuration

### Adding New Tools

To add a new tool to existing MCP server:
1. Update MCP server tool list
2. Define tool schema
3. Create OPA policies for tool authorization
4. Add input validation rules
5. Configure output sanitization
6. Update audit categories if needed

### Custom Controls

Organizations can extend the control framework:
1. Create new control configuration in `controls/configurations/`
2. Reference control requirement schema
3. Add to `file-mappings.json`
4. Apply to nodes/relationships via `controls[]` array
5. Implement in infrastructure

## References

- [FINOS CALM Specification](https://github.com/finos/architecture-as-code)
- [FINOS AI Governance Framework](https://air-governance-framework.finos.org/)
- [Model Context Protocol](https://modelcontextprotocol.io)
- [Open Policy Agent](https://www.openpolicyagent.org/)
- [OpenTelemetry](https://opentelemetry.io/)

## Acknowledgments

This architecture unifies work from:
- FINOS AI Governance Framework contributors (PR #218)
- CALM maintainers (feedback on PR #7)
- MCP specification authors
- Enterprise AI practitioners

---

**Version**: 1.0.0  
**Date**: 2025-10-23  
**Status**: Reference Architecture
