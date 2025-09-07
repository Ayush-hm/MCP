# MCP Documentation

## Introducing MCP

**MCP (Model Context Protocol)** is a communication layer that provides Claude with context and tools without requiring developers to write tedious code.

### Core Architecture
- MCP client connects to MCP server.
- MCP server contains tools, resources, and prompts as internal components.

### Problem Solved
Traditional approaches require developers to manually author tool schemas and functions for each service integration (e.g., GitHub API tools), creating a maintenance burden for complex services with many features.

### MCP Solution
- Shifts tool definition and execution from the developer's server to a dedicated MCP server.
- MCP server acts as an interface to outside services, wrapping functionality into pre-built tools.

### Key Benefits
- Eliminates the need for developers to write/maintain tool schemas and function implementations.
- Tools are authored and packaged in the MCP server by others, often service providers.

### Common Questions
- **Who authors MCP servers?** Anyone, but often service providers create official implementations.
- **Difference from direct API calls?** Saves developer time by providing pre-built tool schemas/functions instead of manual authoring.
- **Relationship to tool use?** MCP and tool use are complementary. MCP focuses on outsourcing tool creation.

### Core Value
Reduces developer burden by outsourcing tool creation to MCP server implementations rather than requiring custom tool development for each service integration.

---

## MCP Clients

**MCP Client** is the communication interface between your server and the MCP server, providing access to the server's tools.

### Features
- **Transport Agnostic:** Supports multiple protocols (stdin/stdout, HTTP, WebSockets, etc.).
- **Communication:** Message exchange defined by MCP spec:
    - `list tools request/result`: Client asks for available tools.
    - `call tool request/result`: Client requests tool execution.

### Typical Flow
1. User query → Server asks MCP client for tools.
2. MCP client sends `list tools` request to MCP server.
3. Server gets tool list → Sends query + tools to Claude.
4. Claude requests tool execution → Server asks MCP client to run tool.
5. MCP client sends `call tool` request to MCP server.
6. MCP server executes tool → Results flow back → Claude formulates response → User gets answer.

**Note:** MCP client acts as an intermediary, facilitating communication but not executing tools itself.

---

## Project Setup

**MCP Learning Project** is a CLI-based chatbot implementing both client and server components for educational purposes.

### Project Structure
- Custom MCP client connects to a custom MCP server, both built in the same project.
- Fake documents stored in memory only (no persistence).

### Server Tools
- **Tool 1:** Read document contents.
- **Tool 2:** Update document contents.

### Setup Requirements
1. Download `CLI_project.zip` and extract.
2. Configure `.env` with API key.
3. Install dependencies.

### Running the Project
- With UV: `uv run main.py`
- Without UV: `python main.py`

### Verification
- Chat prompt appears and responds to basic queries like "what's one plus one."

---

## Defining Tools with MCP

### Tool Definition
- Use `@mcp.tool` decorator.
- Define function with typed parameters and `Field` descriptions.

### Example Tools
1. **`read_doc_contents`:** Takes `doc_id` as input, returns document content, raises `ValueError` if not found.
2. **`edit_document`:** Takes `doc_id`, `old_string`, and `new_string` as inputs, performs find/replace, validates existence.

### Benefits of MCP Python SDK
- Auto-generates JSON schemas.
- Simplifies server creation.
- Eliminates manual schema writing.

### Implementation Pattern
1. Decorator → Function definition.
2. Parameter typing → Validation.
3. Core logic.

---

## The Server Inspector

**MCP Inspector** is an in-browser debugger for testing MCP servers without connecting to actual applications.
<img src="cli_project\image.png"/>

### Access
1. Run `mcp dev [server_file.py]` in the terminal.
2. Open the provided localhost address.

### Features
- Left sidebar: Connect button.
- Top navigation bar: Resources, Prompts, Tools sections.
- Tools section: Lists available tools for manual testing.

### Testing Process
1. Select tool → Input parameters → Click "Run Tool."
2. Verify output/success message.

**Note:** Inspector is in active development; UI may change, but core functionality remains similar.

---

## Implementing a Client

### MCP Client Implementation
- Wrapper class around client session for connecting to MCP server.
- Manages resource cleanup during shutdown.

### Key Functions
1. **`list_tools()`:** Fetches available tools.
2. **`call_tool()`:** Executes a tool with provided arguments.

### Workflow
1. Application requests tool list.
2. Client calls `list_tools()` → Claude selects tool → Client calls `call_tool()` → Results returned to Claude.

### Testing
- Run `MCP client.py` directly to verify connection and tool listing.

---

## Defining Resources

### Resource Types
1. **Direct/Static:** Static URI (e.g., `docs://documents`).
2. **Templated:** Parameterized URI with wildcards (e.g., `documents/{doc_id}`).

### Implementation
- Use `@mcp.resource` decorator.
- Define URI, MIME type, and function logic.

### Common Pattern
- One resource per distinct read operation (e.g., list items vs fetch single item).

---

## Accessing Resources

### Client Implementation
- **`read_resource`:** Requests resource from MCP server using URI.
- Parses response based on `mime_type`.

### Integration
- Enables document selection via CLI.
- Automatically includes selected resource contents in LLM prompts.

---

## Defining Prompts

### MCP Prompts
- Pre-written, tested instructions exposed by MCP servers.
- Accessed via slash commands (e.g., `/format`).

### Implementation
- Use `@prompt` decorator with name and description.
- Function returns a list of messages (user/assistant format).

### Example
```python
@prompt(name="format", description="rewrites document in markdown")
def format_document(doc_id: str) -> list[messages]:
        return [base.user_message(prompt_text)]
```

---

## Prompts in the Client

### Key Functions
1. **`list_prompts`:** Fetches available prompts.
2. **`get_prompt`:** Retrieves prompt by name and arguments.

### Workflow
1. User types `/format` → Selects document.
2. Prompt with document ID sent to Claude → Claude uses tools → Returns formatted result.

---

## MCP Review

### MCP Server Primitives
1. **Tools:** Model-controlled, used for adding capabilities to Claude.
2. **Resources:** App-controlled, used for fetching data for UI or prompts.
3. **Prompts:** User-controlled, used for predefined workflows.

### Control Patterns
- Need Claude capabilities → Implement tools.
- Need app data → Use resources.
- Need user workflows → Create prompts.

**Examples:**
- Chat starter buttons → Prompts.
- Google Drive document selection → Resources.
- Code execution → Tools.
