<div align="center">

<!-- Custom Animated Dark Navy / AWS Orange / Cyan Hero Banner -->
<img src="assets/hero-banner.svg" width="100%" alt="AWS AgentCore Customer Support AI Platform" />

<br/>

<!-- Animated Typing Tagline -->
<a href="https://github.com/dineshkumar12789/AWS_PROJECT">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=3000&pause=900&color=22D3EE&center=true&vCenter=true&width=780&height=42&lines=Amazon+Bedrock+AgentCore+Runtime+V2+%26+Strands+Agents+SDK;Actor-Isolated+Persistent+Memory+%26+Cognito+JWT+Security;Model+Context+Protocol+(MCP)+Gateway+%2B+Cedar+Governance;Zero-Code+OrderResearch+Harness+%26+Date-Aware+Web+Search" alt="Animated Typing Taglines" />
</a>

<!-- Core Technology Badges -->
<p>
  <img src="https://img.shields.io/badge/Amazon_Bedrock-AgentCore-FF9900?style=for-the-badge&logo=amazonaws&logoColor=0A1628" alt="Amazon Bedrock AgentCore" />
  <img src="https://img.shields.io/badge/Model-Amazon_Nova_2_Lite-0A1628?style=for-the-badge&logo=amazonaws&logoColor=FF9900" alt="Amazon Nova 2 Lite" />
  <img src="https://img.shields.io/badge/SDK-Strands_Agents-06B6D4?style=for-the-badge&logo=python&logoColor=0A1628" alt="Strands Agents SDK" />
  <img src="https://img.shields.io/badge/Protocol-MCP_Streamable_HTTP-0F2342?style=for-the-badge&logo=databricks&logoColor=22D3EE" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/Governance-Cedar_Policies-10B981?style=for-the-badge&logo=shield&logoColor=white" alt="Cedar Policy Engine" />
</p>

<!-- Repository & Portfolio Status Badges -->
<p>
  <a href="https://github.com/dineshkumar12789/AWS_PROJECT/stargazers">
    <img src="https://img.shields.io/github/stars/dineshkumar12789/AWS_PROJECT?style=flat-square&color=FF9900&labelColor=0A1628&label=Stars" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/dineshkumar12789/AWS_PROJECT/network/members">
    <img src="https://img.shields.io/github/forks/dineshkumar12789/AWS_PROJECT?style=flat-square&color=06B6D4&labelColor=0A1628&label=Forks" alt="GitHub Forks" />
  </a>
  <a href="https://github.com/dineshkumar12789/AWS_PROJECT/commits/main">
    <img src="https://img.shields.io/github/last-commit/dineshkumar12789/AWS_PROJECT?style=flat-square&color=22D3EE&labelColor=0A1628&label=Last%20Commit" alt="Last Commit" />
  </a>
  <img src="https://img.shields.io/github/repo-size/dineshkumar12789/AWS_PROJECT?style=flat-square&color=1E3A5F&labelColor=0A1628&label=Repo%20Size" alt="Repo Size" />
  <img src="https://img.shields.io/github/languages/top/dineshkumar12789/AWS_PROJECT?style=flat-square&color=FF9900&labelColor=0A1628" alt="Top Language" />
  <img src="https://img.shields.io/badge/Labs_Status-6_Verified_%7C_3_Partial_%7C_1_Pending-06B6D4?style=flat-square&labelColor=0A1628" alt="Labs Status" />
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white&labelColor=0A1628" alt="Python 3.12+" />
</p>

<!-- Quick Navigation -->
<p>
  <a href="#-project-overview">Overview</a> •
  <a href="#-problem-statement--solution">Problem & Solution</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-aws-services--technology-stack">Tech Stack</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-lab-110-implementation-status">Labs 1–10</a> •
  <a href="#-project-folder-structure">Structure</a> •
  <a href="#-installation--configuration">Setup</a> •
  <a href="#-application-workflow">Workflow</a> •
  <a href="#-security--authentication">Security</a> •
  <a href="#-future-enhancements">Roadmap</a> •
  <a href="#-credits--acknowledgements">Credits</a> •
  <a href="#-maintainer">Maintainer</a>
</p>

<img src="assets/wave-divider.svg" width="100%" alt="Animated Wave Divider" />

