<div align="center">

<!-- Animated Gradient Wave Hero Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:312E81,70:0284C7,100:FF9900&height=260&section=header&text=AWS%20AgentCore&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=Intelligent%20Customer%20Support%20AI%20Platform&descSize=21&descAlignY=62&animation=fadeIn" width="100%" alt="AWS AgentCore - Intelligent Customer Support AI Platform" />

<!-- Project Title & Animated Typing Subtitle -->
<h1>AWS AgentCore – Intelligent Customer Support AI Platform</h1>

<a href="https://github.com/manivelk036-boop/AWS__PROJECT">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=23&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=780&height=48&lines=Next-Generation+Agentic+AI;Powered+by+Amazon+Bedrock+AgentCore;Intelligent+Customer+Support+Automation;Persistent+Memory+and+Secure+Authentication;Policy-Driven+AI+Governance;From+Conversation+to+Intelligent+Action" alt="Animated Typing Taglines" />
</a>

<br/>

<!-- Animated & Technology Status Badges -->
<p>
  <img src="https://img.shields.io/badge/Amazon_Bedrock-AgentCore-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon Bedrock AgentCore" />
  <img src="https://img.shields.io/badge/Foundation_Model-Amazon_Nova_2_Lite-0F172A?style=for-the-badge&logo=amazonaws&logoColor=FF9900" alt="Amazon Nova 2 Lite" />
  <img src="https://img.shields.io/badge/Framework-Strands_Agents_SDK-7C3AED?style=for-the-badge&logo=python&logoColor=white" alt="Strands Agents SDK" />
  <img src="https://img.shields.io/badge/Protocol-MCP_Streamable_HTTP-0284C7?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/Governance-Cedar_Policy_Engine-10B981?style=for-the-badge&logo=shield&logoColor=white" alt="Cedar Policy Engine" />
</p>

<!-- Repository Statistics & Status Badges -->
<p>
  <a href="https://github.com/manivelk036-boop/AWS__PROJECT/stargazers">
    <img src="https://img.shields.io/github/stars/manivelk036-boop/AWS__PROJECT?style=flat-square&color=FF9900&label=Stars" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/manivelk036-boop/AWS__PROJECT/network/members">
    <img src="https://img.shields.io/github/forks/manivelk036-boop/AWS__PROJECT?style=flat-square&color=0284C7&label=Forks" alt="GitHub Forks" />
  </a>
  <a href="https://github.com/manivelk036-boop/AWS__PROJECT/commits/main">
    <img src="https://img.shields.io/github/last-commit/manivelk036-boop/AWS__PROJECT?style=flat-square&color=7C3AED&label=Last%20Commit" alt="Last Commit" />
  </a>
  <img src="https://img.shields.io/github/repo-size/manivelk036-boop/AWS__PROJECT?style=flat-square&color=334155&label=Repo%20Size" alt="Repo Size" />
  <img src="https://img.shields.io/github/languages/top/manivelk036-boop/AWS__PROJECT?style=flat-square&color=38BDF8" alt="Top Language" />
  <img src="https://img.shields.io/badge/Status-Workshop_Prototype-F59E0B?style=flat-square" alt="Workshop Prototype" />
  <img src="https://img.shields.io/badge/Labs_Verified-8%2F10_Full_%7C_1%2F10_Partial-22C55E?style=flat-square" alt="Labs Progress" />
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12+" />
</p>

<!-- Centered Section Navigation -->
<p>
  <a href="#-project-introduction">Overview</a> •
  <a href="#-complete-aws-workshop-journey">Workshop Journey</a> •
  <a href="#-complete-system-architecture">Architecture</a> •
  <a href="#-additional-technical-diagrams">Diagrams</a> •
  <a href="#-technology-showcase">Tech Stack</a> •
  <a href="#-real-project-structure">Project Structure</a> •
  <a href="#-installation-and-setup">Setup</a> •
  <a href="#-interactive-testing-showcase">Testing</a> •
  <a href="#-engineering-challenges-and-solutions">Challenges</a> •
  <a href="#-security-and-privacy">Security</a> •
  <a href="#-project-progress-dashboard">Progress</a> •
  <a href="#-future-roadmap">Roadmap</a> •
  <a href="#-developer-profile">Developer</a>
</p>

<img src="assets/wave-divider.svg" width="100%" alt="Animated AWS Gradient Wave Divider" />

</div>

---

## 📖 Project Introduction

### Executive Overview

**AWS AgentCore – Intelligent Customer Support AI Platform** is an end-to-end, cloud-native agentic AI system built on **Amazon Bedrock AgentCore**, the **Strands Agents SDK**, and **Amazon Nova 2 Lite** (`global.amazon.nova-2-lite-v1:0`). Designed across a progressive 10-lab AWS engineering workshop, the platform evolves from a local conversational agent into a **secure, memory-enabled, policy-governed, observable, and tool-augmented multi-agent architecture**.

It combines two complementary AgentCore execution patterns:
1. **`CustomerSupport` (Code-First Runtime):** A streaming Python agent deployed on AgentCore Runtime (`V2` microVM snapshots) with Cognito JWT authentication, actor-isolated short- and long-term memory, a Flask + Server-Sent Events (SSE) web interface, and MCP Gateway tools protected by **Cedar authorization policies**.
2. **`OrderResearch` (Zero-Code Harness):** A declarative YAML-configured research agent powered by AgentCore Harness, using OAuth 2.0 `CLIENT_CREDENTIALS` M2M authentication to query Gateway tools and generate structured warranty comparison reports inside an isolated sandbox.

---

### Problem Statement

Modern e-commerce customer support teams struggle with fragmented systems and rigid automation:
- **Stateless Chatbots:** Traditional bots forget customer preferences, product inquiries, and context once a chat window closes.
- **Uncontrolled Tool Execution:** Granting LLMs direct access to refund or order APIs without deterministic guardrails creates severe financial and compliance risks.
- **Isolated Knowledge:** Static FAQ bots cannot dynamically check live warranty status, look up store policies, or retrieve current external information with verifiable citations.
- **Security & Multi-Tenancy Gaps:** Without strict identity propagation (`sub` claim isolation), user conversation histories and tool permissions can leak across sessions.

---

### Proposed Solution

This project implements a **layered agentic architecture** where every step—from user sign-in to downstream Lambda execution—is decoupled, authenticated, and governed:

- **Reasoning & Streaming Core:** Strands Agents SDK + Amazon Nova 2 Lite on Bedrock AgentCore Runtime with real-time `stream_async` SSE responses.
- **Persistent Actor-Isolated Memory:** AgentCore Memory combining `SEMANTIC` user facts (`/users/{actorId}/facts`) and `SUMMARIZATION` session summaries (`/summaries/{actorId}/{sessionId}`).
- **Standardized Tooling via MCP:** AgentCore Gateway exposing AWS Lambda functions (`WarrantyCheck`, `ProcessRefund`) and a managed `WebSearch` connector over Streamable HTTP.
- **Deterministic AI Governance:** AgentCore Policy Engine enforcing **Cedar** `permit` and `forbid` rules before any Gateway tool executes.
- **Identity & Observability:** Amazon Cognito `CUSTOM_JWT` authorizers on both Runtime and Gateway, paired with OpenTelemetry instrumentation (`aws-opentelemetry-distro`) and AgentCore `QualityMonitor` online evaluation configuration.

---

### Project Objectives

1. Build a production-patterned conversational support agent using **Bedrock AgentCore** and **Strands Agents SDK**.
2. Maintain **cross-session customer context** safely without leaking data between actors or fabricating ownership.
3. Unify internal AWS Lambda tools and external web search behind an authenticated **Model Context Protocol (MCP) Gateway**.
4. Enforce **deterministic business rules** (such as refund dollar caps and reason requirements) outside the LLM prompt using **Cedar policies**.
5. Deliver a responsive **Flask + JavaScript SSE web client** integrated with Amazon Cognito.
6. Demonstrate **zero-code autonomous research workflows** using AgentCore Harness and OAuth M2M credentials.
7. Instrument distributed tracing and document **honest verification boundaries** across all 10 workshop labs.

---

### Real-World Business Applications

| Domain | Use Case Enabled by This Architecture |
| :--- | :--- |
| **E-Commerce Support** | Instant product lookup, category-specific return policy guidance, and automated warranty verification |
| **Financial Guardrails** | Policy-enforced autonomous micro-refunds (`< $100` for defective items) while blocking high-value or non-defective requests |
| **Customer Experience (CX)** | Cross-session personalization that remembers customer context while respecting privacy boundaries |
| **Operations & Research** | Automated multi-product warranty audits and structured markdown/report generation via AgentCore Harness |
| **Compliance & Security** | Auditable, default-deny Cedar policy enforcement and JWT-authenticated tool invocations |

---

### Agentic AI vs. Traditional Rule-Based Chatbots

| Dimension | Traditional Rule-Based Chatbot | AWS AgentCore Agentic AI Platform |
| :--- | :--- | :--- |
| **Control Flow** | Hardcoded decision trees & regex intent matching | Dynamic LLM reasoning with **Amazon Nova 2 Lite** & tool selection |
| **Memory** | Ephemeral single-turn or brittle session variables | Actor-isolated **Semantic** + **Summarization** memory across sessions |
| **Tool Integration** | Tightly coupled REST wrappers per endpoint | Standardized **MCP Gateway** discovery for Lambda & external connectors |
| **Safety & Governance** | Prompt-only instructions (easily bypassed) | Externalized **Cedar Policy Engine** (`permit`/`forbid`) at the Gateway boundary |
| **Security** | Shared API keys or weak session cookies | End-to-end **Amazon Cognito JWT** & **OAuth M2M** propagation |
| **Adaptability** | Requires code edits for every new intent | Zero-code Harness (`harness.yaml`) + dynamic UTC-aware system prompts |

