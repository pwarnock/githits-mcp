# GitHits MCP Plugin

Search millions of code examples from open source repositories directly in Claude Code.

## What is GitHits?

GitHits is a code search platform that provides access to millions of real-world code examples. The MCP server integration allows you to search and retrieve code examples without leaving Claude Code.

## Features

- 🔍 **Search by natural language** - Find code examples using plain English queries
- 🌐 **Language filtering** - Search within specific programming languages
- ⚡ **Fast results** - Quickly discover working code patterns
- 📚 **Millions of examples** - Access vast open source code repositories
- 🔒 **Secure** - OAuth 2.1 authentication (no token management needed)

## Prerequisites

1. **GitHits Account** - Create a free account at [app.githits.com](https://app.githits.com)
2. **Claude Code** - This plugin requires Claude Code with MCP support

## Installation

### Step 1: Install Plugin

```bash
/plugin marketplace add pwarnock/pwarnock-cc-plugins
/plugin install githits-mcp@pwarnock-cc-plugins
```

### Step 2: Add MCP Server

Choose one of two authentication methods:

#### Option A: OAuth 2.1 (Recommended)

This method handles authentication automatically without managing tokens:

```bash
claude mcp add --transport http GitHits --scope user https://mcp.githits.com/
```

Claude Code will automatically handle the OAuth authentication flow.

#### Option B: API Token

If your environment doesn't support OAuth, use an API token:

1. Get your API token from [GitHits settings](https://app.githits.com/settings/api)
2. Add the MCP server with token:

```bash
claude mcp add --transport http GitHits --scope user https://mcp.githits.com --header "Authorization: Bearer YOUR_TOKEN_HERE"
```

Replace `YOUR_TOKEN_HERE` with your actual GitHits API token.

### Step 3: Restart Claude Code

After adding the MCP server, restart Claude Code to activate the integration.

## Usage

Once installed, GitHits search is automatically available in your Claude Code sessions.

### Search for Code Examples

Simply ask Claude to find code examples:

```
You: Find examples of how to use React hooks for form validation
Claude: [Uses GitHits search to find relevant code examples]
```

```
You: Show me TypeScript examples of error handling in async functions
Claude: [Searches GitHits and presents working examples]
```

### Search Specific Languages

You can search within specific programming languages:

```
You: Find Python examples of data validation
Claude: [Searches Python-specific code on GitHits]
```

### Common Use Cases

**Learning new patterns:**
```
You: How do other projects handle authentication with JWT?
Claude: [Searches GitHits for JWT authentication examples]
```

**Solving specific problems:**
```
You: Find examples of debouncing input in React
Claude: [Returns working debounce implementations]
```

**Understanding library usage:**
```
You: Show me how to use the Stripe API in Node.js
Claude: [Finds real-world Stripe integration examples]
```

## Available Tools

The GitHits MCP server provides two tools:

### `search`
Search code examples using natural language queries.

**Parameters:**
- `query` (string, required) - Your search query
- `language` (string, optional) - Filter by programming language

**Example:**
```
Query: "React form validation"
Language: "TypeScript"
```

### `search_language`
Find the correct language name for filtering.

**Parameters:**
- `query` (string, required) - Language name or partial name

**Example:**
```
Query: "type"
Returns: TypeScript, Python Type Hints, etc.
```

## Tips for Better Results

1. **Be specific** - "React useState with TypeScript" is better than "React hooks"
2. **Include context** - "error handling in Express.js middleware" works better than "error handling"
3. **Try variations** - If first search doesn't find what you need, rephrase
4. **Filter by language** - Narrow results by specifying the programming language

## Troubleshooting

### MCP Server Not Found

If Claude Code can't find GitHits tools:

1. Verify MCP server is added:
   ```bash
   claude mcp list
   ```

2. Check GitHits appears in the list

3. Restart Claude Code

### Authentication Errors

**OAuth issues:**
- Clear OAuth tokens and re-authenticate
- Check you're signed in to GitHits account

**Token issues:**
- Verify token is correct from [GitHits settings](https://app.githits.com/settings/api)
- Ensure token hasn't expired
- Check for typos in the Authorization header

### No Results Found

- Try broader search terms
- Remove language filter to search all languages
- Check spelling of technical terms
- Try related keywords or synonyms

## Updating

The GitHits MCP server is hosted remotely and updates automatically. No action needed to get the latest features.

## Privacy & Security

- GitHits searches public open source code only
- OAuth authentication keeps your credentials secure
- API tokens should be kept private (never commit to git)
- Search queries are sent to GitHits servers for processing

## Resources

- [GitHits Website](https://app.githits.com)
- [GitHits Documentation](https://app.githits.com/docs)
- [GitHits MCP Setup](https://app.githits.com/docs/mcp/setup.html)
- [Get API Token](https://app.githits.com/settings/api)

## Support

For GitHits-specific issues:
- Visit [GitHits Support](https://app.githits.com/support)
- Check [GitHits Documentation](https://app.githits.com/docs)

For Claude Code integration issues:
- Report at this plugin's [GitHub repository](https://github.com/pwarnock/githits-mcp/issues)

## License

MIT License - See LICENSE file for details.

GitHits service is subject to [GitHits Terms of Service](https://app.githits.com/terms).

## Credits

- **GitHits** - [app.githits.com](https://app.githits.com)
- Plugin packaging by Peter Warnock
