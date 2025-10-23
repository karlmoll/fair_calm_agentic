# Risk, Mitigation, and Control Mapping

This document maps the agentic risks from FINOS AI Governance Framework PR #218 to their mitigations and embedded CALM controls.

## Agentic Risks and Mitigations

### Risk 24: Agent Action Authorization Bypass

**Risk ID**: AIR-OP-024  
**Category**: Operational Risk  
**Description**: AI agents may bypass authorization controls to perform actions beyond their intended scope, potentially accessing sensitive data or systems they shouldn't interact with.

**Mitigation**: MI-18 - Agent Authority Least Privilege Framework  
**Control**: AIR-PREV-018

**Implementation in Architecture**:
- Applied to `mcp-proxy` node
- OPA-based policy engine with default deny
- Explicit permissions required for all tool access
- Applied to all proxy-to-MCP-server relationships

**Key Technical Controls**:
- Policy engine: Open Policy Agent (OPA)
- Default action: deny
- Scope-based permissions with time limits
- Whitelist-only tool access
- Parameter validation and output filtering

---

### Risk 25: Tool Chain Manipulation and Injection

**Risk ID**: AIR-OP-025  
**Category**: Security Risk  
**Description**: Attackers may manipulate or inject malicious code into the tool chain used by AI agents, leading to compromised outputs or unauthorized actions.

**Mitigation**: MI-19 - Tool Chain Validation and Sanitization  
**Control**: AIR-PREV-019

**Implementation in Architecture**:
- Applied to `mcp-proxy` node
- Applied to all MCP server nodes
- Applied to relationships connecting to external systems

**Key Technical Controls**:
- Schema enforcement for all inputs
- Injection prevention: SQL, command, prompt
- Content filtering and size limits
- PII redaction in outputs
- Secret detection
- Tool signature verification
- Dependency scanning

---

### Risk 26: MCP Server Supply Chain Compromise

**Risk ID**: AIR-OP-026  
**Category**: Security Risk  
**Description**: MCP servers in the supply chain may be compromised, introducing malicious code or vulnerabilities into the agent's tool ecosystem.

**Mitigation**: MI-20 - MCP Server Security Governance  
**Control**: AIR-PREV-020

**Implementation in Architecture**:
- Applied to all MCP server nodes
- Server isolation with network segmentation
- Mutual TLS authentication

**Key Technical Controls**:
- Provenance verification required
- SBOM (Software Bill of Materials) mandatory
- Vulnerability scanning
- Trusted registries only
- Network segmentation
- Resource quotas and sandboxing
- Certificate validation with 90-day rotation

---

### Risk 27: Agent State Persistence Poisoning

**Risk ID**: AIR-OP-027  
**Category**: Operational Risk  
**Description**: Attackers may poison the persisted state of AI agents, causing them to make incorrect decisions or take harmful actions based on corrupted historical data.

**Mitigation**: MI-21 - Agent Decision Audit and Explainability  
**Control**: AIR-DET-021

**Implementation in Architecture**:
- Applied to `ai-agent` node
- Applied to `mcp-proxy` node
- Audit trail to `audit-log-store`

**Key Technical Controls**:
- Comprehensive audit logging of all decision points
- Tool invocation tracking
- Context capture for reasoning
- Confidence scores recorded
- Source attribution
- Immutable storage (365 day retention)
- Real-time anomaly detection
- Drift detection

---

### Risk 28: Multi-Agent Trust Boundary Violations

**Risk ID**: AIR-OP-028  
**Category**: Security Risk  
**Description**: In multi-agent systems, agents may violate trust boundaries, accessing or manipulating data and resources belonging to other agents.

**Mitigation**: MI-22 - Multi-Agent Isolation and Segmentation  
**Control**: AIR-PREV-022

**Implementation in Architecture**:
- Applied to all MCP server nodes
- Each server in isolated namespace
- Resource boundaries enforced

