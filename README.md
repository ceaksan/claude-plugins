# Django React Railway Stack Plugin

**Complete Django + React + Railway development stack for Claude Code**

Production-grade skills, hooks, and tools for building full-stack applications with Django, React, PostgreSQL, and Railway deployment.

## 🚀 Features

### Auto-Triggered Skills (4)
- **coding-standards** - P0 rules, component patterns, Tailwind, quality metrics
- **django-ops** - Railway deployment, migrations, production troubleshooting
- **react-patterns** - React 19, Zustand, Tailwind, Feature Slices architecture
- **db-schema-design** - PostgreSQL optimization, Django model best practices

### Quality Hooks (3)
- **Auto-format** - Python (ruff) and JavaScript (eslint) on every file save
- **Production Safety** - Blocks dangerous Railway/database commands
- **Quality Gate** - Enforces P0 rules and line length limits

### Slash Commands (5)
- `/migrate` - Smart migration runner (local/production)
- `/fix` - Bug fix workflow with root cause analysis
- `/refactor` - Zero-regression refactoring protocol
- `/review` - Comprehensive code review with scoring
- `/roadmap-update` - GitHub Project sync from commits

### Recommended MCP Servers
- **PostgreSQL** - Direct database queries and schema inspection
- **Railway** - Deployment logs, environment management

---

## 📦 Installation

### Prerequisites

```bash
# Required
python >= 3.10
node >= 18.0.0
```

### Install Plugin

```bash
# Option 1: From GitHub (when published)
/plugin install dnomia/django-react-railway-stack

# Option 2: From local directory
/plugin install ~/Desktop/django-react-railway-stack-plugin
```

### Post-Installation Setup

1. **Install ruff formatter:**
   ```bash
   pip3 install ruff
   ```

2. **Authenticate Railway:**
   ```bash
   railway login
   ```

3. **Set DATABASE_URL** (for PostgreSQL MCP):
   ```bash
   # Add to ~/.zshrc or ~/.bashrc
   export DATABASE_URL="postgresql://user:pass@host:port/db"
   source ~/.zshrc
   ```

4. **Verify installation:**
   ```bash
   claude mcp list  # Should show postgres and railway
   /help            # Should show new slash commands
   ```

---

## 🎯 Quick Start

### Auto-Triggered Skills

Just work normally! Skills activate automatically:

```bash
# Django/Railway questions trigger django-ops skill
"How do I run migrations on Railway?"
→ Skill provides Railway SSH commands and best practices

# React questions trigger react-patterns skill
"How should I structure this large component?"
→ Skill suggests Feature Slices architecture

# Database questions trigger db-schema-design skill
"Should I add an index on this column?"
→ Skill analyzes query patterns and provides recommendations
```

### Slash Commands

```bash
# Run migrations (detects local vs production)
/migrate production

# Fix a bug with protocol
/fix src/Product.jsx Credit deduction not working

# Refactor with zero-regression guarantee
/refactor useProductManager.js Too complex

# Code review with scoring
/review src/components/ProductCard.jsx

# Update GitHub roadmap
/roadmap-update 7
```

### Quality Hooks

Hooks run automatically on every file edit:

```python
# Before auto-format hook:
def badly_formatted(  x,y,z  ):
    return   x+y+z

# After hook runs automatically:
def badly_formatted(x, y, z):
    return x + y + z
```

---

## 📚 Documentation

### Skills Documentation

**coding-standards** (`skills/coding-standards/SKILL.md`)
- P0 rules (no emojis, no hardcoded text, valid HTML)
- React component patterns
- Tailwind best practices
- Quality metrics

**django-ops** (`skills/django-ops/SKILL.md`)
- Railway SSH vs run commands
- Migration workflows (local/production)
- Virtual environment paths
- Troubleshooting DNS issues

**react-patterns** (`skills/react-patterns/SKILL.md`)
- Feature Slices architecture
- Zustand state management
- Custom hooks patterns
- i18n with useLanguage()

**db-schema-design** (`skills/db-schema-design/SKILL.md`)
- PostgreSQL indexes
- Django model optimization
- Query performance
- Migration strategies

