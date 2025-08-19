# MCP (Model Context Protocol) Complete Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Core Concepts](#core-concepts)
3. [MCP Architecture](#mcp-architecture)
4. [Creating MCP Servers](#creating-mcp-servers)
5. [Configuring with Claude Code](#configuring-with-claude-code)
6. [Common MCP Patterns](#common-mcp-patterns)
7. [Reference Links](#reference-links)

## Introduction

### What is MCP?
MCP (Model Context Protocol) is a standardized protocol that provides context and tools to Large Language Models (LLMs) in a secure and uniform way. Think of it as **"the USB-C port for AI"** - a universal connector that enables LLMs to interact with external resources and functionality.

### Why Use MCPs?
- **Standardization**: Uniform interface for LLM-resource interactions
- **Security**: Controlled access to external systems
- **Modularity**: Plug-and-play capabilities for AI systems
- **Simplicity**: Reduces boilerplate with high-level abstractions

## Core Concepts

### The Three Pillars of MCP

#### 1. **Tools** 
- Expose functions as executable capabilities
- Similar to POST endpoints in REST APIs
- Allow LLMs to perform actions and computations
- Reference: https://gofastmcp.com/servers/tools

#### 2. **Resources**
- Expose data that can be read by clients
- Similar to GET endpoints in REST APIs  
- Can be static (files) or dynamic (generated)
- Reference: https://gofastmcp.com/servers/resources

#### 3. **Prompts**
- Reusable, parameterized message templates
- Guide LLMs to generate structured responses
- Ensure consistency across interactions
- Reference: https://gofastmcp.com/servers/prompts

## MCP Architecture

### How MCPs Work

```
┌─────────────┐     Protocol      ┌──────────────┐
│   LLM/AI    │ ◄──────────────► │  MCP Server  │
│   Client    │                   │              │
└─────────────┘                   └──────────────┘
       │                                  │
       │                                  │
       ▼                                  ▼
  [User Query]                    [External Resources]
                                  - Databases
                                  - APIs
                                  - File Systems
                                  - Services
```

### Transport Mechanisms
1. **STDIO**: Local process communication (default for Claude Code)
2. **HTTP/HTTPS**: Network-based communication
3. **WebSockets**: Real-time bidirectional communication
4. **In-Memory**: Direct Python object communication

## Creating MCP Servers

### Basic Server Structure

```python
from fastmcp import FastMCP

# Initialize MCP server
mcp = FastMCP(
    name="my-mcp-server",
    description="Custom MCP server for project"
)

# Run the server
if __name__ == "__main__":
    mcp.run()
```

### Implementing Tools

Tools transform Python functions into LLM-callable capabilities:

```python
@mcp.tool
def calculate_sum(a: int, b: int) -> int:
    """Add two numbers together."""
    return a + b

@mcp.tool
async def fetch_data(url: str) -> dict:
    """Fetch data from an API endpoint."""
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.json()
```

**Key Features:**
- Automatic type validation
- Async/sync support
- Error handling
- Parameter documentation from docstrings

### Implementing Resources

Resources expose data that clients can read:

```python
# Static resource
from fastmcp.resources import FileResource

mcp.add_resource(
    FileResource(
        uri="file://config.json",
        path="./config.json",
        description="Application configuration"
    )
)

# Dynamic resource
@mcp.resource("data://stats")
def get_statistics() -> dict:
    """Get current system statistics."""
    return {
        "users": count_users(),
        "requests": count_requests(),
        "timestamp": datetime.now().isoformat()
    }
```

### Implementing Prompts

Prompts create reusable interaction templates:

```python
@mcp.prompt
def analyze_code(language: str, code: str) -> str:
    """Generate a prompt for code analysis."""
    return f"""
    Analyze this {language} code:
    
    ```{language}
    {code}
    ```
    
    Provide:
    1. Code quality assessment
    2. Potential bugs
    3. Optimization suggestions
    """
```

## Configuring with Claude Code

### Installation Methods

#### Method 1: FastMCP Install Command
```bash
# Basic installation
fastmcp install claude-code server.py

# With dependencies
fastmcp install claude-code server.py --with pandas --with requests

# With requirements file
fastmcp install claude-code server.py --with-requirements requirements.txt

# With environment variables
fastmcp install claude-code server.py --env API_KEY=secret --env DB_URL=postgres://...
```

#### Method 2: Manual Configuration
Add to Claude Desktop configuration:
```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["/path/to/server.py"],
      "env": {
        "API_KEY": "your-key"
      }
    }
  }
}
```

#### Method 3: HTTP Server
```bash
# Add HTTP MCP server
claude mcp add --transport http "api-gateway" "https://api.example.com/mcp"

# With authentication
claude mcp add --transport http "api-gateway" "https://api.example.com/mcp" \
  --header "Authorization: Bearer token"
```

### Configuration References
- Claude Code Integration: https://gofastmcp.com/integrations/claude-code
- Client Documentation: https://gofastmcp.com/clients/client

## Common MCP Patterns

### 1. Database Integration MCP

```python
from fastmcp import FastMCP
import asyncpg

mcp = FastMCP(name="database-mcp")

@mcp.tool
async def query_database(query: str, params: list = None) -> list:
    """Execute a database query."""
    conn = await asyncpg.connect(DATABASE_URL)
    try:
        result = await conn.fetch(query, *(params or []))
        return [dict(row) for row in result]
    finally:
        await conn.close()

@mcp.resource("schema://tables")
async def get_schema() -> dict:
    """Get database schema information."""
    # Return table schemas
    pass
```

### 2. API Gateway MCP

```python
from fastmcp import FastMCP
import httpx

mcp = FastMCP(name="api-gateway")

@mcp.tool
async def call_api(
    endpoint: str,
    method: str = "GET",
    data: dict = None,
    headers: dict = None
) -> dict:
    """Universal API caller."""
    async with httpx.AsyncClient() as client:
        response = await client.request(
            method=method,
            url=f"{BASE_URL}/{endpoint}",
            json=data,
            headers=headers
        )
        return response.json()
```

### 3. File System MCP

```python
from fastmcp import FastMCP
from pathlib import Path

mcp = FastMCP(name="filesystem-mcp")

@mcp.tool
def read_file(path: str) -> str:
    """Read file contents."""
    return Path(path).read_text()

@mcp.tool
def write_file(path: str, content: str) -> bool:
    """Write content to file."""
    Path(path).write_text(content)
    return True

@mcp.resource("dir://project")
def list_files(pattern: str = "*") -> list:
    """List project files."""
    return [str(p) for p in Path(".").glob(pattern)]
```

### 4. AI Agent Coordination MCP

```python
from fastmcp import FastMCP

mcp = FastMCP(name="agent-coordinator")

@mcp.prompt
def agent_task(role: str, task: str, context: str = "") -> str:
    """Create agent task prompt."""
    return f"""
    You are a {role}.
    
    Task: {task}
    
    Context: {context}
    
    Please complete this task following best practices for your role.
    """

@mcp.tool
async def coordinate_agents(tasks: list[dict]) -> list[dict]:
    """Coordinate multiple AI agents."""
    results = []
    for task in tasks:
        # Agent coordination logic
        result = await execute_agent_task(task)
        results.append(result)
    return results
```

## Reference Links

### Core Documentation
- **Getting Started**: https://gofastmcp.com/getting-started/welcome
- **FastMCP Overview**: https://gofastmcp.com/

### Server Components
- **Tools Documentation**: https://gofastmcp.com/servers/tools
- **Resources Documentation**: https://gofastmcp.com/servers/resources
- **Prompts Documentation**: https://gofastmcp.com/servers/prompts

### Integration Guides
- **Claude Code Integration**: https://gofastmcp.com/integrations/claude-code
- **Client Implementation**: https://gofastmcp.com/clients/client

### Advanced Topics
- **Testing MCPs**: Research testing strategies at the documentation
- **Security Best Practices**: Implement proper authentication and validation
- **Performance Optimization**: Use async operations and connection pooling

## Quick Start Checklist

- [ ] Install FastMCP: `pip install fastmcp`
- [ ] Create MCP server file with Tools, Resources, and Prompts
- [ ] Configure environment variables in `.env`
- [ ] Install MCP to Claude Code: `fastmcp install claude-code server.py`
- [ ] Test connection with Claude
- [ ] Implement error handling and logging
- [ ] Document your MCP's capabilities

## Best Practices

1. **Naming Conventions**
   - Use descriptive names for tools and resources
   - Follow Python naming conventions
   - Include clear docstrings

2. **Error Handling**
   - Always validate inputs
   - Provide meaningful error messages
   - Use try-except blocks for external calls

3. **Security**
   - Never hardcode credentials
   - Use environment variables
   - Validate and sanitize all inputs
   - Implement rate limiting for expensive operations

4. **Performance**
   - Use async operations for I/O
   - Implement caching where appropriate
   - Connection pooling for databases
   - Lazy loading for resources

5. **Documentation**
   - Clear docstrings for all tools
   - Document expected parameters
   - Provide usage examples
   - Keep this guide updated

## Troubleshooting

### Common Issues
1. **MCP not appearing in Claude**: Check configuration file syntax
2. **Connection errors**: Verify environment variables and network access
3. **Tool execution failures**: Check parameter types and validation
4. **Resource not found**: Ensure URIs are correctly formatted

### Debug Commands
```bash
# Test MCP server directly
python server.py

# Check Claude configuration
cat ~/.config/claude/claude_desktop_config.json

# Verify environment variables
printenv | grep MCP
```

---

*This guide serves as a comprehensive reference for MCP development and integration. For the latest updates and additional resources, refer to the official documentation links provided above.*