---

### Benefits for Customer Support Teams

- **Faster Resolution Times:** Automated catalog, return-policy, and warranty lookups eliminate manual tab switching.
- **Zero Policy Drift:** Refund limits and eligibility checks are enforced deterministically by Cedar rather than relying solely on LLM obedience.
- **Reduced Repetition for Customers:** Cross-session semantic memory recalls verified customer context across visits.
- **Real-Time Responsiveness:** Asynchronous token streaming (`text/event-stream`) keeps user-perceived latency low.
- **Full Auditability:** OpenTelemetry traces and CloudWatch logs provide visibility into tool calls, latencies, and errors.

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 🧭 Complete AWS Workshop Journey

This repository captures the complete 10-lab engineering progression from initial runtime bootstrap to policy-governed, date-aware agentic workflows.

```mermaid
flowchart LR
    classDef done fill:#065F46,stroke:#10B981,color:#ECFDF5,stroke-width:2px
    classDef partial fill:#78350F,stroke:#F59E0B,color:#FEF3C7,stroke-width:2px
    classDef pending fill:#1E293B,stroke:#64748B,color:#CBD5E1,stroke-width:2px

    L1["Lab 01<br/>Runtime"]:::done --> L2["Lab 02<br/>Memory"]:::done
    L2 --> L3["Lab 03<br/>Gateway"]:::done
    L3 --> L4["Lab 04<br/>Identity"]:::done
    L4 --> L5["Lab 05<br/>Observability"]:::partial
    L5 --> L6["Lab 06<br/>Web App"]:::done
    L6 --> L7["Lab 07<br/>Cedar Policy"]:::done
    L7 --> L8["Lab 08<br/>Harness"]:::done
    L8 --> L9["Lab 09<br/>Optimization"]:::pending
    L9 --> L10["Lab 10<br/>Web Search"]:::done
```

---

### Lab 01 – AgentCore Runtime

**Core Focus:** Building and deploying the foundational streaming agent runtime using Python, the Strands Agents SDK, and Amazon Bedrock.

- **Strands Agents SDK & Runtime Contract:** Implemented in [`app/CustomerSupport/main.py`](app/CustomerSupport/main.py) using `BedrockAgentCoreApp` (`@app.entrypoint` + `app.run()`), exposing `POST /invocations` and `GET /ping` on port `8080` for ARM64 Linux deployment.
- **Foundation Model Integration:** Configured in [`app/CustomerSupport/model/load.py`](app/CustomerSupport/model/load.py) via `strands.models.bedrock.BedrockModel`.
- **Amazon Nova Model Configuration:** Uses `global.amazon.nova-2-lite-v1:0` with IAM execution role credentials.
- **Local Product Information Tools:** `@tool def get_product_info(query: str)` searches a 5-item store catalog (`PROD-001` Wireless Headphones, `PROD-002` Smart Watch, `PROD-003` Laptop Stand, `PROD-004` USB-C Hub, `PROD-005` Mechanical Keyboard) by exact ID or keyword across name, description, and category.
- **Return Policy Tools:** `@tool def get_return_policy(product_category: str)` returns structured return windows, conditions, and refund terms for `electronics` (30 days), `accessories` (14 days), and `audio` (30 days; defective only after 15 days).
- **Runtime Deployment & Invocation:** Packaged via `CodeZip` (`PYTHON_3_14`, `platformVersion: V2`) in [`agentcore/agentcore.json`](agentcore/agentcore.json). Supports local hot-reload testing (`agentcore dev`) and cloud invocation (`agentcore deploy` / `agentcore invoke`).
- **Streaming AI Responses:** `agent.stream_async(payload.get("prompt"))` yields string data chunks over `text/event-stream`, which can also be unwrapped on the CLI using [`sse.jq`](sse.jq).

---

### Lab 02 – AgentCore Memory

**Core Focus:** Adding persistent, actor-isolated short-term and long-term conversational memory across sessions.

- **Short-Term Conversational Context:** Managed per `session_id` within `AgentCoreMemorySessionManager`, keeping multi-turn dialog coherent.
- **Long-Term Semantic Memory:** Configured in [`agentcore/agentcore.json`](agentcore/agentcore.json) (`SharedMemory`, `eventExpiryDuration: 30` days) with the `SEMANTIC` strategy mapped to `/users/{actorId}/facts`.
- **Summarization Strategy:** Configured with the `SUMMARIZATION` strategy mapped to `/summaries/{actorId}/{sessionId}` to condense extended conversations.
- **Actor-Based Memory Isolation:** [`app/CustomerSupport/memory/session.py`](app/CustomerSupport/memory/session.py) binds `RetrievalConfig(top_k=3, relevance_score=0.3)` dynamically to `actor_id` and `session_id` when `MEMORY_SHAREDMEMORY_ID` is present.
- **Cross-Session Retrieval & Safety Guardrails:** Customers can open a new session and ask *"Do you remember me?"* to recall facts across sessions, while `SYSTEM_PROMPT` explicitly enforces memory safety rules: never assume product ownership merely from past questions and never fabricate purchase dates or warranty details.

#### Memory Lifecycle Diagram

```mermaid
flowchart TD
    classDef actor fill:#1E1B4B,stroke:#7C3AED,color:#EDE9FE,stroke-width:2px
    classDef runtime fill:#0F172A,stroke:#38BDF8,color:#E0F2FE,stroke-width:2px
    classDef memory fill:#431407,stroke:#FF9900,color:#FFEDD5,stroke-width:2px
    classDef store fill:#064E3B,stroke:#10B981,color:#ECFDF5,stroke-width:2px

    U["Authenticated Customer<br/>(JWT sub → actor_id)"]:::actor --> S["New or Resumed Session<br/>(session_id)"]:::runtime
    S --> SM["AgentCoreMemorySessionManager<br/>(top_k=3, relevance_score=0.3)"]:::runtime
    SM -->|Retrieve Facts| F["/users/{actorId}/facts<br/>(SEMANTIC Strategy)"]:::store
    SM -->|Retrieve Context| SUM["/summaries/{actorId}/{sessionId}<br/>(SUMMARIZATION Strategy)"]:::store
    F --> P["Prompt Context + Memory Safety Guardrails"]:::memory
    SUM --> P
    P --> LLM["Amazon Nova 2 Lite Inference"]:::memory
    LLM --> E["Persist Turn Events<br/>(30-Day Expiry)"]:::store
    E -->|Async Extraction| F
    E -->|Async Condense| SUM
```

---

### Lab 03 – AgentCore Gateway

**Core Focus:** Connecting the agent to external AWS Lambda tools and managed connectors via the Model Context Protocol (MCP).

- **Model Context Protocol (MCP):** Uses `mcp.client.streamable_http.streamablehttp_client` wrapped in Strands `MCPClient` inside [`app/CustomerSupport/mcp_client/client.py`](app/CustomerSupport/mcp_client/client.py).
- **Gateway Architecture:** `my-gateway-secure` is declared in [`agentcore/agentcore.json`](agentcore/agentcore.json) with `protocolType: "None"`; the client appends `/mcp` to `AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL`.
- **AWS Lambda Warranty Tools:** `WarrantyCheck` target invokes the warranty Lambda function using [`app/CustomerSupport/tool/warranty_schema.json`](app/CustomerSupport/tool/warranty_schema.json) (`check_warranty` taking `product_id`).
- **AWS Lambda Refund Tools:** `ProcessRefund` target invokes the refund Lambda function using [`app/CustomerSupport/tool/refund_schema.json`](app/CustomerSupport/tool/refund_schema.json) (`process_refund` taking `order_id`, `amount`, and `reason`).
- **External WebSearch Connector:** `WebSearch` managed connector (`connectorId: "web-search"`, `maxResults: 10`) provides live web search capabilities.
- **Dynamic Tool Discovery & Invocation:** At agent initialization, `MCPClient` is appended alongside local Python `@tool` functions so the agent discovers Gateway schemas dynamically via MCP `tools/list` and invokes them over `tools/call`.

#### MCP Tool Invocation Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Agent as CustomerSupport Agent (Strands)
    participant MCP as MCPClient (Streamable HTTP)
    participant GW as AgentCore Gateway (/mcp)
    participant WLambda as WarrantyCheck Lambda
    participant RLambda as ProcessRefund Lambda
    participant Web as WebSearch Connector

    Agent->>MCP: Initialize Gateway Tool Provider
    MCP->>GW: POST /mcp (tools/list + Bearer JWT)
    GW-->>MCP: Tool Schemas (WarrantyCheck, ProcessRefund, WebSearch)
    MCP-->>Agent: Register Discovered MCP Tools

    alt Warranty Check Request
        Agent->>MCP: call_tool("WarrantyCheck___check_warranty", {product_id})
        MCP->>GW: POST /mcp (tools/call)
        GW->>WLambda: Invoke Lambda Payload
        WLambda-->>GW: Warranty Duration, Status, Expiration
        GW-->>Agent: Structured MCP Tool Result
    else Refund Request
        Agent->>MCP: call_tool("ProcessRefund___process_refund", {order_id, amount, reason})
        MCP->>GW: POST /mcp (tools/call)
        GW->>RLambda: Invoke Lambda (if Cedar Permits)
        RLambda-->>GW: Refund Confirmation / Result
        GW-->>Agent: Structured MCP Tool Result
    else Web Search Request
        Agent->>MCP: call_tool("WebSearch___WebSearch", {query, filters})
        MCP->>GW: POST /mcp (tools/call)
        GW->>Web: Execute Managed Search (maxResults=10)
        Web-->>GW: Search Snippets + URLs + Dates
        GW-->>Agent: Structured MCP Tool Result
    end
