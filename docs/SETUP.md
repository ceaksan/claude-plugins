# Django React Railway Stack Plugin - Complete Setup Guide

## 📋 Prerequisites

### Required Software

```bash
# Check versions
python --version  # >= 3.10
node --version    # >= 18.0.0
git --version     # Any recent version
```

### Required Tools

```bash
# Railway CLI
npm install -g @railway/cli
railway --version

# ruff formatter
pip3 install ruff
ruff --version

# (Optional) PostgreSQL client
brew install postgresql  # macOS
# or
sudo apt install postgresql-client  # Linux
```

---

## 🚀 Installation

### Step 1: Install Plugin

```bash
# From GitHub (when published)
/plugin install ceaksan/django-react-railway-stack

# From local directory (for development)
/plugin install ~/path/to/django-react-railway-stack-plugin
```

### Step 2: Verify Installation

```bash
# Check installed components
/plugin list

# Should show:
# ✓ django-react-railway-stack (1.0.0)
#   - 4 skills
#   - 3 hooks
#   - 5 commands
```

---

## 🔧 Configuration

### 1. Railway Setup

```bash
# Login to Railway
railway login

# Link to your project
cd ~/your-project
railway link

# Verify connection
railway whoami
railway status
```

### 2. PostgreSQL MCP Setup

#### Option A: Using Railway PostgreSQL

```bash
# Get DATABASE_URL from Railway
railway variables | grep DATABASE_URL

# Copy the connection string (looks like):
# postgresql://postgres:password@hostname:port/railway

# Add to shell config
echo 'export DATABASE_URL="postgresql://..."' >> ~/.zshrc
source ~/.zshrc

# Verify
echo $DATABASE_URL | head -c 30
```

#### Option B: Using Local PostgreSQL

```bash
# Start local PostgreSQL
brew services start postgresql  # macOS

# Create database
createdb your_db_name

# Set DATABASE_URL
export DATABASE_URL="postgresql://localhost/your_db_name"
echo 'export DATABASE_URL="postgresql://localhost/your_db_name"' >> ~/.zshrc
```

#### Option C: Read-Only User (Recommended for Production)

```bash
# SSH into Railway
railway ssh

# Create read-only user
psql $DATABASE_URL
CREATE USER claude_readonly WITH PASSWORD 'secure_password';
GRANT CONNECT ON DATABASE railway TO claude_readonly;
GRANT USAGE ON SCHEMA public TO claude_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO claude_readonly;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO claude_readonly;
\q

exit

# Use read-only connection string
export DATABASE_URL="postgresql://claude_readonly:secure_password@host:port/railway"
```

### 3. Enable MCP Servers

After setting DATABASE_URL and restarting Claude Code:

```bash
# List MCP servers
claude mcp list

# Should show:
# ✓ postgres - Connected
# ✓ railway - Connected

# Test PostgreSQL MCP
"Show me the database schema for users table"

# Test Railway MCP
"Show deployment logs from last hour"
```

---

## 🧪 Testing

### Test 1: Skills Auto-Trigger

```bash
# Django/Railway skill
"How do I run migrations on Railway?"
# Expected: Detailed SSH commands and workflow

# React patterns skill
"How should I structure a large component?"
# Expected: Feature Slices architecture recommendation

# Coding standards skill
"Can I use emojis in JSX?"
# Expected: No, use Lucide icons instead
```

### Test 2: Auto-Format Hook

```bash
# Create a poorly formatted file
cat > test.py << 'EOF'
def  badly_formatted(  x,y,z  ):
    return   x+y+z
EOF

# Edit the file
# Expected: File auto-formats to PEP 8 standard

# Verify
cat test.py
# Expected:
# def badly_formatted(x, y, z):
#     return x + y + z
```

### Test 3: Production Safety Hook

```bash
# Try dangerous command
railway run python manage.py migrate

# Expected: 🚫 BLOCKED message
# Suggested: Use railway ssh /opt/venv/bin/python manage.py migrate
```

### Test 4: Slash Commands

```bash
# Test migration command
/migrate --help

# Test code review
/review src/components/Button.jsx

# Test fix protocol
/fix src/utils/helpers.js Function not working
```

---

## 📊 Verification Checklist

Use this checklist to verify complete setup:

### Plugin Components
- [ ] Plugin installed (`/plugin list` shows django-react-railway-stack)
- [ ] 4 skills loaded (coding-standards, django-ops, react-patterns, db-schema-design)
- [ ] 3 hooks active (auto-format, production-safety, quality-gate)
- [ ] 5 slash commands available (/migrate, /fix, /refactor, /review, /roadmap-update)

### External Tools
- [ ] ruff installed (`which ruff` shows path)
- [ ] Railway CLI installed (`railway --version` shows version)
- [ ] Railway authenticated (`railway whoami` shows user)
- [ ] Railway project linked (`railway status` shows project)

