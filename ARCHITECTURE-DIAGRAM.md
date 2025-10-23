# Agentic AI with MCP Architecture - Visual Diagram

## High-Level Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                          USER INTERACTION LAYER                             │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                       AI Agent Application                           │  │
│  │                                                                      │  │
│  │  Controls: DET-004 (Observability)                                  │  │
│  │            DET-005 (Audit Trail)                                    │  │
│  │            CORR-001 (Incident Response)                             │  │
│  │            DET-021 (Decision Audit)                                 │  │
│  │                                                                      │  │
│  │  • Processes user requests                                          │  │
│  │  • Determines tool requirements                                     │  │
│  │  • Orchestrates MCP tool calls                                      │  │
│  │  • Logs reasoning and decisions                                     │  │
│  └──────────────────────┬───────────────────────────────────────────────┘  │
│                         │ mTLS + HTTPS                                     │
└─────────────────────────┼────────────────────────────────────────────────┘
                          │
┌─────────────────────────┼────────────────────────────────────────────────┐
│                         │     SECURITY & GOVERNANCE LAYER                  │
│                         │                                                  │
│  ┌──────────────────────▼──────────────────────────────────────────────┐  │
│  │                    MCP Security Proxy                               │  │
│  │                                                                      │  │
│  │  Controls: PREV-018 (Agent Authority Least Privilege)              │  │
│  │            PREV-019 (Tool Chain Validation)                         │  │
│  │            PREV-003 (Model Access Control)                          │  │
│  │            DET-004 (Observability)                                  │  │
│  │            DET-021 (Decision Audit)                                 │  │
│  │                                                                      │  │
│  │  • Policy Engine: Open Policy Agent (OPA)                           │  │
│  │  • Authentication: mTLS                                             │  │
│  │  • Input/Output Validation                                          │  │
│  │  • PII/Secret Detection                                             │  │
│  │  • Authorization Enforcement                                        │  │
│  │  • Complete Audit Logging                                           │  │
│  └───────┬────────────────────┬────────────────────┬───────────────────┘  │
│          │                    │                    │                       │
│          │ Policy Check       │ Policy Check       │ Policy Check          │
│          │ mTLS               │ mTLS               │ mTLS                  │
└──────────┼────────────────────┼────────────────────┼───────────────────────┘
           │                    │                    │
┌──────────┼────────────────────┼────────────────────┼───────────────────────┐
│          │    TOOL EXECUTION LAYER                 │                       │
│          │ (Isolated Namespaces)                   │                       │
│          │                    │                    │                       │
│  ┌───────▼─────────┐  ┌───────▼──────────┐  ┌────▼──────────────┐         │
│  │  Database MCP   │  │ Filesystem MCP   │  │   API MCP         │         │
│  │     Server      │  │     Server       │  │   Server          │         │
│  │                 │  │                  │  │                   │         │
│  │ Controls:       │  │ Controls:        │  │ Controls:         │         │
│  │ • PREV-020      │  │ • PREV-020       │  │ • PREV-020        │         │
│  │ • PREV-019      │  │ • PREV-019       │  │ • PREV-019        │         │
│  │ • PREV-022      │  │ • PREV-022       │  │ • PREV-022        │         │
│  │ • DET-004       │  │ • PREV-002       │  │ • DET-004         │         │
│  │                 │  │ • DET-004        │  │                   │         │
│  │                 │  │                  │  │                   │         │
│  │ Tools:          │  │ Tools:           │  │ Tools:            │         │
│  │ • query_db      │  │ • read_file      │  │ • call_api        │         │
│  │ • get_schema    │  │ • list_dir       │  │ • get_schema      │         │
│  │ • execute_query │  │ • search_files   │  │                   │         │
│  └────────┬────────┘  └─────────┬────────┘  └─────────┬─────────┘         │
│           │                     │                      │                   │
│           │ TCP/JDBC            │ HTTPS                │ HTTPS             │
└───────────┼─────────────────────┼──────────────────────┼───────────────────┘
            │                     │                      │