### Hooks Documentation

See `hooks/settings.json` for hook configurations.

**Production Safety Hook:**
- Blocks `railway run python manage.py migrate`
- Blocks database DROP/TRUNCATE commands
- Blocks force push to main/master
- Blocks dangerous rm commands

**Auto-Format Hook:**
- Python: `ruff format` (88 char line limit)
- JavaScript/TypeScript: `npx eslint --fix` (100 char limit)

**Quality Gate Hook:**
- Checks P0 rule violations
- Enforces line length limits
- Validates HTML nesting
- Checks for data-testid attributes

### Slash Commands Documentation

- `/migrate` - See `commands/migrate.md`
- `/fix` - See `commands/fix.md`
- `/refactor` - See `commands/refactor.md`
- `/review` - See `commands/review.md`
- `/roadmap-update` - See `commands/roadmap-update.md`

---

## 🔧 Configuration

### Tech Stack

This plugin is optimized for:

**Backend:**
- Django 5+
- Django REST Framework
- PostgreSQL
- Railway deployment

**Frontend:**
- React 19
- Vite
- Tailwind CSS (darkMode: 'class')
- Zustand (state management)

**Tools:**
- ruff (Python formatting)
- eslint (JavaScript formatting)
- Railway CLI
- PostgreSQL client

### Customization

You can customize the plugin by editing:

1. **Skills** - Add your own rules to `skills/*/SKILL.md`
2. **Hooks** - Modify `hooks/settings.json`
3. **Commands** - Edit `commands/*.md` files

---

## 🎯 Use Cases

### Django Project Setup

```bash
# 1. Install plugin
/plugin install dnomia/django-react-railway-stack

# 2. Link Railway project
railway link

# 3. Set DATABASE_URL
export DATABASE_URL=$(railway variables get DATABASE_URL)

# 4. Start development
"Create a new Django app for user authentication"
# → coding-standards skill ensures P0 rules
# → django-ops skill provides Railway best practices
# → auto-format hook formats code on save
```

### Production Deployment

```bash
# Skills auto-trigger to prevent errors
"I need to run migrations on Railway"
# → django-ops: "Use railway ssh /opt/venv/bin/python manage.py migrate"

# Production safety hook prevents disasters
railway run python manage.py flush
# → 🚫 BLOCKED: Database flush is forbidden in production
```

### Code Quality

```bash
# Before commit, review your changes
/review src/components/ProductCard.jsx

# Fix issues with protocol
/fix src/hooks/useProduct.js Credit not persisting

# Refactor safely
/refactor pages/UserProfile/index.jsx Too many lines
```

---

## 🤝 Contributing

Contributions welcome! This plugin was extracted from the Leetty project.

### Development

```bash
# Clone repository
git clone https://github.com/dnomia/django-react-railway-stack-plugin
cd django-react-railway-stack-plugin

# Make changes to skills, hooks, or commands

# Test locally
/plugin install ~/path/to/django-react-railway-stack-plugin

# Validate
/plugin validate
```

### Adding New Skills

1. Create `skills/your-skill/SKILL.md`
2. Add to `plugin.json` components.skills array
3. Test with relevant prompts

### Adding New Hooks

1. Edit `hooks/settings.json`
2. Add PreToolUse or PostToolUse hook
3. Test with file edits/bash commands

### Adding New Commands

1. Create `commands/your-command.md`
2. Add to `plugin.json` components.commands array
3. Test with `/your-command`

---

## 📝 License

MIT © DNOMIA

---

## 🔗 Links

- **Repository:** https://github.com/dnomia/django-react-railway-stack-plugin
- **Issues:** https://github.com/dnomia/django-react-railway-stack-plugin/issues
- **Leetty Project:** https://github.com/dnomia/leetty
- **Claude Code Docs:** https://code.claude.com/docs

---

## 🎉 Credits

Built with ❤️ by [DNOMIA](https://github.com/dnomia) for the Leetty project.

Extracted from production-tested development workflows used in building a full-stack marketplace application.