### MCP Servers
- [ ] DATABASE_URL environment variable set (`echo $DATABASE_URL` shows connection string)
- [ ] PostgreSQL MCP connected (`claude mcp list` shows ✓ postgres)
- [ ] Railway MCP connected (`claude mcp list` shows ✓ railway)
- [ ] PostgreSQL queries work ("Show tables in database")
- [ ] Railway commands work ("Show environment variables")

### Skills Testing
- [ ] django-ops skill triggers on Railway questions
- [ ] react-patterns skill triggers on React questions
- [ ] coding-standards skill enforces P0 rules
- [ ] db-schema-design skill provides optimization advice

### Hooks Testing
- [ ] Python files auto-format with ruff on save
- [ ] JavaScript files auto-format with eslint on save
- [ ] Dangerous commands blocked (railway run migrate)
- [ ] Quality gate checks P0 rules on file edits

### Slash Commands Testing
- [ ] /migrate works (try `/migrate --help`)
- [ ] /fix works (try `/fix test.js Test issue`)
- [ ] /refactor works (try `/refactor --help`)
- [ ] /review works (try `/review test.js`)
- [ ] /roadmap-update works (try `/roadmap-update --help`)

---

## 🐛 Troubleshooting

### Plugin Not Loading

```bash
# Check plugin directory structure
/plugin validate ~/path/to/django-react-railway-stack-plugin

# Re-install
/plugin uninstall django-react-railway-stack
/plugin install ~/path/to/django-react-railway-stack-plugin
```

### Skills Not Triggering

```bash
# Check skills are loaded
/context

# Should show django-react-railway-stack skills in output
# If not, restart Claude Code
```

### Hooks Not Running

```bash
# Check ruff is installed globally
which ruff
pip3 install ruff

# Check hook configuration
cat ~/.claude/settings.json | grep -A 10 hooks

# Restart Claude Code after installing ruff
```

### MCP Connection Failed

**PostgreSQL MCP:**
```bash
# Check DATABASE_URL is set
echo $DATABASE_URL

# If empty, add to ~/.zshrc and restart terminal
export DATABASE_URL="postgresql://..."
source ~/.zshrc

# Restart Claude Code
```

**Railway MCP:**
```bash
# Check Railway authentication
railway whoami

# If not authenticated
railway login

# Link to project
railway link

# Restart Claude Code
```

### Slash Commands Not Found

```bash
# Check commands directory
ls -la ~/.claude/plugins/django-react-railway-stack/commands/

# Should show: fix.md, migrate.md, refactor.md, review.md, roadmap-update.md

# Re-install plugin if missing
/plugin install ceaksan/django-react-railway-stack --force
```

---

## 🔄 Updating

### Update Plugin

```bash
# Check for updates
/plugin update

# Update specific plugin
/plugin update django-react-railway-stack

# Force reinstall
/plugin install ceaksan/django-react-railway-stack --force
```

### Update Dependencies

```bash
# Update ruff
pip3 install --upgrade ruff

# Update Railway CLI
npm update -g @railway/cli

# Update MCP servers (automatic on restart)
```

---

## 🎯 Next Steps

After successful setup:

1. **Read Documentation:**
   - [README.md](../README.md) - Plugin overview
   - [MCP_SETUP.md](MCP_SETUP.md) - MCP server details
   - Individual skill files in `skills/*/SKILL.md`

2. **Configure for Your Stack:**
   - Update Django settings if needed
   - Configure React/Vite setup
   - Adjust Tailwind config
   - Set up Zustand stores

3. **Start Development:**
   - Skills will auto-trigger as you work
   - Hooks will enforce quality on every save
   - Use slash commands for workflows
   - Query database with PostgreSQL MCP
   - Manage Railway with Railway MCP

4. **Join Community:**
   - Star the repo: https://github.com/ceaksan/django-react-railway-stack-plugin
   - Report issues: https://github.com/ceaksan/django-react-railway-stack-plugin/issues
   - Contribute: Fork and submit PRs

---

## 💡 Pro Tips

1. **Use `/context` to see active skills**
2. **Press Ctrl+R to view full tool outputs**
3. **Use `@mention` to reference files in prompts**
4. **Create custom slash commands in `commands/` directory**
5. **Add project-specific skills in `.claude/skills/`**
6. **Combine MCP servers: "Check Sentry errors and show related database records"**
7. **Use `/review` before every commit**
8. **Run `/roadmap-update 7` after significant progress**

---

## 📞 Support

- **Issues:** https://github.com/ceaksan/django-react-railway-stack-plugin/issues
- **Discussions:** https://github.com/ceaksan/django-react-railway-stack-plugin/discussions
- **Claude Code Docs:** https://code.claude.com/docs
- **Email:** your-email@example.com

---

Setup complete! 🎉 Start coding and let the stack assist you!