┌───────────┼─────────────────────┼──────────────────────┼───────────────────┐
│           │   DATA & INTEGRATION LAYER                 │                   │
│           │                     │                      │                   │
│  ┌────────▼──────────┐  ┌───────▼──────────┐  ┌───────▼────────────┐      │
│  │   Enterprise      │  │    Document      │  │  External APIs     │      │
│  │    Database       │  │   Repository     │  │   (Third-Party)    │      │
│  │                   │  │                  │  │                    │      │
│  │ Controls:         │  │ Controls:        │  │ Controls:          │      │
│  │ • PREV-002        │  │ • PREV-002       │  │ • PREV-002         │      │
│  │ • PREV-003        │  │ • PREV-003       │  │                    │      │
│  │                   │  │                  │  │                    │      │
│  │ Type: PostgreSQL  │  │ Type: S3         │  │ Type: REST APIs    │      │
│  │ Class:            │  │ Class:           │  │ Class:             │      │
│  │ Confidential      │  │ Internal         │  │ Public             │      │
│  └───────────────────┘  └──────────────────┘  └────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

                                     │
                                     │ Audit Events
                                     │ (Async, Immutable)
                                     │
┌────────────────────────────────────▼─────────────────────────────────────┐
│                      AUDIT & MONITORING LAYER                            │
│                                                                           │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │                   Audit Log Storage                                │  │
│  │                                                                    │  │
│  │  Controls: DET-005 (Audit Trail)                                  │  │
│  │                                                                    │  │
│  │  • Immutable storage                                              │  │
│  │  • 365-day retention                                              │  │
│  │  • Complete decision trail                                        │  │
│  │  • Policy enforcement logs                                        │  │
│  │  • Tool invocation records                                        │  │
│  │  • Classification: Restricted                                     │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

## Control Distribution

### Legend
- **PREV-xxx**: Preventative Controls (proactive security)
- **DET-xxx**: Detective Controls (monitoring and detection)
- **CORR-xxx**: Corrective Controls (incident response)

### Node Control Mapping

```
┌─────────────────────┬──────────┬──────────┬──────────┐
│ Node                │ PREV     │ DET      │ CORR     │
├─────────────────────┼──────────┼──────────┼──────────┤
│ AI Agent            │ -        │ 004, 005 │ 001      │
│                     │          │ 021      │          │
├─────────────────────┼──────────┼──────────┼──────────┤
│ MCP Proxy           │ 018, 019 │ 004, 021 │ -        │
│                     │ 003      │          │          │
├─────────────────────┼──────────┼──────────┼──────────┤
│ Database MCP Server │ 020, 019 │ 004      │ -        │
│                     │ 022      │          │          │
├─────────────────────┼──────────┼──────────┼──────────┤
│ Filesystem Server   │ 020, 019 │ 004      │ -        │
│                     │ 022, 002 │          │          │
├─────────────────────┼──────────┼──────────┼──────────┤
│ API MCP Server      │ 020, 019 │ 004      │ -        │
│                     │ 022      │          │          │
├─────────────────────┼──────────┼──────────┼──────────┤
│ Enterprise Database │ 002, 003 │ -        │ -        │
├─────────────────────┼──────────┼──────────┼──────────┤
│ Document Store      │ 002, 003 │ -        │ -        │
├─────────────────────┼──────────┼──────────┼──────────┤
│ External APIs       │ 002      │ -        │ -        │
├─────────────────────┼──────────┼──────────┼──────────┤
│ Audit Log Store     │ -        │ 005      │ -        │
└─────────────────────┴──────────┴──────────┴──────────┘
```

## Data Flow: Database Query Example

```
1. User Request
   ↓
   "What were our top products last quarter?"

2. AI Agent (ai-agent)
   ↓ Logs: Intent, reasoning, tool selection
   ↓ Controls: DET-004, DET-005, DET-021
   ↓
   MCP Request: {tool: "query_database", params: {...}}

3. MCP Proxy (mcp-proxy)
   ↓ Authenticates: mTLS certificate validation
   ↓ Authorizes: OPA policy check (PREV-018)
   ↓ Validates: Input schema, injection check (PREV-019)
   ↓ Logs: Policy decision, authorization result
   ↓ Controls: PREV-018, PREV-019, PREV-003, DET-021
   ↓
   Forwards to Database MCP Server

4. Database MCP Server (mcp-server-database)
   ↓ Validates: SQL structure, parameters
   ↓ Executes: Query on enterprise database
   ↓ Filters: Results by classification (PREV-002)
   ↓ Controls: PREV-020, PREV-019, PREV-022, DET-004
   ↓
   Returns results

5. Enterprise Database (enterprise-database)
   ↓ Enforces: Row-level security
   ↓ Controls: PREV-002, PREV-003
   ↓
   Returns data

6. MCP Proxy (return path)
   ↓ Sanitizes: PII detection, secret scanning (PREV-019)
   ↓ Logs: Complete interaction trace
   ↓ Controls: PREV-019, DET-021
   ↓
   Returns to Agent

7. AI Agent (ai-agent)
   ↓ Formats: Results for user
   ↓ Logs: Final response
   ↓ Controls: DET-004, DET-005, DET-021
   ↓
   Displays to User

8. Audit Trail (all components → audit-log-store)
   ↓ Records: Complete decision chain
   ↓ Stores: Immutably for 365 days
   ↓ Controls: DET-005, DET-021
```

