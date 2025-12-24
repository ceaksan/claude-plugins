# MCP Servers Setup Guide

## Configured MCP Servers

### HTTP-Based (Ready to Use)
- ✓ Hugging Face - ML models, datasets, papers
- ✓ Cloudflare - Workers, R2, D1, KV management
- ✓ Figma - Design to code, screenshots
- ✓ Notion - Documentation search
- ✓ Sentry - Error monitoring, traces
- ⚠️ Stripe - Payment data (needs authentication)

### Stdio-Based (Needs Setup)
- PostgreSQL MCP - Direct database queries
- Railway MCP - Deployment logs, environment management

---

## PostgreSQL MCP Setup

### 1. Get Database URL from Railway

```bash
# Option A: From Railway CLI
railway variables | grep DATABASE_URL

# Option B: From Railway Dashboard
# Go to: Your Project → PostgreSQL → Variables → DATABASE_URL
```

### 2. Add to Shell Profile

Add to `~/.zshrc` (or `~/.bashrc` for bash):

```bash
# Leetty Production Database (Read-Only recommended)
export LEETTY_DATABASE_URL="postgresql://user:password@host:port/database"
```

### 3. Reload Shell

```bash
source ~/.zshrc  # or source ~/.bashrc
```

### 4. Verify

```bash
echo $LEETTY_DATABASE_URL
```

---

## Railway MCP Setup

Railway MCP uses Railway CLI authentication, no additional setup needed!

### 1. Verify Railway CLI is Authenticated

```bash
railway whoami
```

If not logged in:

```bash
railway login
```

### 2. Link to Leetty Project (if needed)

```bash
cd ~/Desktop/leetty
railway link
# Select: ceaksan/leetty
```

---

## Testing MCP Servers

After setup, restart Claude Code and run:

```bash
claude mcp list
```

You should see all 8 servers:
- ✓ 6 HTTP servers
- ✓ postgres (stdio)
- ✓ railway (stdio)

---

## Security Best Practices

### PostgreSQL Connection

**⚠️ IMPORTANT: Use Read-Only User for Safety**

```sql
-- Create read-only user on Railway PostgreSQL
CREATE USER claude_readonly WITH PASSWORD 'secure_password';
GRANT CONNECT ON DATABASE leetty TO claude_readonly;
GRANT USAGE ON SCHEMA public TO claude_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO claude_readonly;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO claude_readonly;
```

Then use this connection string:
```bash
export LEETTY_DATABASE_URL="postgresql://claude_readonly:secure_password@host:port/database"
```

### Why Read-Only?

- ✅ Safe to query production data
- ✅ No accidental DELETE/UPDATE
- ✅ No schema changes
- ❌ Cannot INSERT/UPDATE/DELETE (use Railway SSH for writes)

---

## Usage Examples

### PostgreSQL MCP

```
"Show me the last 10 orders"
"Count users by registration date"
"Find products with null prices"
"Explain the schema of orders table"
```

### Railway MCP

```
"Show deployment logs from last hour"
"List environment variables"
"Check service status"
"Show recent deployments"
```

### Cloudflare + Sentry (already working)

```
"Check Sentry errors from last 24 hours"
"List my Cloudflare Workers"
"Show R2 bucket usage"
```

---

## Troubleshooting

### PostgreSQL MCP Not Connecting

```bash
# Test connection manually
psql "$LEETTY_DATABASE_URL" -c "SELECT 1;"

# Check environment variable is set
echo $LEETTY_DATABASE_URL

# Restart Claude Code
```

### Railway MCP Not Working

```bash
# Re-authenticate
railway logout
railway login

# Link to project
cd ~/Desktop/leetty
railway link

# Verify
railway status
```

### MCP Server Shows "Disconnected"

```bash
# View detailed logs
claude mcp list --debug

# Restart specific server
claude mcp restart postgres
claude mcp restart railway
```

---

## Next Steps

1. ✅ Set `LEETTY_DATABASE_URL` environment variable
2. ✅ Verify Railway CLI authentication
3. ✅ Restart Claude Code
4. ✅ Test with `claude mcp list`
5. ✅ Try example queries

---

## References

- [PostgreSQL MCP Documentation](https://mcp.so/server/postgres/modelcontextprotocol)
- [Railway MCP Documentation](https://docs.railway.com/reference/mcp-server)
- [Railway MCP GitHub](https://github.com/railwayapp/railway-mcp-server)