</div>

---

## 📌 Project Overview

**AWS AgentCore – Customer Support AI Platform** is a cloud-native agentic AI system built with **Amazon Bedrock AgentCore**, the **Strands Agents SDK**, and **Amazon Nova 2 Lite** (`global.amazon.nova-2-lite-v1:0`).

Developed across a structured 10-lab AWS workshop curriculum, the repository implements two complementary AgentCore architectures in one unified CDK-managed project:

1. **`CustomerSupport` (Code-First AgentCore Runtime):** A streaming Python agent deployed on AgentCore Runtime (`V2`) featuring Amazon Cognito JWT authentication, actor-isolated short-term and semantic memory, local catalog/return-policy tools, a Flask + Server-Sent Events (SSE) chat web app, and Model Context Protocol (MCP) Gateway tools governed by deterministic **Cedar** policies.
2. **`OrderResearch` (Zero-Code AgentCore Harness):** A declarative YAML-configured specialist agent (`harness.yaml`) using OAuth 2.0 `CLIENT_CREDENTIALS` machine-to-machine authentication to query Gateway tools and generate structured warranty comparison reports inside `/tmp/`.

---

## 🎯 Problem Statement & Solution

### The Problem

Traditional customer support chatbots face critical architectural bottlenecks:
- **Stateless Interactions:** Rule-based bots lose customer context as soon as a session ends.
- **Unconstrained Tool Risk:** Giving an LLM raw access to refund or order backends without deterministic authorization creates financial exposure.
- **Siloed Integrations:** Hardcoded REST wrappers break easily when adding external capabilities like warranty Lambdas or live web search.
- **Weak Identity Isolation:** Without verified per-user identity propagation, multi-session memory and tool permissions risk cross-user leakage.

### The AgentCore Solution

| Challenge Area | Architectural Solution in This Project |
| :--- | :--- |
| **Reasoning & Streaming** | `BedrockAgentCoreApp` + Strands `Agent` using `global.amazon.nova-2-lite-v1:0` with real-time `stream_async()` SSE output |
| **Persistent Context** | AgentCore Memory (`SharedMemory`) combining `SEMANTIC` facts (`/users/{actorId}/facts`) and `SUMMARIZATION` (`/summaries/{actorId}/{sessionId}`) |
| **Unified Tooling** | AgentCore MCP Gateway (`my-gateway-secure`) exposing AWS Lambda targets (`WarrantyCheck`, `ProcessRefund`) and a managed `WebSearch` connector |
| **Deterministic Guardrails** | AgentCore Policy Engine (`SupportPolicyEngine` in `ENFORCE` mode) validating tool arguments and `OAuthUser` principals with **Cedar** |
| **Zero-Code Research** | Declarative `OrderResearch` Harness authenticating via `gateway-egress-oauth` M2M credentials |

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 🏛 System Architecture

The diagram below maps every component declared in [`agentcore/agentcore.json`](agentcore/agentcore.json), [`app/CustomerSupport/`](app/CustomerSupport/main.py), and [`app/OrderResearch/`](app/OrderResearch/harness.yaml).