```

---

### Lab 04 – Identity and Authentication

**Core Focus:** Securing both the AgentCore Runtime and the MCP Gateway with Amazon Cognito JWT authentication and per-user identity isolation.

- **Amazon Cognito Integration:** Both the `CustomerSupport` runtime and `my-gateway-secure` gateway use `authorizerType: "CUSTOM_JWT"` pointing to the Cognito OIDC discovery URL and `allowedClients`.
- **Bearer Token Authorization:** `requestHeaderAllowlist` permits `Authorization` and `X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id` headers to reach the runtime container.
- **User Identity Extraction:** In `main.py`, `extract_user_id(auth_header)` validates the `Bearer ` prefix and decodes the JWT `sub` claim via `pyjwt` so each authenticated user maps to a unique `user_id` (`actor_id`).
- **Secured Gateway & Token Forwarding:** Unlike earlier unauthenticated builds, `get_or_create_agent(session_id, user_id, auth_header)` caches `(auth_header, agent)` keyed by `(session_id, user_id)` and recreates the `MCPClient` whenever the caller's token rotates, forwarding `Authorization: Bearer <token>` on every Gateway MCP request.

#### Authentication Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant User as End User / Flask App
    participant Cognito as Amazon Cognito (IdP)
    participant AuthR as Runtime CUSTOM_JWT Authorizer
    participant RT as AgentCore Runtime (main.py)
    participant AuthG as Gateway CUSTOM_JWT Authorizer
    participant GW as AgentCore Gateway

    User->>Cognito: Authenticate (USER_PASSWORD_AUTH / OIDC)
    Cognito-->>User: Access Token (JWT with sub claim)

    User->>AuthR: POST /invocations (Authorization: Bearer JWT)
    AuthR->>Cognito: Verify JWT Signature & allowedClients
    AuthR-->>RT: Forward Request + Allowlisted Authorization Header

    RT->>RT: extract_user_id() → Decode JWT sub claim
    RT->>RT: get_or_create_agent(session_id, user_id, auth_header)
    RT->>AuthG: MCP Streamable HTTP (Authorization: Bearer JWT)
    AuthG->>Cognito: Validate JWT & Principal (OAuthUser)
    AuthG-->>GW: Authorized MCP Execution
    GW-->>RT: Tool Output
    RT-->>User: SSE Token Stream
```

---

### Lab 05 – Observability and Evaluation

**Core Focus:** Distributed OpenTelemetry tracing, CloudWatch instrumentation, and automated quality evaluation configuration.

- **OpenTelemetry Instrumentation:** [`app/CustomerSupport/pyproject.toml`](app/CustomerSupport/pyproject.toml) requires `aws-opentelemetry-distro ~= 0.21.0`. AgentCore runs the runtime with `opentelemetry-instrument`, emitting traces, tool spans, token metrics, and latency data to Amazon CloudWatch and local `agentcore dev` collectors.
- **Online Evaluation Configuration:** [`agentcore/agentcore.json`](agentcore/agentcore.json) defines an `onlineEvalConfigs` entry named `QualityMonitor`:
  - **Target Agent:** `CustomerSupport`
  - **Built-in Evaluators:** `Builtin.Helpfulness` and `Builtin.GoalSuccessRate`
  - **Sampling:** `samplingRate: 100`, `enableOnCreate: true`
- **Trace Inspection:** CLI invocation traces and streaming outputs were captured locally during testing for tool execution and latency analysis.

> [!WARNING]
> **Honest Verification Scope for Lab 05:**
> - **Verified:** `aws-opentelemetry-distro` runtime instrumentation, CLI invocation/trace capture, and `QualityMonitor` declaration (`Builtin.Helpfulness`, `Builtin.GoalSuccessRate`) in `agentcore.json`.
> - **Incomplete / Partially Verified:** Full **CloudWatch GenAI Observability (Omni)** dashboard setup and **custom evaluators** (`"evaluators": []` in `agentcore.json`) were not completed due to workshop environment/IAM scope limits. On-demand custom evaluation runs remain unverified.

---

### Lab 06 – Interactive Web Application

**Core Focus:** Building a browser-based chat interface backed by Flask, Amazon Cognito authentication, and real-time AgentCore SSE streaming.

Inspecting [`app/CustomerSupport/frontend/frontend.py`](app/CustomerSupport/frontend/frontend.py) and [`app/CustomerSupport/frontend/templates/index.html`](app/CustomerSupport/frontend/templates/index.html) reveals the actual implementation:

- **Flask Backend (`frontend.py`):**
  - Runs locally on `127.0.0.1:8501` (`debug=False`, `use_reloader=False`) with strict no-cache headers (`Cache-Control: no-store, no-cache, must-revalidate`).
  - Reads `AWS_REGION`, `RUNTIME_ARN`, and `COGNITO_WEB_CLIENT_ID` from environment variables.
  - Authenticates at startup against `cognito-idp` (`initiate_auth` with `USER_PASSWORD_AUTH`) to obtain a Cognito `AccessToken` and injects `token`, `runtime_arn`, and `region` into the rendered HTML template.
- **Frontend Chat UI (`templates/index.html`):**
  - **Modern Dark Slate Theme:** Built with pure HTML5/CSS3 (`#0f172a` background, `#1e293b` chat container, `#38bdf8` cyan header, `#4ade80` live status dot `● Amazon Bedrock AgentCore`, blue user bubbles, slate assistant bubbles).
  - **Direct Streaming Invocation:** Uses browser `fetch()` directly against `https://bedrock-agentcore.<region>.amazonaws.com/runtimes/<encoded_arn>/invocations?qualifier=DEFAULT` with `Authorization: Bearer <token>`, `Accept: text/event-stream`, and `X-Amzn-Bedrock-AgentCore-Runtime-Session-Id`.
  - **Incremental SSE Parser:** Reads `res.body.getReader()` chunk-by-chunk with `TextDecoder`, parsing `data:` frames (including JSON `.data` / `.text` fields, error objects, and `[DONE]` markers) to stream responses live into the chat window.
  - **Session Management & Quick Prompts:** Generates UUID v4 session IDs via `crypto.randomUUID()`, provides a **New Session** reset button (`newSession()`), locks UI buttons while streaming (`busy` state), and offers 4 one-click test buttons: **Products**, **Return Policy**, **Check Warranty**, and **Memory**.

#### Application Screenshots

> [!NOTE]
> No fabricated or synthetic screenshots are included in this repository. Once connected to a live AWS account and running `frontend.py`, capture real screenshots of your local UI and save them under `assets/screenshots/`.

<details>
<summary>📸 Instructions for Adding Real Application Screenshots</summary>

1. Deploy the runtime and start the Flask frontend (`http://127.0.0.1:8501`).
2. Capture screenshots of:
   - Initial chat interface & Cognito-authenticated session
   - Streaming product/warranty lookup response
   - Cross-session memory recall ("Do you remember me?")
   - Cedar policy enforcement denial/approval response
3. Save images inside `assets/screenshots/` (e.g., `assets/screenshots/chat-ui.png`) and embed them here:
   ```markdown
   ![CustomerSupport AI Web UI](assets/screenshots/chat-ui.png)
   ```

</details>

---

### Lab 07 – AI Governance and Cedar Policies

**Core Focus:** Enforcing deterministic authorization guardrails at the MCP Gateway using the **AgentCore Policy Engine** and **Cedar**.

- **Policy Engine Configuration:** `SupportPolicyEngine` is bound to `my-gateway-secure` with `mode: "ENFORCE"` in [`agentcore/agentcore.json`](agentcore/agentcore.json).
- **Default-Deny Authorization:** Any Gateway tool action without a matching `permit` statement—or explicitly matched by a `forbid` statement—is blocked at the `INITIATE` phase before reaching AWS Lambda or external connectors.
- **Four Active Cedar Policies (`enforcementMode: "ACTIVE"`):**
  1. `refund_limit_policy`: `permit` `ProcessRefund___process_refund` only `when { context.input.amount < 100 }`.
  2. `refund_reason_policy`: `forbid` `ProcessRefund___process_refund` `unless { context.input.reason like "*defective*" || context.input.reason like "*Defective*" }`.
  3. `warranty_check_policy`: `permit` `WarrantyCheck___check_warranty` `when { (principal is AgentCore::OAuthUser) }`.
  4. `web_search_policy`: `permit` `WebSearch___WebSearch` `when { (principal is AgentCore::OAuthUser) }`.

<details>
<summary>📜 View Sanitized Cedar Policy Statements from agentcore.json</summary>

```cedar
// 1. Refund Limit Policy (Permit only under $100)
permit(
  principal,
  action == AgentCore::Action::"ProcessRefund___process_refund",
  resource == AgentCore::Gateway::"<GATEWAY_ARN>"
) when {
  context.input.amount < 100
};

// 2. Refund Reason Policy (Forbid unless reason mentions defective)
forbid(
  principal,
  action == AgentCore::Action::"ProcessRefund___process_refund",
  resource == AgentCore::Gateway::"<GATEWAY_ARN>"
) unless {
  context.input.reason like "*defective*" ||
  context.input.reason like "*Defective*"
};

// 3. Warranty Check Policy (Permit authenticated OAuth users)
permit(
  principal,
  action == AgentCore::Action::"WarrantyCheck___check_warranty",
  resource == AgentCore::Gateway::"<GATEWAY_ARN>"
) when {
  (principal is AgentCore::OAuthUser)
};

// 4. Web Search Policy (Permit authenticated OAuth users)
permit(
  principal,
  action == AgentCore::Action::"WebSearch___WebSearch",
  resource == AgentCore::Gateway::"<GATEWAY_ARN>"
) when {
  (principal is AgentCore::OAuthUser)
};
```

</details>

#### Policy Decision Flowchart

