# ACP ↔ LangGraph / LangChain Bridge

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=OsgiliathEnterprise_acp-langgraph-langchain-bridge&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=OsgiliathEnterprise_acp-langgraph-langchain-bridge)
![Maven Central Version](https://img.shields.io/maven-central/v/net.osgiliath.ai/acp-langraph-langchain-bridge)

A Spring Boot library module that bridges the **Agent Client Protocol (ACP)** with **LangChain4j** and **LangGraph4j**,
enabling ACP-compatible IDEs/clients to interact with a LangChain4j-powered AI agent over standard I/O.

## Overview

```
┌──────────────┐   stdio (JSON-RPC)   ┌───────────────────────────────────────────────┐
│  ACP Client  │ ◄──────────────────► │  acp-langraph-langchain-bridge                │
│  (IDE / CLI) │                      │                                               │
└──────────────┘                      │  ┌─────────────────┐   ┌──────────────────┐   │
                                      │  │ AcpAgentRunner   │──►│ LangGraph4j      │   │
                                      │  │ (Kotlin, ACP SDK)│   │ AcpAgentSupport  │   │
                                      │  └────────┬────────┘   └────────┬─────────┘   │
                                      │           │                     │              │
                                      │           ▼                     ▼              │
                                      │  ┌─────────────────┐   ┌──────────────────┐   │
                                      │  │ ACP SDK          │   │ LangGraph4jAdapter│   │
                                      │  │ (protocol layer) │   │ (orchestrator)   │   │
                                      │  └─────────────────┘   └────────┬─────────┘   │
                                      │                                 │              │
                                      │                                 ▼              │
                                      │                        ┌──────────────────┐   │
                                      │                        │ PromptGraph      │   │
                                      │                        │ (StateGraph)     │   │
                                      │                        └──────────────────┘   │
                                      └───────────────────────────────────────────────┘
```

The bridge has two clearly separated halves:

| Layer                                                                                         | Language | Responsibility                                                                                                                            |
|-----------------------------------------------------------------------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **ACP transport** (`AcpAgentRunner`)                                                          | Kotlin   | Speaks the ACP protocol over stdio using the official ACP SDK. Translates ACP session/prompt events into calls on the Java side.          |
| **Agent orchestration** (`LangGraph4jAcpAgentSupport` → `LangGraph4jAdapter` → `PromptGraph`) | Java     | Runs the actual LLM agent logic using LangChain4j models and a LangGraph4j state graph. Streams tokens back through a callback interface. |

## Key Components

### `AcpAgentRunner` (Kotlin)

Entry point that boots the ACP server. It:

1. Creates a `StdioTransport` (reads JSON-RPC from stdin, writes to stdout).
2. Registers an `AgentSupport` implementation that delegates to the Java `AcpAgentSupportBridge`.
3. Converts ACP `prompt()` calls into a Kotlin `Flow<Event>`, forwarding streamed tokens as `AgentMessageChunk` events
   and signalling completion with a `PromptResponse`.

### `AcpAgentSupportBridge` (Java interface)

Defines the contract between the Kotlin ACP layer and the Java agent layer:

- **`getAgentInfo()`** – returns the agent name and version advertised to ACP clients.
- **`createSession(sessionId, cwd, mcpServers)`** – creates a new session.
- **`AcpSessionBridge`** – per-session interface with `processPrompt()` (async, non-streaming) and `streamPrompt()` (
  streaming via `TokenConsumer` callbacks).

### `LangGraph4jAcpAgentSupport` (Java)

Spring `@Component` implementing `AcpAgentSupportBridge`. Creates sessions backed by the `LangGraph4jAdapter`. The
non-streaming `processPrompt()` is internally built on top of `streamPrompt()`, accumulating tokens into a single
`CompletableFuture<String>`.

### `LangGraph4jAdapter` (Java)

The core orchestrator. For each prompt it:

1. Builds a `StateGraph<ChatState>` via the injected `PromptGraph`.
2. Compiles the graph and calls `app.stream(...)`.
3. Iterates the resulting `NodeOutput` / `StreamingOutput` sequence:
    - **`StreamingOutput` chunks** are forwarded to the ACP `TokenConsumer` in real time.
    - **Regular `NodeOutput` snapshots** (state transitions) are silently consumed.
4. Signals `onComplete()` or `onError()` when the graph finishes.

### `PromptGraph` (Java interface)

Abstraction for the LangGraph4j state graph definition. Implementations wire up nodes (e.g. an *agent* node that calls
an LLM, a *tools* node) and conditional edges (e.g. route back to the agent when tool calls are requested, or route to
`END`).

### `AcpState` (Java)

Extends LangGraph4j's `MessagesState<ChatMessage>`, carrying the conversation history through the graph. Includes a
serializer for state persistence and an optional `next` field used for routing decisions.

## Streaming Architecture

```
ACP Client ──prompt──► AcpAgentRunner ──streamPrompt──► LangGraph4jAdapter
                                                              │
                                                     graph.buildGraph()
                                                     app.stream(userMessage)
                                                              │
                                                              ▼
                                               ┌──────────────────────────┐
                                               │  LangGraph4j Runtime     │
                                               │  ┌──────┐   ┌────────┐  │
                                               │  │ Agent │──►│ Tools  │  │
                                               │  │ Node  │◄──│ Node   │  │
                                               │  └──────┘   └────────┘  │
                                               │  StreamingOutput chunks  │
                                               └────────────┬─────────────┘
                                                             │
                              onNext(token) ◄────────────────┘
                              onComplete()
                                  │
                                  ▼
ACP Client ◄──AgentMessageChunk──AcpAgentRunner
ACP Client ◄──PromptResponse────AcpAgentRunner
```

1. The `agent` node returns `_streaming_messages` backed by a `StreamingChatGenerator`.
2. The LangGraph4j runtime yields `StreamingOutput` chunks interleaved with `NodeOutput` state snapshots.
3. A **conditional edge** (`routeMessage`) inspects the last message: if it contains tool-call requests the graph loops
   back to execute tools; otherwise it routes to `END`.
4. `LangGraph4jAdapter` forwards each chunk to the `TokenConsumer`, which in turn emits ACP `AgentMessageChunk` events
   over stdio.

## Tech Stack

| Technology                                  | Version | Purpose                                      |
|---------------------------------------------|---------|----------------------------------------------|
| **Java**                                    | 21      | Primary language for agent logic             |
| **Kotlin**                                  | 2.2.20  | ACP SDK integration                          |
| **Spring Boot**                             | 3.5.11  | Dependency injection, application lifecycle  |
| **ACP SDK** (`com.agentclientprotocol:acp`) | 0.17.0  | Agent Client Protocol implementation         |
| **LangChain4j**                             | 1.12.2  | LLM abstraction (chat models, tools, memory) |
| **LangGraph4j**                             | 1.8.10  | Stateful agent graph orchestration           |
| **OpenAI (via LangChain4j)**                | —       | Default LLM provider                         |

## Useful Commands

Run commands from the module root:

```bash
cd /Users/charliemordant/Code/Sources/CodingCrew/acp-langraph-langchain-bridge
```

### Build / Test

```bash
./gradlew clean build --stacktrace
./gradlew test --stacktrace
```

### JaCoCo Coverage

```bash
./gradlew test jacocoTestReport --stacktrace
```

### Dependency Verification (Checksums/Metadata)

Refresh metadata after dependency/plugin changes (lenient), then validate strict mode:

```bash
./gradlew --refresh-dependencies --dependency-verification lenient --write-verification-metadata sha256 help
./gradlew --dependency-verification strict build -x test --stacktrace
```

If strict mode fails after updates, resolve full CI classpaths and retry:

```bash
./gradlew --refresh-dependencies --dependency-verification lenient --write-verification-metadata sha256 \
  build test jacocoTestReport check dependencyCheckAnalyze sonar \
  -Dsonar.qualitygate.wait=false \
  -Dsonar.host.url=https://sonarcloud.io \
  -Dsonar.token=dummy \
  -Dsonar.organization=dummy \
  -Dsonar.projectKey=dummy
./gradlew --dependency-verification strict test --stacktrace
```

### SonarQube / SonarCloud Analysis

Set coordinates and token:

```bash
export SONAR_HOST_URL="https://sonarcloud.io"
export SONAR_TOKEN="<token>"
export SONAR_ORGANIZATION="<organization-key>"
export SONAR_PROJECT_KEY="<project-key>"
```

Run analysis and wait for quality gate:

```bash
./gradlew sonar -Dsonar.qualitygate.wait=true --stacktrace
```

### Dependency Vulnerability Scan

```bash
./gradlew dependencyCheckAnalyze --stacktrace
```

### Publish

```bash
./gradlew publishToMavenLocal --stacktrace
./gradlew clean build publishToMavenLocal --stacktrace
```

### CI-like Local Validation

```bash
./gradlew --dependency-verification strict clean build test jacocoTestReport --stacktrace
./gradlew --dependency-verification strict dependencyCheckAnalyze --stacktrace
./gradlew --dependency-verification strict sonar -Dsonar.qualitygate.wait=true --stacktrace
```

## Troubleshooting

- `DependencyVerificationException`: refresh metadata in lenient mode, then rerun strict mode.
- `Task 'dependencyCheckAnalyze' not found`: ensure OWASP dependency-check plugin is applied.
- Sonar project errors: confirm `SONAR_ORGANIZATION` and `SONAR_PROJECT_KEY` match SonarCloud settings.
- `sonarResolver` URL errors: verify `SONAR_HOST_URL` includes scheme (`https://...`).

## Notes

All log output is directed to **stderr** (see `logback.xml`) so stdout remains clean for ACP JSON-RPC messages.

## Extending

To plug in your own agent logic, implement the `PromptGraph` interface and register it as a Spring `@Component`. The
graph definition determines the agent's behaviour (which LLM to call, which tools to expose, how to route between
nodes).

```java

@Component
public class MyGraph implements PromptGraph {
    @Override
    public StateGraph<AcpState> buildGraph() throws GraphStateException {
        // Define nodes, edges, and conditional routing
    }
}
```