```mermaid
flowchart TB
    classDef navy fill:#0A1628,stroke:#22D3EE,color:#F8FAFC,stroke-width:2px
    classDef cyan fill:#0F2342,stroke:#06B6D4,color:#E0F2FE,stroke-width:2px
    classDef orange fill:#431407,stroke:#FF9900,color:#FFEDD5,stroke-width:2px
    classDef emerald fill:#064E3B,stroke:#10B981,color:#ECFDF5,stroke-width:2px
    classDef slate fill:#1E293B,stroke:#94A3B8,color:#E2E8F0,stroke-width:1.5px

    CUST(["Customer Browser"]):::navy
    OPS(["Research Operator / CLI"]):::navy

    subgraph WebTier["Interactive Web Interface (Lab 06)"]
        FLASK["Flask Backend (127.0.0.1:8501)<br/>frontend.py + templates/index.html<br/>SSE ReadableStream Client"]:::cyan
    end

    subgraph AuthTier["Identity & OAuth Layer (Lab 04 & Lab 08)"]
        COGNITO["Amazon Cognito User Pool<br/>OIDC Discovery & JWT Issuance"]:::navy
        OAUTH["AgentCore Identity Token Vault<br/>OAuth2 CLIENT_CREDENTIALS (M2M)"]:::navy
    end

    subgraph RuntimeTier["Bedrock AgentCore Execution Layer"]
        RT["AgentCore Runtime V2 (CustomerSupport)<br/>Strands SDK + PyJWT + Dynamic UTC Prompt"]:::cyan
        HARNESS["AgentCore Harness (OrderResearch)<br/>harness.yaml + Sandbox /tmp Reports"]:::cyan
        NOVA["Amazon Nova 2 Lite<br/>global.amazon.nova-2-lite-v1:0"]:::orange
        MEM["AgentCore Memory (SharedMemory)<br/>SEMANTIC Facts + SUMMARIZATION"]:::orange
    end

    subgraph GatewayTier["MCP Gateway & Cedar Governance (Lab 03, 07, 10)"]
        GW["AgentCore MCP Gateway (/mcp)<br/>my-gateway-secure (CUSTOM_JWT)"]:::orange
        CEDAR["Cedar Policy Engine (SupportPolicyEngine)<br/>ENFORCE Mode · Default-Deny"]:::emerald
    end

    subgraph Targets["Downstream Tools & Connectors"]
        WL["AWS Lambda<br/>WarrantyCheck"]:::orange
        RL["AWS Lambda<br/>ProcessRefund"]:::orange
        WS["Managed Connector<br/>WebSearch (maxResults=10)"]:::orange
    end

    subgraph Telemetry["Observability & Evaluation (Lab 05)"]
        CW["CloudWatch + OpenTelemetry<br/>aws-opentelemetry-distro · QualityMonitor"]:::slate
    end

    CUST -->|Local Web UI| FLASK
    FLASK -->|USER_PASSWORD_AUTH via Env Vars| COGNITO
    COGNITO -->|Bearer AccessToken| FLASK
    FLASK -->|POST /invocations + SSE| RT

    OPS -->|Invoke Harness| HARNESS
    HARNESS -->|M2M Token| OAUTH
    OAUTH -->|Client Credentials| COGNITO

    RT <-->|ConverseStream| NOVA
    RT <-->|Actor-Isolated Recall| MEM
    HARNESS <-->|Inference| NOVA
    HARNESS <-->|Managed Memory| MEM

    RT -->|Streamable HTTP + User JWT| GW
    HARNESS -->|Streamable HTTP + M2M Token| GW

    GW -->|Authorize Action & Input| CEDAR
    CEDAR -->|Permit: OAuthUser| WL
    CEDAR -->|Permit: amount under 100 & defective| RL
    CEDAR -->|Permit: OAuthUser| WS

    RT -.->|Traces & Logs| CW
    GW -.->|Gateway Metrics| CW
```

<img src="assets/wave-divider.svg" width="100%" alt="Animated Wave Divider" />

## 🛠 AWS Services & Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,python,flask,html,css,js,ts,git,github&theme=dark" alt="Technology Stack Icons" />

</div>

<br/>

| Layer | Technology / AWS Service | Role in Architecture |
| :--- | :--- | :--- |
| **Foundation Model** | **Amazon Bedrock (`global.amazon.nova-2-lite-v1:0`)** | Reasoning, tool selection, and streaming responses across Runtime & Harness |
| **Agent Hosting** | **Bedrock AgentCore Runtime (`V2`)** | Serverless ARM64 Python 3.14 (`CodeZip`) hosting `POST /invocations` & `GET /ping` |
| **Agent Framework** | **Strands Agents SDK (`strands-agents`)** | `@tool` definitions, `BedrockModel`, `Agent` loop, and `stream_async()` |
| **Memory** | **AgentCore Memory (`SharedMemory`)** | 30-day event store with `SEMANTIC` user facts and `SUMMARIZATION` context |
| **Tool Gateway** | **AgentCore Gateway + MCP (`mcp`)** | Streamable HTTP `/mcp` server bridging AWS Lambda functions & `WebSearch` |
| **Policy Engine** | **AgentCore Policy (`Cedar`)** | `SupportPolicyEngine` enforcing refund caps, reason rules, and tool permissions |
| **Zero-Code Agent** | **AgentCore Harness (`OrderResearch`)** | YAML-driven research specialist with built-in file/shell tools and M2M OAuth |
| **Identity** | **Amazon Cognito + AgentCore Identity** | `CUSTOM_JWT` authorizers (`sub` isolation) and `CLIENT_CREDENTIALS` Token Vault |
| **Compute Tools** | **AWS Lambda** | Serverless execution for `WarrantyCheck` and `ProcessRefund` |
| **Observability** | **Amazon CloudWatch + OpenTelemetry** | `aws-opentelemetry-distro` tracing and `QualityMonitor` online eval config |
| **IaC** | **AWS CDK (`@aws/agentcore-cdk`, TypeScript)** | Synthesizes `agentcore/agentcore.json` into CloudFormation stacks |
| **Web Frontend** | **Flask + HTML5 + CSS3 + ES6 JavaScript** | Local dark-themed chat UI consuming direct SSE streams from AgentCore |

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## ✨ Key Features