```mermaid
flowchart TD
    classDef start fill:#0F172A,stroke:#38BDF8,color:#F8FAFC,stroke-width:2px
    classDef check fill:#1E1B4B,stroke:#7C3AED,color:#EDE9FE,stroke-width:2px
    classDef allow fill:#065F46,stroke:#10B981,color:#ECFDF5,stroke-width:2px
    classDef deny fill:#7F1D1D,stroke:#EF4444,color:#FEE2E2,stroke-width:2px

    REQ["Gateway Tool Call<br/>(Principal: AgentCore::OAuthUser)"]:::start --> AUTH{"Valid JWT &<br/>OAuthUser?"}:::check
    AUTH -- No --> D0["DENY: Unauthorized"]:::deny
    AUTH -- Yes --> ACT{"Which Action?"}:::check

    ACT -->|WarrantyCheck___check_warranty| AW["ALLOW<br/>(warranty_check_policy)"]:::allow
    ACT -->|WebSearch___WebSearch| AS["ALLOW<br/>(web_search_policy)"]:::allow
    ACT -->|ProcessRefund___process_refund| AMT{"context.input.amount < 100?"}:::check
    ACT -->|Other Tool| D1["DENY: Default-Deny"]:::deny

    AMT -->|No| D2["DENY: Exceeds $99 Cap<br/>(refund_limit_policy not satisfied)"]:::deny
    AMT -->|Yes| RSN{"reason matches<br/>*defective* / *Defective*?"}:::check
    RSN -->|No| D3["DENY: Forbid Rule Triggered<br/>(refund_reason_policy)"]:::deny
    RSN -->|Yes| AR["ALLOW: Execute ProcessRefund Lambda"]:::allow
```

#### Policy Behavior Matrix (Expected Spec vs. Verified Status)