## Risk Mitigation Flow

```
┌────────────────────────────────────────────────────────────────┐
│                    AGENTIC RISKS (PR #218)                     │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────┐
│ AIR-OP-024: Authorization Bypass                               │
│ AIR-OP-025: Tool Chain Manipulation                            │
│ AIR-OP-026: Supply Chain Compromise                            │
│ AIR-OP-027: State Persistence Poisoning                        │
│ AIR-OP-028: Trust Boundary Violations                          │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────┐
│                 MITIGATIONS (MI-18 through MI-22)              │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────┐
│              CALM CONTROLS (AIR-PREV/DET-xxx)                  │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────┐
│           ARCHITECTURE IMPLEMENTATION                          │
│   • MCP Proxy with OPA                                         │
│   • Isolated MCP Servers                                       │
│   • Input/Output Validation                                    │
│   • Comprehensive Audit                                        │
│   • Multi-layer Security                                       │
└────────────────────────────────────────────────────────────────┘
```

## Network Topology

```
Internet/Users
      │
      │ HTTPS (443)
      │
┌─────▼──────────────────────────────────────┐
│  Load Balancer / API Gateway               │
│  • TLS Termination                         │
│  • DDoS Protection                         │
└─────┬──────────────────────────────────────┘
      │
      │ Internal Network
      │
┌─────▼──────────────────────────────────────┐
│  AI Agent Cluster                          │
│  • Kubernetes Deployment                   │
│  • Multiple Replicas                       │
│  • Health Checks                           │
└─────┬──────────────────────────────────────┘
      │
      │ mTLS (8443)
      │
┌─────▼──────────────────────────────────────┐
│  MCP Proxy Cluster                         │
│  • OPA Sidecar                             │
│  • Policy Enforcement                      │
│  • Session Affinity                        │
└─────┬─────────┬─────────┬──────────────────┘
      │         │         │
      │ (8444)  │ (8444)  │ (8444)
      │         │         │
    ┌─▼───┐  ┌──▼──┐  ┌──▼──┐
    │ DB  │  │ FS  │  │ API │
    │ MCP │  │ MCP │  │ MCP │
    │ NS  │  │ NS  │  │ NS  │
    └─┬───┘  └──┬──┘  └──┬──┘
      │         │         │
    ┌─▼───┐  ┌──▼──┐  ┌──▼──┐
    │ DB  │  │ S3  │  │ Ext │
    │     │  │     │  │ API │
    └─────┘  └─────┘  └─────┘

NS = Isolated Namespace
```

## Key Features

### ✅ Security
- mTLS authentication on all internal connections
- OPA-based policy enforcement
- Input validation and output sanitization
- PII and secret detection
- Network segmentation

### ✅ Governance
- Least privilege access control
- Comprehensive audit trail
- Policy-as-code with OPA
- Decision explainability
- Compliance mapping

### ✅ Resilience
- Circuit breakers and timeouts
- Retry with exponential backoff
- Bulkhead pattern for isolation
- Resource quotas per namespace
- Health checks and monitoring

### ✅ Observability
- OpenTelemetry metrics and traces
- Structured JSON logging
- Real-time alerting
- Anomaly detection
- SLO tracking (99.9% availability, P95 < 300ms)

### ✅ Scalability
- Horizontal scaling for all components
- Load balancing
- Connection pooling
- Caching (with policy checks)
- Independent MCP server scaling

---

## File References

- **Architecture**: `architectures/agentic-mcp-pattern.json`
- **Controls**: `controls/configurations/*.json`
- **Documentation**: `README.md`, `ARCHITECTURE-OVERVIEW.md`, `RISK-MAPPING.md`
- **Tooling**: `file-mappings.json`