- **Real-Time SSE Streaming:** Asynchronous token streaming (`agent.stream_async`) rendered incrementally in the browser (`ReadableStream`) and unwrap-ready on CLI via [`sse.jq`](sse.jq).
- **Actor-Isolated Persistent Memory:** Uses the Cognito JWT `sub` claim as `actor_id`, retrieving top-3 relevant semantic facts and session summaries (`relevance_score=0.3`) with prompt guardrails against hallucinated ownership.
- **Deterministic Cedar Governance:** Blocks unauthorized refunds before Lambda execution—allowing refunds only when `context.input.amount < 100` **and** `context.input.reason` matches `*defective*` / `*Defective*`.
- **Dynamic UTC-Aware Web Search:** Recomputes `build_system_prompt()` on every `invoke()` call to inject the current UTC date and 7-day window (`filters.publishedDateFilter`) for accurate citation-backed searches.
- **Dual Execution Paradigms:** Demonstrates both code-first agents (`app/CustomerSupport/main.py`) and declarative zero-code agents (`app/OrderResearch/harness.yaml`).
- **Environment-Driven Secrets:** Refactored frontend credentials to read `COGNITO_USERNAME` and `COGNITO_PASSWORD` from environment variables with strict `.gitignore` protections.

<img src="assets/wave-divider.svg" width="100%" alt="Animated Wave Divider" />

## 📊 Lab 1–10 Implementation Status

> [!IMPORTANT]
> **Honest Verification Policy:** Status below strictly reflects what has been verified in this repository. **Labs 05, 06, and 07** are marked **Partially Verified** (pending CloudWatch Omni/custom evaluators, full browser testing, and full end-to-end refund verification respectively), and **Lab 09** (prompt/tool optimization and A/B testing) is marked **Pending**.

```mermaid
flowchart LR
    classDef ok fill:#064E3B,stroke:#10B981,color:#ECFDF5,stroke-width:2px
    classDef part fill:#78350F,stroke:#FF9900,color:#FEF3C7,stroke-width:2px
    classDef pend fill:#1E293B,stroke:#64748B,color:#CBD5E1,stroke-width:2px

    L1["01 Runtime"]:::ok --> L2["02 Memory"]:::ok --> L3["03 Gateway"]:::ok --> L4["04 Identity"]:::ok --> L5["05 Observability"]:::part
    L5 --> L6["06 Web App"]:::part --> L7["07 Cedar Policy"]:::part --> L8["08 Harness"]:::ok --> L9["09 Optimization"]:::pend --> L10["10 Web Search"]:::ok
```