**Key Technical Controls**:
- Namespace separation per agent
- Memory and process isolation
- Explicit communication channels only
- Message validation
- Rate limiting between agents
- CPU and memory limits
- Storage quotas
- Network policies

---

## Foundational Controls

In addition to agentic-specific controls, the architecture includes foundational AI governance controls:

### AIR-PREV-001: AI System Risk Assessment
- Comprehensive risk assessment framework
- Applied at system level
- 90-day review cycle

### AIR-PREV-002: Data Filtering From External Knowledge Bases
- Applied to all data access points
- Classification-based filtering
- PII and sensitive data protection
- Applied to: MCP filesystem server, MCP API server, all external connections

### AIR-PREV-003: Model Access Control
- Strong authentication and authorization
- Applied to: AI agent, MCP proxy, all databases
- mTLS, OAuth2, MFA required

### AIR-DET-004: AI System Observability
- Comprehensive monitoring
- OpenTelemetry-based metrics and tracing
- Applied to: AI agent, MCP proxy, all MCP servers
- SLO targets: 99.9% availability, P95 latency < 300ms

### AIR-DET-005: AI System Audit Trail
- Comprehensive audit logging
- JSON format with PII scrubbing
- 365-day retention
- Applied to: AI agent, audit log relationships

### AIR-CORR-001: AI System Incident Response
- Resilience and reliability controls
- Applied to: AI agent
- Timeouts, retries, circuit breakers, bulkhead pattern

---

## Control Distribution Matrix

| Node/Component | Preventative | Detective | Corrective |
|----------------|--------------|-----------|------------|
| AI Agent | - | DET-004, DET-005, DET-021 | CORR-001 |
| MCP Proxy | PREV-018, PREV-019, PREV-003 | DET-004, DET-021 | - |
| MCP Servers (All) | PREV-020, PREV-019, PREV-022 | DET-004 | - |
| Database Server | PREV-020, PREV-019, PREV-022 | DET-004 | - |
| Filesystem Server | PREV-020, PREV-019, PREV-022, PREV-002 | DET-004 | - |
| API Server | PREV-020, PREV-019, PREV-022 | DET-004 | - |
| Enterprise Database | PREV-002, PREV-003 | - | - |
| Document Store | PREV-002, PREV-003 | - | - |
| External APIs | PREV-002 | - | - |
| Audit Log Store | DET-005 | - | - |

---

## Relationship Controls

Controls applied to relationships ensure secure communication:

| Relationship | Controls | Purpose |
|--------------|----------|---------|
| Agent → MCP Proxy | PREV-003 | Authentication |
| Proxy → MCP Servers | PREV-018, PREV-003 | Authorization + Auth |
| MCP Servers → Data Sources | PREV-019, (PREV-002 where applicable) | Validation + Filtering |
| Agent/Proxy → Audit | DET-021, DET-005 | Audit Trail |

---

## Implementation Priorities

### Phase 1: Critical Security Controls
1. AIR-PREV-003 (Model Access Control)
2. AIR-PREV-018 (Agent Authority Least Privilege)
3. AIR-PREV-020 (MCP Server Security Governance)

### Phase 2: Validation and Monitoring
4. AIR-PREV-019 (Tool Chain Validation)
5. AIR-DET-004 (System Observability)
6. AIR-DET-021 (Agent Decision Audit)

### Phase 3: Data Protection and Resilience
7. AIR-PREV-002 (Data Filtering)
8. AIR-PREV-022 (Multi-Agent Isolation)
9. AIR-CORR-001 (Incident Response)

### Phase 4: Governance and Compliance
10. AIR-PREV-001 (Risk Assessment)
11. AIR-DET-005 (Audit Trail)

---

## References

- [FINOS AI Governance Framework](https://air-governance-framework.finos.org/)
- [PR #218: Agentic Risks & Mitigations](https://github.com/finos/ai-governance-framework/pull/218)
- [CALM Specification](https://github.com/finos/architecture-as-code)
- [Model Context Protocol](https://modelcontextprotocol.io)