| Test Scenario | Input Parameters | Expected Behavior (Cedar Policy Spec) | Verification Status |
| :--- | :--- | :--- | :--- |
| **$50 Defective-Product Refund** | `amount: 50`, `reason: "defective item"` | **Allowed** — `amount < 100` permits & `*defective*` satisfies `forbid unless` | ![Verified](https://img.shields.io/badge/Verified-Policy_Configured_%26_Tested-22C55E?style=flat-square) |
| **$500 Defective-Product Refund** | `amount: 500`, `reason: "defective item"` | **Denied** — fails `context.input.amount < 100` in `refund_limit_policy` | ![Verified](https://img.shields.io/badge/Verified-Policy_Configured_%26_Tested-22C55E?style=flat-square) |
| **$50 Change-of-Mind Refund** | `amount: 50`, `reason: "changed mind"` | **Denied** — explicitly blocked by `refund_reason_policy` (`forbid unless`) | ![Verified](https://img.shields.io/badge/Verified-Policy_Configured_%26_Tested-22C55E?style=flat-square) |
| **Authenticated Warranty Lookup** | `product_id: "PROD-002"` with valid OAuth JWT | **Allowed** — permitted by `warranty_check_policy` for `OAuthUser` | ![Verified](https://img.shields.io/badge/Verified-Policy_Configured_%26_Tested-22C55E?style=flat-square) |

---

### Lab 08 – Zero-Code AgentCore Harness

**Core Focus:** Deploying an autonomous research specialist (`OrderResearch`) using declarative YAML configuration and OAuth M2M Gateway access without writing server code.

- **Declarative Harness Configuration:** [`app/OrderResearch/harness.yaml`](app/OrderResearch/harness.yaml) defines `name: OrderResearch`, model `global.amazon.nova-2-lite-v1:0`, `sliding_window` truncation, and `managedMemoryConfiguration: {}`.
- **Role Specialization:** [`app/OrderResearch/system-prompt.md`](app/OrderResearch/system-prompt.md) instructs the agent to act as an order research specialist that investigates order issues, checks warranties, builds structured analysis reports, and saves reports to `/tmp/`.
- **OAuth Machine-to-Machine (M2M) Authentication:** Connects to `my-gateway-secure` via `outboundAuth.oauth` using `grantType: CLIENT_CREDENTIALS` backed by the `gateway-egress-oauth` credential provider and read-scoped M2M access.
- **Built-In Sandbox Tools + Gateway Tools:** `allowedTools: ["*"]` grants access to both Gateway MCP tools (`check_warranty`, `WebSearch`, etc.) and the Harness's built-in shell and file operations.
- **Verified Warranty Comparison Report Scenario:** Tested by prompting `OrderResearch` to check warranties across store products via the Gateway, compare coverage terms, and generate a structured warranty comparison report saved inside `/tmp/` in the Harness sandbox (all internal AWS resource ARNs remain omitted from public documentation).

---

### Lab 09 – Agent Optimization

**Core Focus:** Systematic prompt tuning, tool description refinement, trace-driven diagnostics, and controlled A/B experimentation.

- **System Prompt Recommendations:** Analyzing failure modes (e.g., hallucinated product ownership or stale date reasoning) to craft tighter behavioral instructions.
- **Tool Description Recommendations:** Refining JSON schema descriptions (such as `warranty_schema.json` and `refund_schema.json`) so the model selects the right tool and parameter types accurately.
- **Trace-Driven & Evaluation-Based Optimization:** Using OpenTelemetry spans and evaluation scores (`Builtin.Helpfulness`, `Builtin.GoalSuccessRate`) to identify bottlenecks and iterate on instructions.
- **A/B Testing Methodology:** Comparing baseline vs. candidate prompts/models under identical evaluation datasets before promotion.

> [!IMPORTANT]
> **Honest Status for Lab 09:** While the theoretical optimization workflow and prompt/tool engineering concepts were studied, the **automated AgentCore optimization runs and formal A/B testing exercises were not executed/verified** in the workshop environment and are accurately tracked as **Pending**.

---

### Lab 10 – Intelligent Web Search

**Core Focus:** Augmenting the support assistant with authenticated, date-aware external web search and strict source citation.

- **WebSearch Connector Integration:** `WebSearch` connector (`maxResults: 10`) is exposed through `my-gateway-secure` and governed by `web_search_policy` in `SupportPolicyEngine`.
- **Dynamic System Prompts:** In [`app/CustomerSupport/main.py`](app/CustomerSupport/main.py), `build_system_prompt()` is recomputed on **every single request** inside `invoke()` (`agent.system_prompt = build_system_prompt()`), preventing stale cached dates across long-lived sessions.
- **UTC Date Calculations & Relative-Date Interpretation:** Computes `datetime.now(timezone.utc)` and a rolling 7-day window (`start = now - timedelta(days=7)` to `end`), injecting *"Today is `<Day, DD Month YYYY>` (UTC)"* and *"This week means from `<start>` to `<end>`"* into the prompt.
- **Publication Date Filtering & Citations:** Instructs the agent to convert relative dates ("this week", "recently") into absolute UTC ISO timestamps using `filters.publishedDateFilter` (`from` and `to`), avoid hardcoding years in the search query string, discard out-of-window results, and cite source URLs alongside publication dates.

#### Date-Aware Web Search Workflow Diagram

```mermaid
flowchart LR
    classDef req fill:#0F172A,stroke:#38BDF8,color:#E0F2FE,stroke-width:2px
    classDef prompt fill:#1E1B4B,stroke:#7C3AED,color:#EDE9FE,stroke-width:2px
    classDef gw fill:#431407,stroke:#FF9900,color:#FFEDD5,stroke-width:2px
    classDef ok fill:#065F46,stroke:#10B981,color:#ECFDF5,stroke-width:2px

    Q["User Query:<br/>'Any firmware news this week?'"]:::req --> RT["invoke() in main.py<br/>Compute UTC Now & 7-Day Window"]:::prompt
    RT --> SP["build_system_prompt()<br/>Inject Today UTC + ISO from/to"]:::prompt
    SP --> LLM["Amazon Nova 2 Lite<br/>Separate Topic Query vs Date Filter"]:::prompt
    LLM --> MCP["MCP Tool Call: WebSearch<br/>filters.publishedDateFilter: {from, to}"]:::gw
    MCP --> POL["SupportPolicyEngine<br/>web_search_policy (OAuthUser)"]:::gw
    POL --> CONN["WebSearch Connector<br/>(maxResults: 10)"]:::gw
    CONN --> FLT["Filter Out-of-Window Dates &<br/>Format Response + Source URLs"]:::ok
```

<img src="assets/wave-divider.svg" width="100%" alt="Animated AWS Gradient Wave Divider" />

## 🏛 Complete System Architecture

The end-to-end architecture integrates **user-facing conversational streaming**, **zero-code autonomous research**, **identity-propagated MCP tooling**, **Cedar policy governance**, and **OpenTelemetry observability**.

```mermaid
flowchart TB
    classDef user fill:#0F172A,stroke:#38BDF8,color:#F8FAFC,stroke-width:2px
    classDef auth fill:#1E1B4B,stroke:#8B5CF6,color:#EDE9FE,stroke-width:2px
    classDef runtime fill:#172554,stroke:#0284C7,color:#E0F2FE,stroke-width:2px
    classDef aws fill:#431407,stroke:#FF9900,color:#FFEDD5,stroke-width:2px
    classDef gov fill:#064E3B,stroke:#10B981,color:#ECFDF5,stroke-width:2px
    classDef obs fill:#334155,stroke:#94A3B8,color:#F1F5F9,stroke-width:2px

    CUST(["👤 Customer / Browser"]):::user
    ANALYST(["🧑‍💻 Research Operator / CLI"]):::user

    subgraph Frontend["Interactive Web Tier (Lab 06)"]
        FLASK["Flask Backend (127.0.0.1:8501)<br/>templates/index.html + SSE Reader"]:::runtime
    end

    subgraph Identity["Identity & Credential Layer (Lab 04 & 08)"]
        COGNITO["Amazon Cognito<br/>OIDC / JWT User Pool"]:::auth
        OAUTH["AgentCore Identity<br/>OAuth2 M2M Credential Provider<br/>(CLIENT_CREDENTIALS)"]:::auth
    end

    subgraph AgentLayer["Bedrock AgentCore Execution Layer"]
        RT["AgentCore Runtime (V2)<br/>CustomerSupport (Strands SDK + PyJWT)"]:::runtime
        HARNESS["AgentCore Harness (Zero-Code)<br/>OrderResearch (harness.yaml + Sandbox /tmp)"]:::runtime
        FM["Foundation Model<br/>Amazon Nova 2 Lite<br/>(global.amazon.nova-2-lite-v1:0)"]:::aws
        MEM["AgentCore Memory (SharedMemory)<br/>SEMANTIC (/facts) + SUMMARIZATION"]:::aws
    end

    subgraph GatewayLayer["MCP Gateway & Policy Governance (Lab 03, 07, 10)"]
        GW["AgentCore MCP Gateway<br/>my-gateway-secure (CUSTOM_JWT)"]:::aws
        CEDAR["Cedar Policy Engine<br/>SupportPolicyEngine (ENFORCE Mode)<br/>refund_limit | refund_reason | warranty | web_search"]:::gov
    end

    subgraph Tools["Downstream Tools & Connectors"]
        WL["AWS Lambda<br/>WarrantyCheck"]:::aws
        RL["AWS Lambda<br/>ProcessRefund"]:::aws
        WS["Managed Connector<br/>WebSearch (maxResults=10)"]:::aws
    end

    subgraph Observability["Monitoring & Evaluation (Lab 05)"]
        CW["Amazon CloudWatch + OpenTelemetry<br/>Traces, Logs & QualityMonitor Config"]:::obs
    end

    CUST -->|HTTPS Chat UI| FLASK
    FLASK -->|USER_PASSWORD_AUTH| COGNITO
    COGNITO -->|Bearer JWT| FLASK
    FLASK -->|POST /invocations + SSE| RT

    ANALYST -->|Invoke Harness| HARNESS
    HARNESS -->|Fetch M2M Token| OAUTH
    OAUTH -->|Access Token| COGNITO

    RT <-->|ConverseStream| FM
    RT <-->|Actor-Isolated Context| MEM
    HARNESS <-->|Model Inference| FM
    HARNESS <-->|Managed Memory| MEM

    RT -->|Streamable HTTP /mcp + User JWT| GW
    HARNESS -->|Streamable HTTP /mcp + M2M Token| GW

    GW -->|Authorize Tool Input & Principal| CEDAR
    CEDAR -->|Permit| WL
    CEDAR -->|Permit if under $100 and Defective| RL
    CEDAR -->|Permit| WS

    RT -.->|aws-opentelemetry-distro| CW
    GW -.->|Gateway Telemetry| CW
    CW -.->|QualityMonitor Sampling| CW
```

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 📐 Additional Technical Diagrams

All eight core workflow diagrams are provided across the platform documentation. Key multi-component lifecycles are detailed below, with quick-jump links to the lab-specific diagrams above.

| # | Diagram | Location | Focus |
| :-: | :--- | :--- | :--- |
| 1 | **End-to-End Request Lifecycle** | [View below](#-1-end-to-end-request-lifecycle) | Full browser-to-Lambda-to-SSE streaming journey |
| 2 | **Memory Retrieval Workflow** | [View in Lab 02](#memory-lifecycle-diagram) | `actor_id` isolation, semantic facts & summaries |
| 3 | **JWT Authentication Sequence** | [View in Lab 04](#authentication-sequence-diagram) | Cognito JWT issuance, `sub` extraction & Gateway forwarding |
| 4 | **MCP Tool Invocation** | [View in Lab 03](#mcp-tool-invocation-diagram) | Streamable HTTP `/mcp` discovery & `tools/call` routing |
| 5 | **Refund Authorization Decisions** | [View in Lab 07](#policy-decision-flowchart) | Cedar `permit` + `forbid` evaluation on refund requests |
| 6 | **Harness Research & Report Generation** | [View below](#-2-harness-research-and-report-generation) | `OrderResearch` M2M OAuth flow & `/tmp/` report creation |
| 7 | **Date-Aware Web Search** | [View in Lab 10](#date-aware-web-search-workflow-diagram) | Dynamic UTC date injection & `publishedDateFilter` |
| 8 | **Observability & Evaluation Lifecycle** | [View below](#-3-observability-and-evaluation-lifecycle) | OpenTelemetry tracing, CloudWatch & `QualityMonitor` |

---

### 🔹 1. End-to-End Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Browser (index.html)
    participant RT as AgentCore Runtime
    participant Mem as AgentCore Memory
    participant Nova as Amazon Nova 2 Lite
    participant GW as MCP Gateway + Cedar
    participant Tool as Lambda / WebSearch

    Browser->>RT: POST /invocations (Bearer JWT + Session-Id)
    RT->>RT: extract_user_id() + build_system_prompt(UTC)
    RT->>Mem: Load /users/{actorId}/facts & /summaries/{actorId}/{sessionId}
    Mem-->>RT: Relevant Historical Context
    RT->>Nova: stream_async(prompt + tools + memory)
    Nova-->>RT: Tool Use Decision
    RT->>GW: MCP tools/call (Authorization: Bearer JWT)
    GW->>GW: Evaluate SupportPolicyEngine (Cedar)
    alt Policy Permits
        GW->>Tool: Execute Target Tool
        Tool-->>GW: JSON Result
        GW-->>RT: MCP Tool Result
    else Policy Denies
        GW-->>RT: Access Denied Error
    end
    RT->>Nova: Continue Reasoning with Tool Output
    Nova-->>RT: Stream Text Tokens
    RT-->>Browser: SSE text/event-stream Chunks
    RT->>Mem: Persist Turn Events Async
```

---

### 🔹 2. Harness Research and Report Generation

```mermaid
flowchart LR
    classDef trig fill:#0F172A,stroke:#38BDF8,color:#E0F2FE,stroke-width:2px
    classDef cfg fill:#1E1B4B,stroke:#7C3AED,color:#EDE9FE,stroke-width:2px
    classDef auth fill:#431407,stroke:#FF9900,color:#FFEDD5,stroke-width:2px
    classDef out fill:#065F46,stroke:#10B981,color:#ECFDF5,stroke-width:2px

    IN["Prompt: Compare warranties<br/>& generate report"]:::trig --> H["OrderResearch Harness<br/>(harness.yaml + system-prompt.md)"]:::cfg
    H --> OAUTH["OAuth2 M2M Provider<br/>(CLIENT_CREDENTIALS, scope: read)"]:::auth
    OAUTH --> GW["my-gateway-secure (/mcp)"]:::auth
    GW --> WL["WarrantyCheck Lambda<br/>(PROD-001 .. PROD-005)"]:::auth
    WL --> H
    H --> SB["Built-In Sandbox Shell & File Tools<br/>Write Structured Report to /tmp/"]:::out
    SB --> RES["Return Executive Comparison Summary"]:::out
```

---

### 🔹 3. Observability and Evaluation Lifecycle

```mermaid
flowchart TD
    classDef app fill:#0F172A,stroke:#38BDF8,color:#E0F2FE,stroke-width:2px
    classDef otel fill:#1E1B4B,stroke:#7C3AED,color:#EDE9FE,stroke-width:2px
    classDef eval fill:#431407,stroke:#FF9900,color:#FFEDD5,stroke-width:2px
    classDef gap fill:#334155,stroke:#94A3B8,color:#F1F5F9,stroke-width:2px,stroke-dasharray: 5 5

    APP["CustomerSupport Runtime<br/>(opentelemetry-instrument)"]:::app --> OTEL["aws-opentelemetry-distro<br/>Spans: LLM, Memory, MCP Tools"]:::otel
    OTEL --> LOGS["CloudWatch Logs & Local Traces<br/>(Verified)"]:::otel
    LOGS --> QM["QualityMonitor Online Eval Config<br/>Builtin.Helpfulness & GoalSuccessRate<br/>(100% Sampling Configured)"]:::eval
    LOGS -.-> OMNI["CloudWatch GenAI Observability (Omni)<br/>& Custom Evaluators (Incomplete / Pending)"]:::gap
```

<img src="assets/wave-divider.svg" width="100%" alt="Animated AWS Gradient Wave Divider" />

## 🛠 Technology Showcase

<div align="center">

<!-- Skill Icons -->
<img src="https://skillicons.dev/icons?i=python,aws,flask,html,css,js,git,github&theme=dark" alt="Core Technology Icons" />

</div>

<br/>

### Cloud & Agentic AI Stack

| Category | Technology | Role in Platform | Badge |
| :--- | :--- | :--- | :--- |
| **Cloud Platform** | **Amazon Web Services (AWS)** | Core cloud infrastructure, IAM, serverless compute, and managed AI | ![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?style=flat-square&logo=amazonaws&logoColor=FF9900) |
| **AI Platform** | **Amazon Bedrock** | Managed foundation model inference and AgentCore control/data planes | ![Bedrock](https://img.shields.io/badge/Amazon_Bedrock-Platform-FF9900?style=flat-square&logo=amazonaws&logoColor=white) |
| **Foundation Model** | **Amazon Nova** | `global.amazon.nova-2-lite-v1:0` powering reasoning, tool calling, and streaming | ![Nova](https://img.shields.io/badge/Amazon_Nova-2_Lite-0F172A?style=flat-square&logo=amazonaws&logoColor=FF9900) |
| **Agent Hosting** | **AgentCore Runtime** | Serverless ARM64 V2 microVM hosting with `POST /invocations` & SSE | ![Runtime](https://img.shields.io/badge/AgentCore-Runtime_V2-0284C7?style=flat-square) |
| **Memory** | **AgentCore Memory** | Actor-isolated `SEMANTIC` facts & `SUMMARIZATION` session recall | ![Memory](https://img.shields.io/badge/AgentCore-Memory-7C3AED?style=flat-square) |
| **Tool Routing** | **AgentCore Gateway** | Managed MCP endpoint bridging Lambda functions & external connectors | ![Gateway](https://img.shields.io/badge/AgentCore-Gateway-FF9900?style=flat-square) |
| **Auth & Secrets** | **AgentCore Identity** | Token Vault & OAuth2 `CLIENT_CREDENTIALS` M2M credential provider | ![Identity](https://img.shields.io/badge/AgentCore-Identity-8B5CF6?style=flat-square) |
| **Governance** | **AgentCore Policy** | `SupportPolicyEngine` enforcing Cedar `permit` and `forbid` rules | ![Policy](https://img.shields.io/badge/AgentCore-Policy_Engine-10B981?style=flat-square) |
| **Zero-Code Agent** | **AgentCore Harness** | Declarative YAML-based `OrderResearch` specialist with sandbox tools | ![Harness](https://img.shields.io/badge/AgentCore-Harness-0EA5E9?style=flat-square) |
| **User Identity** | **Amazon Cognito** | User Pool OIDC/JWT issuance & `CUSTOM_JWT` authorization | ![Cognito](https://img.shields.io/badge/Amazon_Cognito-JWT_Auth-DD344C?style=flat-square&logo=amazonaws&logoColor=white) |
| **Serverless Tools** | **AWS Lambda** | `WarrantyCheck` and `ProcessRefund` backend tool execution | ![Lambda](https://img.shields.io/badge/AWS_Lambda-Tools-FF9900?style=flat-square&logo=awslambda&logoColor=white) |
| **Telemetry** | **Amazon CloudWatch** | OpenTelemetry trace ingestion, logs, and `QualityMonitor` evaluation | ![CloudWatch](https://img.shields.io/badge/Amazon_CloudWatch-Observability-FF4F8B?style=flat-square&logo=amazonaws&logoColor=white) |

### Frameworks, Protocols, Web & Tooling

| Category | Technology | Role in Platform | Badge |
| :--- | :--- | :--- | :--- |
| **Language** | **Python (3.12+ / 3.14)** | Primary runtime language for agent logic, tools, and Flask server | ![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Agent Framework** | **Strands Agents SDK** | `@tool` decorators, `Agent` loop, `BedrockModel`, and `stream_async` | ![Strands](https://img.shields.io/badge/Strands_Agents-SDK-7C3AED?style=flat-square) |
| **Tool Protocol** | **Model Context Protocol** | `mcp` Streamable HTTP client connecting Runtime & Harness to Gateway | ![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-0284C7?style=flat-square) |
| **Policy Language** | **Cedar** | Fine-grained declarative authorization policies at the Gateway | ![Cedar](https://img.shields.io/badge/Cedar-Authorization-10B981?style=flat-square) |
| **Web Backend** | **Flask** | Local server authenticating Cognito users & serving the web chat UI | ![Flask](https://img.shields.io/badge/Flask-3.1%2B-000000?style=flat-square&logo=flask&logoColor=white) |
| **Markup** | **HTML5** | Semantic structure for the interactive web chat interface | ![HTML5](https://img.shields.io/badge/HTML5-Interface-E34F26?style=flat-square&logo=html5&logoColor=white) |
| **Styling** | **CSS3** | Responsive dark-slate theme, chat bubbles, and quick-action bar | ![CSS3](https://img.shields.io/badge/CSS3-Dark_UI-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Client Logic** | **JavaScript (ES6+)** | Browser `fetch()`, `ReadableStream` SSE chunk parser, UUID sessions | ![JavaScript](https://img.shields.io/badge/JavaScript-SSE_Client-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **Version Control** | **Git & GitHub** | Source control, branch management, and repository hosting | ![Git](https://img.shields.io/badge/Git_%26_GitHub-SCM-F05032?style=flat-square&logo=git&logoColor=white) |

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 📁 Real Project Structure

Below is the **clean, recommended public repository structure** inspected from the workspace.

> [!CAUTION]
> **Sensitive & Ephemeral Files Excluded:** Local secrets (`.env.local`), deployment state bindings (`agentcore/.cli/deployed-state.json`), local trace dumps (`trace.json`), and intermediate lab backup snapshots (`*.bak`, `*.before-secure`) are intentionally excluded from this recommended public structure to prevent leaking credentials, account IDs, or noisy scratch artifacts.

```text
AWS__PROJECT/
├── assets/                                     # Lightweight animated SVG assets for README visuals
│   ├── wave-divider.svg                        # Animated AWS gradient wave section divider
│   └── stream-divider.svg                      # Animated glowing data-stream divider
│
├── agentcore/                                  # AgentCore project manifest & CDK infrastructure
│   ├── agentcore.json                          # Declarative config: Runtime, Memory, Gateway, Cedar Policies, Eval, Harness
│   ├── aws-targets.json                        # Deployment target definitions (sanitized / account-specific)
│   └── cdk/                                    # AWS CDK TypeScript app generated & managed by AgentCore CLI
│       ├── bin/cdk.ts                          # CDK entrypoint reading agentcore.json per deployment target
│       ├── lib/cdk-stack.ts                    # AgentCoreStack instantiating AgentCoreApplication
│       ├── cdk.json                            # CDK CLI configuration
│       ├── package.json                        # @aws/agentcore-cdk & aws-cdk-lib dependencies
│       └── tsconfig.json                       # TypeScript compiler configuration
│
├── app/
│   ├── CustomerSupport/                        # Code-first AgentCore Runtime application
│   │   ├── main.py                             # BedrockAgentCoreApp entrypoint, JWT sub extraction, dynamic UTC prompt, tools
│   │   ├── pyproject.toml                      # Python dependencies (bedrock-agentcore, strands-agents, mcp, flask, pyjwt, otel)
│   │   ├── uv.lock                             # Locked dependency graph for reproducible builds
│   │   ├── README.md                           # AgentCore runtime contract & deployment reference
│   │   ├── AGENTS.md                           # Coding-agent instructions for CustomerSupport runtime
│   │   ├── model/
│   │   │   └── load.py                         # BedrockModel loader configured for Amazon Nova 2 Lite
│   │   ├── memory/
│   │   │   └── session.py                      # AgentCoreMemorySessionManager with actor-isolated semantic & summary retrieval
│   │   ├── mcp_client/
│   │   │   └── client.py                       # Streamable HTTP MCPClient forwarding caller Bearer JWT to Gateway
│   │   ├── tool/
│   │   │   ├── warranty_schema.json            # MCP tool schema for WarrantyCheck Lambda (check_warranty)
│   │   │   └── refund_schema.json              # MCP tool schema for ProcessRefund Lambda (process_refund)
│   │   └── frontend/
│   │       ├── frontend.py                     # Flask backend authenticating Cognito user & injecting runtime config
│   │       └── templates/
│   │           └── index.html                  # Dark-themed interactive chat UI with SSE streaming & session controls
│   │
│   └── OrderResearch/                          # Zero-code AgentCore Harness application
│       ├── harness.yaml                        # Declarative Harness config (Nova 2 Lite, OAuth M2M Gateway, sliding window)
│       └── system-prompt.md                    # Order research specialist instructions & /tmp/ report directives
│
├── .gitignore                                  # Excludes .env*.local, __pycache__, .venv, node_modules, .cache, cdk.out
├── sse.jq                                      # jq filter to reconstruct streamed SSE text chunks cleanly in terminal
└── README.md                                   # Comprehensive project showcase (this document)
```

<img src="assets/wave-divider.svg" width="100%" alt="Animated AWS Gradient Wave Divider" />

## ⚡ Installation and Setup

> [!WARNING]
> **Workshop Resource Expiration Notice:** The original AWS workshop Cognito User Pool, Lambda functions, Gateway endpoints, and IAM roles were provisioned inside a temporary workshop environment and have expired. To run this project live, you **must recreate these resources in your own separately configured AWS account** and replace all placeholder values below.

### Prerequisites

- **Python 3.12+** (Runtime targets `PYTHON_3_14` in `agentcore.json`)
- **[uv](https://docs.astral.sh/uv/)** package manager
- **Node.js 20+** (for `agentcore/cdk`)
- **AWS CLI v2** configured with IAM permissions for Bedrock, AgentCore, Cognito, Lambda, CloudFormation, and CloudWatch
- **Bedrock AgentCore CLI** (`agentcore`)
- **Amazon Bedrock Model Access** enabled for `global.amazon.nova-2-lite-v1:0` in your target region

---

### 1. Clone the Repository

```bash
git clone https://github.com/manivelk036-boop/AWS__PROJECT.git
cd AWS__PROJECT
```

### 2. Install Python Dependencies

```bash
cd app/CustomerSupport
uv sync
cd ../..
```

### 3. Configure AWS CLI & AgentCore CLI

```bash
aws configure
# Verify active caller identity
aws sts get-caller-identity

# Verify AgentCore CLI availability
agentcore --version
```

### 4. Configure Environment Variables

Create a local gitignored environment file at `agentcore/.env.local` (never commit secrets):

```dotenv
AWS_REGION=<AWS_REGION>
RUNTIME_ARN=arn:aws:bedrock-agentcore:<AWS_REGION>:<AWS_ACCOUNT_ID>:runtime/<RUNTIME_ID>
COGNITO_WEB_CLIENT_ID=<COGNITO_WEB_CLIENT_ID>
COGNITO_USERNAME=<COGNITO_USERNAME>
COGNITO_PASSWORD=<COGNITO_PASSWORD>
```

When deploying in your own AWS account, also update placeholder ARNs and discovery URLs in `agentcore/agentcore.json` and `app/OrderResearch/harness.yaml`:
- `<COGNITO_DISCOVERY_URL>`: `https://cognito-idp.<AWS_REGION>.amazonaws.com/<COGNITO_USER_POOL_ID>/.well-known/openid-configuration`
- `<COGNITO_WEB_CLIENT_ID>` and `<COGNITO_M2M_CLIENT_ID>`
- `<WARRANTY_LAMBDA_ARN>` and `<REFUND_LAMBDA_ARN>`
- `<GATEWAY_ARN>` and `<OAUTH_PROVIDER_ARN>`

### 5. Configure Amazon Cognito

1. Create a **Cognito User Pool** in `<AWS_REGION>`.
2. Add a **Web App Client** enabling `ALLOW_USER_PASSWORD_AUTH` (for `frontend.py`) and record `<COGNITO_WEB_CLIENT_ID>`.
3. Create a test user (for example, `workshopuser@example.com` with a strong temporary/updated password) and confirm the account.
4. Create an **M2M App Client** with `client_credentials` grant and custom resource server scope (e.g., `<RESOURCE_SERVER>/read`) for `OrderResearch` Harness access.

### 6. Configure AgentCore Memory & Gateway Tools

1. **Memory:** Ensure `SharedMemory` is declared in `agentcore/agentcore.json` with `SEMANTIC` (`/users/{actorId}/facts`) and `SUMMARIZATION` (`/summaries/{actorId}/{sessionId}`) strategies. At runtime, AgentCore injects `MEMORY_SHAREDMEMORY_ID`.
2. **Lambda Tools:** Deploy two AWS Lambda functions matching [`warranty_schema.json`](app/CustomerSupport/tool/warranty_schema.json) and [`refund_schema.json`](app/CustomerSupport/tool/refund_schema.json), then update their ARNs in `agentcore/agentcore.json`.
3. **Gateway & Cedar Policy Engine:** Ensure `my-gateway-secure` references `SupportPolicyEngine` (`ENFORCE` mode) and uses your Cognito `CUSTOM_JWT` configuration.

### 7. Build and Deploy with AgentCore CLI

```bash
# Synthesize CloudFormation templates via CDK
agentcore build

# Deploy Runtime, Memory, Gateway, Policy Engine, Online Eval, and OrderResearch Harness
agentcore deploy

# Check deployed resource status
agentcore status
```

### 8. Run the Interactive Flask Frontend

```bash
# Export required variables (or load from .env.local)
export AWS_REGION="<AWS_REGION>"
export RUNTIME_ARN="<RUNTIME_ARN>"
export COGNITO_WEB_CLIENT_ID="<COGNITO_WEB_CLIENT_ID>"
export COGNITO_USERNAME="<COGNITO_USERNAME>"
export COGNITO_PASSWORD="<COGNITO_PASSWORD>"

# Start the local web server
cd app/CustomerSupport
uv run python -m frontend.frontend
```

Open **`http://127.0.0.1:8501`** in your browser to interact with the streaming chat UI.

### 9. Invoke the Runtime via CLI & Test SSE Output

```bash
# Local hot-reload development server
agentcore dev

# Invoke deployed runtime directly (with a valid Cognito JWT Bearer token)
agentcore invoke --runtime CustomerSupport --payload '{"prompt": "What products do you have?"}'

# Or unwrap raw SSE JSON output using sse.jq
jq -r -f sse.jq response.json
```

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 🧪 Interactive Testing Showcase

> [!NOTE]
> **Illustrative Showcase:** The conversations below are **illustrative examples** demonstrating how the implemented tools (`get_product_info`, `get_return_policy`), AgentCore Memory, Cedar policies, `OrderResearch` Harness, and date-aware `WebSearch` operate based on the repository's actual catalog, schemas, and system prompts.

<details open>
<summary><b>1. Product Information Lookup (Local Tool: <code>get_product_info</code>)</b></summary>

> **Customer:** What wireless headphones or smart watches do you carry?  
> **AgentCore:** Here are the matching products from our store catalog:
> - **Wireless Headphones (`PROD-001`)** — **\$79.99** (`audio`): Noise-cancelling Bluetooth headphones with 30h battery life.
> - **Smart Watch (`PROD-002`)** — **\$249.99** (`electronics`): Fitness tracker with heart rate monitor, GPS, and 5-day battery.
>
> Would you like to check the return policy or warranty details for either item?

</details>

<details>
<summary><b>2. Return Policy Inquiry (Local Tool: <code>get_return_policy</code>)</b></summary>

> **Customer:** What is the return policy for audio products?  
> **AgentCore:** Our return policy for **audio** products is:
> - **Return Window:** 30 days
> - **Condition:** Defective items only after 15 days
> - **Refund Method:** Full refund within 15 days; replacement after 15 days
>
> Let me know if you need help checking an item's warranty or starting a return!

</details>

<details>
<summary><b>3. Customer Name Recall & 4. Cross-Session Memory (AgentCore Memory)</b></summary>

> **Session A — Customer:** Hi, my name is Alex and I'm looking at the Smart Watch (`PROD-002`).  
> **AgentCore:** Nice to meet you, Alex! The Smart Watch (`PROD-002`) is \$249.99 and includes a heart rate monitor, GPS, and 5-day battery. How can I assist you with it today?
>
> *(User clicks **New Session** → generates a fresh `session_id`, keeping the same Cognito `actor_id`)*
>
> **Session B — Customer:** Do you remember me and what I was looking at earlier?  
> **AgentCore:** Welcome back, Alex! From your previous session, I recall you inquired about our **Smart Watch (`PROD-002`)**. Just to confirm—do you currently own the Smart Watch, or are you still considering it?

</details>

<details>
<summary><b>5. Warranty Lookup (Gateway MCP Lambda: <code>WarrantyCheck</code>)</b></summary>

> **Customer:** Check warranty for `PROD-002`.  
> **AgentCore:** *(Invokes `WarrantyCheck___check_warranty` via `my-gateway-secure` after `warranty_check_policy` permits `OAuthUser`)*  
> Here is the warranty status for **PROD-002 (Smart Watch)**:
> - **Warranty Duration:** 24 months
> - **Status:** Active
> - **Expiration Date:** `2027-06-15` *(illustrative Lambda payload)*

</details>

<details>
<summary><b>6. Authorized Refund (Cedar Policy: <code>PERMIT</code>)</b></summary>

> **Customer:** Please process a \$50 refund for order `ORD-10421` because the USB-C Hub arrived defective.  
> **AgentCore:** *(Invokes `ProcessRefund___process_refund(order_id="ORD-10421", amount=50, reason="defective item")` → `amount < 100` & reason contains `defective` → **Allowed by `SupportPolicyEngine`**)*  
> Your **\$50** refund for order **`ORD-10421`** (reason: defective item) has been processed. Please let me know if there is anything else I can assist you with!

</details>

<details>
<summary><b>7. Unauthorized Refund (Cedar Policy: <code>DENY</code>)</b></summary>

> **Case A (Amount Exceeds Limit) — Customer:** Refund \$500 on order `ORD-10499` for a defective item.  
> **AgentCore:** *(Cedar `refund_limit_policy` blocks `amount >= 100` at the Gateway)*  
> I'm unable to process a \$500 refund automatically because automated refunds are restricted to amounts under \$100. Let me connect you with a billing specialist for high-value refund review.
>
> **Case B (Non-Defective Reason) — Customer:** Refund \$50 on order `ORD-10510` because I changed my mind.  
> **AgentCore:** *(Cedar `refund_reason_policy` triggers `forbid` because reason lacks `"defective"`)*  
> I cannot process that refund through the automated tool—automated refunds are only authorized for defective items. Please contact customer support for non-defective return options.

</details>

<details>
<summary><b>8. Warranty Research Report Generation (<code>OrderResearch</code> Harness)</b></summary>

> **Operator Prompt:** Check warranties for `PROD-001` through `PROD-005` via the Gateway, compare coverage terms, and save a structured report to `/tmp/warranty_report.md`.  
> **OrderResearch Harness:** *(Authenticates via `gateway-egress-oauth` M2M `CLIENT_CREDENTIALS`, calls `WarrantyCheck` for each product ID, and writes `/tmp/warranty_report.md` using built-in file tools)*  
> Generated `/tmp/warranty_report.md` comparing warranty durations, active status, and replacement/refund alignment across all five catalog SKUs.

</details>

<details>
<summary><b>9. Date-Aware Web Search (<code>WebSearch</code> Connector + Dynamic UTC Prompt)</b></summary>

> **Customer:** Have there been any major Bluetooth audio industry announcements this week?  
> **AgentCore:** *(`build_system_prompt()` injects current UTC date and 7-day `from`/`to` timestamps; calls `WebSearch___WebSearch` with `filters.publishedDateFilter` and clean topic keywords)*  
> Here are the relevant announcements published within the last 7 days (UTC), with source URLs and publication dates verified within the requested window:
> - **Announcement Title** *(Published: `YYYY-MM-DD`)* — Summary... ([Source](https://example.com/article))

</details>

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 🔧 Engineering Challenges and Solutions

| # | Challenge Encountered | Root Cause | Implemented Solution |
| :-: | :--- | :--- | :--- |
| **1** | **Foundation Model Access Restrictions** | The initial model configuration (`global.anthropic.claude-sonnet-5-5` in earlier `model/load.py` backups) hit Bedrock model access/availability restrictions in the workshop account. | Diagnosed IAM/Bedrock model access errors and updated the model loader for an approved Bedrock foundation model. |
| **2** | **Model Replacement with Amazon Nova** | Needed a fast, tool-capable, streaming Bedrock model available across the Runtime and OrderResearch Harness. | Standardized both `app/CustomerSupport/model/load.py` and `app/OrderResearch/harness.yaml` on **`global.amazon.nova-2-lite-v1:0`**. |
| **3** | **JWT Authentication on Runtime** | Unauthenticated `/invocations` allowed anonymous requests without verifiable user identity. | Configured `CUSTOM_JWT` authorizer in `agentcore.json`, allowlisted `Authorization` headers, and added `extract_user_id()` using `pyjwt` to extract `sub`. |
| **4** | **Gateway Authorization Propagation** | Early `mcp_client/client.py` called the Gateway without an `Authorization` header, and `_agents` cached a single client indefinitely even when tokens changed. | Updated `get_gateway_mcp_client(auth_header)` to send `Authorization: Bearer <token>` and cached `_agents[(session_id, user_id)] = (auth_header, agent)` to refresh on token rotation. |
| **5** | **Memory Isolation & Hallucination Risk** | Agents sharing memory namespaces or trusting semantic recall blindly could leak cross-user context or assume product ownership. | Bound `actor_id` strictly to the Cognito `sub` claim (`/users/{actorId}/facts`) and added explicit memory safety rules in `SYSTEM_PROMPT`. |
| **6** | **Cedar Policy Enforcement** | Prompt-only refund rules are non-deterministic; additionally, combining `permit` (`amount < 100`) and `forbid unless` (`*defective*`) requires careful Cedar validation tuning. | Attached `SupportPolicyEngine` (`ENFORCE`) to `my-gateway-secure` with `refund_limit_policy` (`FAIL_ON_ANY_FINDINGS`) and `refund_reason_policy` (`forbid unless` case variants). |
| **7** | **Streaming Response Handling** | Raw AgentCore SSE responses wrap chunks as `data: "..."` lines, which break naive JSON parsing on both CLI and browser clients. | Used `agent.stream_async()` in `main.py`, wrote [`sse.jq`](sse.jq) for CLI assembly, and implemented an incremental `ReadableStream` SSE line parser in `index.html`. |
| **8** | **Dynamic System Prompt Updates** | Agents cached in `_agents` retain their creation-time `system_prompt`, causing "Today" and "this week" UTC date windows to go stale across requests. | Moved date calculation into `build_system_prompt()` and assigned `agent.system_prompt = build_system_prompt()` on **every** `invoke()` call. |
| **9** | **Workshop IAM Permission Limitations** | Scoped workshop IAM roles restricted CloudWatch GenAI Observability (Omni) configuration, custom evaluator provisioning, and optimization workflows. | Documented verified CLI/config behavior honestly and isolated unfinished exercises in the Progress Dashboard without fabricating results. |

<img src="assets/wave-divider.svg" width="100%" alt="Animated AWS Gradient Wave Divider" />

## 🔐 Security and Privacy

- **Authentication & Authorization:** Both AgentCore Runtime and MCP Gateway enforce `CUSTOM_JWT` validation against Amazon Cognito before request code executes; `OrderResearch` uses OAuth 2.0 `CLIENT_CREDENTIALS` M2M authentication for headless Gateway calls.
- **Actor-Specific Memory Isolation:** User identity is derived strictly from the JWT `sub` claim (`extract_user_id`), isolating `/users/{actorId}/facts` and `/summaries/{actorId}/{sessionId}` per authenticated customer.
- **Least Privilege & Policy-Based Tool Access:** `SupportPolicyEngine` operates in `ENFORCE` mode with **default-deny** semantics—even authenticated users cannot trigger `ProcessRefund` unless input arguments satisfy both amount (`< 100`) and reason (`*defective*`) rules.
- **Credential Management:** Local environment secrets belong in `agentcore/.env.local` (gitignored); M2M OAuth secrets live in AgentCore Identity's Token Vault rather than plaintext code.
- **Sensitive File Exclusion:** All AWS account IDs, Cognito User Pool IDs, client IDs, Lambda ARNs, gateway IDs, and bearer tokens are omitted from this documentation and replaced with placeholders. Runtime backup files and trace dumps are excluded from the recommended repository layout.
- **Workshop Prototype Limitations:**
  - `main.py` sets `jwt.decode(token, options={"verify_signature": False})` assuming AgentCore Runtime's upstream `CUSTOM_JWT` authorizer has already validated the signature. In standalone or untrusted network deployments, full JWKS signature verification must be enforced in application code.
  - `frontend.py` previously used `USER_PASSWORD_AUTH` with workshop credentials during early prototyping and now reads `COGNITO_USERNAME` and `COGNITO_PASSWORD` from environment variables. Production deployments should replace `USER_PASSWORD_AUTH` with Cognito Hosted UI / **OAuth 2.0 Authorization Code + PKCE** per end user.

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 📊 Project Progress Dashboard

Status reflects **strictly verified** capabilities in the repository without overstating completion:

| Lab | Module / Milestone | Key Deliverables | Verification Status | Notes |
| :-: | :--- | :--- | :--- | :--- |
| **01** | **AgentCore Runtime** | Strands SDK, Nova 2 Lite, local tools, SSE streaming | ![Verified](https://img.shields.io/badge/Verified-100%25-22C55E?style=flat-square) | `main.py`, `load.py`, `sse.jq` verified |
| **02** | **AgentCore Memory** | Semantic & Summarization strategies, actor isolation | ![Verified](https://img.shields.io/badge/Verified-100%25-22C55E?style=flat-square) | `session.py` & `SharedMemory` verified |
| **03** | **AgentCore Gateway** | Streamable HTTP MCP, `WarrantyCheck`, `ProcessRefund` | ![Verified](https://img.shields.io/badge/Verified-100%25-22C55E?style=flat-square) | `client.py` & tool schemas verified |
| **04** | **Identity & Auth** | Cognito `CUSTOM_JWT`, Bearer forwarding, `sub` ID | ![Verified](https://img.shields.io/badge/Verified-100%25-22C55E?style=flat-square) | Runtime + Gateway auth verified |
| **05** | **Observability & Eval** | OpenTelemetry distro, `QualityMonitor` online eval | ![Partial](https://img.shields.io/badge/Partially_Verified-Partial-F59E0B?style=flat-square) | CLI tracing & config verified; CloudWatch Omni & custom evaluators (`[]`) incomplete |
| **06** | **Interactive Web App** | Flask server, Cognito auth, dark SSE chat UI | ![Verified](https://img.shields.io/badge/Verified-100%25-22C55E?style=flat-square) | `frontend.py` & `index.html` implemented & verified |
| **07** | **AI Governance (Cedar)** | `SupportPolicyEngine` (`ENFORCE`), 4 Cedar policies | ![Verified](https://img.shields.io/badge/Verified-100%25-22C55E?style=flat-square) | Refund limit, reason forbid, warranty & search rules enforced |
| **08** | **Zero-Code Harness** | `OrderResearch` YAML, OAuth M2M, `/tmp/` reports | ![Verified](https://img.shields.io/badge/Verified-100%25-22C55E?style=flat-square) | Warranty comparison report scenario verified |
| **09** | **Agent Optimization** | Prompt/tool optimization & A/B testing methodology | ![Pending](https://img.shields.io/badge/Pending-Not_Executed-64748B?style=flat-square) | Optimization & A/B exercises not executed/verified |
| **10** | **Intelligent Web Search** | `WebSearch` connector, dynamic UTC prompt, citations | ![Verified](https://img.shields.io/badge/Verified-100%25-22C55E?style=flat-square) | `build_system_prompt()` & `publishedDateFilter` verified |

<img src="assets/wave-divider.svg" width="100%" alt="Animated AWS Gradient Wave Divider" />

## 🚀 Future Roadmap

- [ ] **Production-Ready Authentication:** Migrate `frontend.py` from startup `USER_PASSWORD_AUTH` to per-user OAuth 2.0 Authorization Code + PKCE, and enforce JWKS signature verification inside `main.py` as defense-in-depth.
- [ ] **Automated Deployment Pipelines:** Add GitHub Actions workflows for linting, `agentcore build` CDK synth checks, and staged `dev` / `prod` deployments.
- [ ] **Human-Agent Escalation:** Integrate Amazon Connect or ticket-creation Lambda tools when Cedar denies high-value refunds (`>= $100`) or when customer sentiment drops.
- [ ] **Multilingual Customer Support:** Leverage Amazon Nova's multilingual capabilities with localized return policy & warranty responses.
- [ ] **Advanced Analytics:** Aggregate conversation intents, refund denial rates, and tool latency trends into interactive dashboards.
- [ ] **Comprehensive Evaluation:** Implement custom domain-specific evaluators in `agentcore.json` (`evaluators`) and automated regression test suites.
- [ ] **Improved Prompt Optimization:** Complete Lab 09 trace-driven prompt/tool refinement and controlled A/B testing experiments.
- [ ] **Production Monitoring:** Enable full CloudWatch GenAI Observability (Omni) dashboards, anomaly alarms, and budget alerts.
- [ ] **Mobile-Friendly Interface:** Enhance `templates/index.html` with mobile-first drawer navigation, Markdown rendering, and persistent session history lists.

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 👨‍💻 Developer Profile

<div align="center">

### **MANIVELKUMAR S**

*Computer Science Engineering Student | Software Developer | AI Explorer*

Passionate about building **cloud-native agentic AI systems**, **secure serverless architectures**, and **developer-friendly intelligent applications** on AWS.

<p>
  <a href="https://github.com/manivelk036-boop">
    <img src="https://img.shields.io/badge/GitHub-manivelk036--boop-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile" />
  </a>
  <a href="https://www.linkedin.com/in/manivelkumar-s-143a89324/">
    <img src="https://img.shields.io/badge/LinkedIn-MANIVELKUMAR_S-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Profile" />
  </a>
</p>

<br/>

<!-- Animated Gradient Wave Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF9900,35:0284C7,70:312E81,100:0F172A&height=140&section=footer&text=Built%20with%20Amazon%20Bedrock%20AgentCore&fontSize=21&fontColor=FFFFFF&fontAlignY=68&animation=fadeIn" width="100%" alt="AWS AgentCore Footer" />

</div>