| Lab | Module | Implemented Artifacts & Capabilities | Status |
| :-: | :--- | :--- | :--- |
| **01** | **AgentCore Runtime** | `BedrockAgentCoreApp`, Strands SDK, Amazon Nova 2 Lite, `get_product_info` (`PROD-001`–`PROD-005`), `get_return_policy`, `stream_async` SSE | ![Verified](https://img.shields.io/badge/Verified-Complete-10B981?style=flat-square) |
| **02** | **AgentCore Memory** | `SharedMemory` (`SEMANTIC` + `SUMMARIZATION`, 30-day expiry), `AgentCoreMemorySessionManager`, actor isolation, memory safety prompt rules | ![Verified](https://img.shields.io/badge/Verified-Complete-10B981?style=flat-square) |
| **03** | **AgentCore Gateway** | `my-gateway-secure` (`/mcp`), `MCPClient` over Streamable HTTP, `WarrantyCheck` & `ProcessRefund` Lambda schemas, `WebSearch` connector | ![Verified](https://img.shields.io/badge/Verified-Complete-10B981?style=flat-square) |
| **04** | **Identity & Auth** | Cognito `CUSTOM_JWT` authorizers on Runtime & Gateway, `Authorization` header allowlist, `extract_user_id()` via `pyjwt`, token-aware agent caching | ![Verified](https://img.shields.io/badge/Verified-Complete-10B981?style=flat-square) |
| **05** | **Observability & Eval** | `aws-opentelemetry-distro` instrumentation & `QualityMonitor` (`Builtin.Helpfulness`, `Builtin.GoalSuccessRate`) configured; CloudWatch Omni setup & custom evaluators incomplete | ![Partial](https://img.shields.io/badge/Partially_Verified-Partial-FF9900?style=flat-square) |
| **06** | **Interactive Web App** | Flask server (`127.0.0.1:8501`) and Cognito authentication verified; `index.html` SSE client implemented, full interactive browser testing unverified | ![Partial](https://img.shields.io/badge/Partially_Verified-Partial-FF9900?style=flat-square) |
| **07** | **AI Governance (Cedar)** | `SupportPolicyEngine` (`ENFORCE`) deployed with `refund_limit_policy`, `refund_reason_policy`, `warranty_check_policy`, and `web_search_policy`; full end-to-end refund verification pending | ![Partial](https://img.shields.io/badge/Partially_Verified-Partial-FF9900?style=flat-square) |
| **08** | **Zero-Code Harness** | `OrderResearch` (`harness.yaml` + `system-prompt.md`), OAuth2 `CLIENT_CREDENTIALS` M2M Gateway access, verified warranty comparison report scenario in `/tmp/` | ![Verified](https://img.shields.io/badge/Verified-Complete-10B981?style=flat-square) |
| **09** | **Agent Optimization** | Automated prompt/tool optimization and A/B testing methodology documented conceptually; exercises not executed or verified | ![Pending](https://img.shields.io/badge/Pending-Not_Executed-64748B?style=flat-square) |
| **10** | **Intelligent Web Search** | `WebSearch` connector (`maxResults=10`), per-request `build_system_prompt()` UTC date windows, `publishedDateFilter`, source URL citations | ![Verified](https://img.shields.io/badge/Verified-Complete-10B981?style=flat-square) |

<details>
<summary><b>⚖️ Expected Cedar Policy Decision Matrix (Lab 07 — Pending Full End-to-End Refund Verification)</b></summary>

| Request Scenario | Tool Input | Expected Cedar Decision | Governing Rule |
| :--- | :--- | :--- | :--- |
| **\$50 Defective Refund** | `amount: 50`, `reason: "defective item"` | **Allowed** | `refund_limit_policy` (`< 100`) & `refund_reason_policy` satisfied |
| **\$500 Defective Refund** | `amount: 500`, `reason: "defective item"` | **Denied** | Fails `context.input.amount < 100` |
| **\$50 Change-of-Mind Refund** | `amount: 50`, `reason: "changed mind"` | **Denied** | Triggered by `forbid ... unless *defective*` |
| **Authenticated Warranty Check** | `product_id: "PROD-002"` + JWT | **Allowed** | Permitted by `warranty_check_policy` for `OAuthUser` |

</details>

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 📁 Project Folder Structure

```text
AWS_PROJECT/
├── assets/                                   # Animated SVG visual assets (Dark Navy, AWS Orange, Cyan)
│   ├── hero-banner.svg                       # Custom animated hero banner
│   ├── wave-divider.svg                      # Animated gradient wave section divider
│   ├── stream-divider.svg                    # Animated signal-beam section divider
│   └── footer-banner.svg                     # Custom animated closing footer banner
│
├── agentcore/                                # AgentCore manifest & CDK infrastructure
│   ├── agentcore.json                        # Sanitized Runtime, Memory, Gateway, Cedar Policy, Eval & Harness config
│   ├── aws-targets.json                      # Deployment target placeholders (<AWS_ACCOUNT_ID>, <AWS_REGION>)
│   └── cdk/                                  # TypeScript AWS CDK app managed by AgentCore CLI
│       ├── bin/cdk.ts                        # CDK entrypoint resolving target stacks
│       ├── lib/cdk-stack.ts                  # AgentCoreStack instantiating AgentCoreApplication
│       ├── cdk.json                          # CDK context configuration
│       ├── package.json                      # @aws/agentcore-cdk & aws-cdk-lib dependencies
│       ├── package-lock.json                 # Locked Node dependency tree
│       └── tsconfig.json                     # TypeScript compiler configuration
│
├── app/
│   ├── CustomerSupport/                      # Code-first AgentCore Runtime application
│   │   ├── main.py                           # BedrockAgentCoreApp entrypoint, JWT sub extraction, dynamic UTC prompt, tools
│   │   ├── pyproject.toml                    # Python dependencies (bedrock-agentcore, strands-agents, mcp, flask, pyjwt, otel)
│   │   ├── uv.lock                           # Locked Python dependency graph
│   │   ├── README.md                         # Runtime HTTP protocol contract & build guide
│   │   ├── AGENTS.md                         # Coding-agent guidelines for CustomerSupport runtime
│   │   ├── model/load.py                     # BedrockModel loader (global.amazon.nova-2-lite-v1:0)
│   │   ├── memory/session.py                 # AgentCoreMemorySessionManager (semantic & summary retrieval)
│   │   ├── mcp_client/client.py              # Streamable HTTP MCPClient forwarding caller Bearer JWT
│   │   ├── tool/
│   │   │   ├── warranty_schema.json          # Schema for WarrantyCheck Lambda (check_warranty)
│   │   │   └── refund_schema.json            # Schema for ProcessRefund Lambda (process_refund)
│   │   └── frontend/
│   │       ├── frontend.py                   # Flask server reading Cognito config/credentials from env vars
│   │       └── templates/index.html          # Dark-mode SSE chat interface with UUID session controls
│   │
│   └── OrderResearch/                        # Zero-code AgentCore Harness application
│       ├── harness.yaml                      # Declarative Harness config (Nova 2 Lite, OAuth M2M Gateway)
│       └── system-prompt.md                  # Order research specialist & /tmp/ report instructions
│
├── .gitignore                                # Excludes .env*, agentcore/.cli/*, trace.json, *.bak, *.before-secure, cdk.out
├── sse.jq                                    # jq filter to unwrap streamed SSE JSON chunks
└── README.md                                 # Project portfolio documentation (this file)
```

<img src="assets/wave-divider.svg" width="100%" alt="Animated Wave Divider" />

## ⚡ Installation & Configuration

> [!WARNING]
> **Workshop Resource Notice:** Original workshop AWS resources (Cognito User Pool, Lambda functions, Gateway endpoints, and IAM roles) have expired and been scrubbed from configuration files. Recreate these resources in your own AWS account and replace `<PLACEHOLDER>` values before deploying.

### Prerequisites

- **Python 3.12+** & **[uv](https://docs.astral.sh/uv/)**
- **Node.js 20+** (for `agentcore/cdk`)
- **AWS CLI v2** & **Bedrock AgentCore CLI** (`agentcore`)
- **Amazon Bedrock** model access enabled for `global.amazon.nova-2-lite-v1:0`

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/dineshkumar12789/AWS_PROJECT.git
cd AWS_PROJECT

cd app/CustomerSupport
uv sync
cd ../..
```

### 2. Configure AWS & AgentCore Placeholders

1. Configure AWS CLI credentials (`aws configure`) and verify access (`aws sts get-caller-identity`).
2. Update placeholder values (`<AWS_ACCOUNT_ID>`, `<AWS_REGION>`, `<COGNITO_USER_POOL_ID>`, `<COGNITO_WEB_CLIENT_ID>`, `<COGNITO_M2M_CLIENT_ID>`, `<GATEWAY_ID>`, `<OAUTH_PROVIDER_NAME>`, `<RESOURCE_SERVER_ID>`) in:
   - [`agentcore/aws-targets.json`](agentcore/aws-targets.json)
   - [`agentcore/agentcore.json`](agentcore/agentcore.json)
   - [`app/OrderResearch/harness.yaml`](app/OrderResearch/harness.yaml)
3. Provision in your AWS account:
   - **Amazon Cognito User Pool** with a Web App Client (`ALLOW_USER_PASSWORD_AUTH`) and an M2M App Client (`client_credentials` + read scope).
   - **Two AWS Lambda Functions** (`workshop-warranty-check` and `workshop-process-refund`) matching [`warranty_schema.json`](app/CustomerSupport/tool/warranty_schema.json) and [`refund_schema.json`](app/CustomerSupport/tool/refund_schema.json).

### 3. Build, Deploy & Run Locally

```bash
# Synthesize & deploy AgentCore stack
agentcore build
agentcore deploy
agentcore status
```

Set your local environment variables (never commit secrets; store local-only values in `agentcore/.env.local`):

```bash
export AWS_REGION="<AWS_REGION>"
export RUNTIME_ARN="arn:aws:bedrock-agentcore:<AWS_REGION>:<AWS_ACCOUNT_ID>:runtime/<RUNTIME_ID>"
export COGNITO_WEB_CLIENT_ID="<COGNITO_WEB_CLIENT_ID>"
export COGNITO_USERNAME="<COGNITO_USERNAME>"
export COGNITO_PASSWORD="<COGNITO_PASSWORD>"

cd app/CustomerSupport
uv run python -m frontend.frontend
```

Open **`http://127.0.0.1:8501`** to launch the interactive chat UI, or test locally via `agentcore dev` and unwrap CLI SSE output with `jq -r -f sse.jq`.

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 🔄 Application Workflow

```mermaid
sequenceDiagram
    autonumber
    participant User as Customer Browser (index.html)
    participant Flask as Flask Server (frontend.py)
    participant Cognito as Amazon Cognito
    participant RT as AgentCore Runtime (main.py)
    participant Mem as AgentCore Memory
    participant Nova as Amazon Nova 2 Lite
    participant GW as MCP Gateway + Cedar
    participant Tool as Lambda / WebSearch

    Flask->>Cognito: initiate_auth (USER_PASSWORD_AUTH via Env Vars)
    Cognito-->>Flask: AccessToken (JWT)
    Flask-->>User: Render UI with Token, Region & Runtime ARN

    User->>RT: POST /invocations (Bearer JWT + Session UUID)
    RT->>RT: extract_user_id() + build_system_prompt(UTC)
    RT->>Mem: Retrieve /users/{actorId}/facts & /summaries/{actorId}/{sessionId}
    Mem-->>RT: Relevant Historical Context
    RT->>Nova: stream_async(prompt + local/MCP tools + memory)

    opt External Tool Required
        Nova-->>RT: Request MCP Tool Execution
        RT->>GW: POST /mcp (tools/call + Bearer JWT)
        GW->>GW: SupportPolicyEngine Evaluates Cedar Rules
        alt Permitted
            GW->>Tool: Invoke WarrantyCheck / ProcessRefund / WebSearch
            Tool-->>GW: Structured JSON Result
            GW-->>RT: Tool Response
        else Denied
            GW-->>RT: Cedar Authorization Denial
        end
        RT->>Nova: Resume Reasoning with Tool Output
    end

    Nova-->>RT: Stream Response Tokens
    RT-->>User: text/event-stream Chunks
    RT->>Mem: Persist Turn Events Async
```

<img src="assets/wave-divider.svg" width="100%" alt="Animated Wave Divider" />

## 🔐 Security & Authentication

- **Zero Hardcoded Credentials:** [`frontend.py`](app/CustomerSupport/frontend/frontend.py) reads `AWS_REGION`, `RUNTIME_ARN`, `COGNITO_WEB_CLIENT_ID`, `COGNITO_USERNAME`, and `COGNITO_PASSWORD` strictly from environment variables.
- **Dual-Boundary JWT Validation:** Both AgentCore Runtime and MCP Gateway enforce `CUSTOM_JWT` authorization against Amazon Cognito before request execution.
- **Actor-Level Memory Isolation:** `extract_user_id()` extracts the JWT `sub` claim as `actor_id`, isolating semantic facts and session summaries per user, while `get_or_create_agent()` refreshes the `MCPClient` whenever a caller's Bearer token changes.
- **Default-Deny Cedar Governance:** `SupportPolicyEngine` enforces deterministic `permit` and `forbid` rules at the Gateway boundary (`refund_limit_policy`, `refund_reason_policy`, `warranty_check_policy`, `web_search_policy`).
- **M2M OAuth for Headless Research:** `OrderResearch` uses `CLIENT_CREDENTIALS` via AgentCore Identity Token Vault rather than embedded static credentials.
- **Repository Hygiene (`.gitignore`):** Ignores `.env`, `.env.*` (except `!.env.example`), `agentcore/.cli/*`, `trace.json`, `*.trace.json`, `*.log`, `*.bak`, `*.before-secure`, and `agentcore/cdk/dist/`.
- **Prototype Security Notes:**
  - `main.py` calls `jwt.decode(token, options={"verify_signature": False})` relying on AgentCore Runtime's upstream `CUSTOM_JWT` authorizer; add JWKS signature verification if exposing the server outside managed AgentCore Runtime.
  - `frontend.py` uses `USER_PASSWORD_AUTH` for local workshop demos; replace with **OAuth 2.0 Authorization Code + PKCE** via Cognito Hosted UI for multi-user production deployments.

<img src="assets/stream-divider.svg" width="100%" alt="Animated Stream Divider" />

## 🚀 Future Enhancements

- [ ] **Production Authentication Flow:** Replace `USER_PASSWORD_AUTH` in `frontend.py` with per-user OAuth 2.0 Authorization Code + PKCE and add JWKS signature validation inside `main.py`.
- [ ] **CI/CD Automation:** Add GitHub Actions for Python linting, `agentcore build` CDK synth validation, and automated security/secret scanning.
- [ ] **Complete Lab 05, Lab 06, Lab 07 & Lab 09 Verification:** Enable CloudWatch GenAI Observability (Omni) dashboards and custom evaluators, run full browser UI verification and end-to-end refund policy tests, and execute trace-driven prompt/tool A/B testing optimization.
- [ ] **Human-Agent Escalation:** Route denied high-value refunds (`>= $100`) or change-of-mind cases to live support ticketing workflows.
- [ ] **Responsive Mobile UI & Rich Formatting:** Upgrade `templates/index.html` with Markdown response rendering and persistent session history.

<img src="assets/wave-divider.svg" width="100%" alt="Animated Wave Divider" />

## 🙏 Credits & Acknowledgements

### Inherited Workshop Base & Original Contributor
- **Official AWS Bedrock AgentCore Workshop:** Built upon the official AWS Bedrock AgentCore workshop curriculum, Strands Agents SDK patterns, and AWS CDK constructs (`@aws/agentcore-cdk`).
- **Original Project Contributor — MANIVELKUMAR S (`manivelk036-boop`):** Authored the inherited 10-lab workshop implementation (`CustomerSupport` runtime, `OrderResearch` harness, Flask + SSE web client, Cedar policies, CDK infrastructure) and performed the initial secret sanitization and clean repository baseline.

### Repository Customization & Maintenance Contributions
- **Dinesh Kumar (`dineshkumar12789`):** Customized and adapted the project for `dineshkumar12789/AWS_PROJECT`, audited and aligned Lab 1–10 verification statuses accurately (explicitly separating verified, partially verified, and pending stages), redesigned the portfolio README with a dark-navy/AWS-orange/cyan visual theme, and created bespoke animated SVG banner and divider assets.

---

## 👨‍💻 Maintainer

<div align="center">

### **Dinesh Kumar**

**AWS Cloud & Agentic AI Portfolio Maintainer (`dineshkumar12789/AWS_PROJECT`)**

<p>
  <a href="https://github.com/dineshkumar12789">
    <img src="https://img.shields.io/badge/GitHub-dineshkumar12789-0A1628?style=for-the-badge&logo=github&logoColor=22D3EE" alt="Dinesh Kumar GitHub" />
  </a>
  <a href="https://github.com/dineshkumar12789/AWS_PROJECT">
    <img src="https://img.shields.io/badge/Repository-AWS__PROJECT-FF9900?style=for-the-badge&logo=amazonaws&logoColor=0A1628" alt="AWS_PROJECT Repository" />
  </a>
</p>

<br/>

<img src="assets/footer-banner.svg" width="100%" alt="AWS_PROJECT Footer Banner" />

</div>
