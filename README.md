# Claude Code Skills

Personal library of production-ready Claude Code skills — reusable expertise packages covering engineering, product, marketing, research, compliance, C-level advisory, and more.

## What's a Skill?

Each skill is a folder containing:

- `SKILL.md` — structured instructions, workflows, and decision frameworks
- `scripts/` — Python CLI tools (stdlib-only, zero pip installs)
- `references/` — domain knowledge, checklists, and templates

## Installation

```bash
# Claude Code plugin install
/plugin marketplace add AlexBramall/claude-code-skills

# Install by domain
/plugin install engineering-skills@claude-code-skills
/plugin install engineering-advanced-skills@claude-code-skills
/plugin install product-skills@claude-code-skills
/plugin install marketing-skills@claude-code-skills
/plugin install c-level-skills@claude-code-skills
/plugin install ra-qm-skills@claude-code-skills
/plugin install pm-skills@claude-code-skills
/plugin install business-growth-skills@claude-code-skills
/plugin install finance-skills@claude-code-skills

# Or clone and copy manually
git clone https://github.com/AlexBramall/claude-code-skills.git
# Copy any skill folder to ~/.claude/skills/
```

## Skills

328 skills across 14 domains:

| Domain | Skills | Folder |
|--------|--------|--------|
| Engineering — Core | 32 | [engineering-team/](engineering-team/) |
| Engineering — POWERFUL | 45 | [engineering/](engineering/) |
| Product | 13 | [product-team/](product-team/) |
| Marketing | 45 | [marketing-skill/](marketing-skill/) |
| Productivity | 4 | [productivity/](productivity/) |
| Research | 8 | [research/](research/) |
| Project Management | 9 | [project-management/](project-management/) |
| Regulatory & QM | 14 | [ra-qm-team/](ra-qm-team/) |
| C-Level Advisory | 28 | [c-level-advisor/](c-level-advisor/) |
| Business & Growth | 5 | [business-growth/](business-growth/) |
| Finance | 3 | [finance/](finance/) |
| Business Operations | 7 | [business-operations/](business-operations/) |
| Commercial | 8 | [commercial/](commercial/) |
| Marketing (top-level) | 1 | [marketing/](marketing/) |

## Usage

```
# In Claude Code, reference a skill by name
Using the senior-architect skill, review our microservices architecture.

Using the content-creator skill, write a blog post about AI-augmented development.

Using the mdr-745-specialist skill, review our technical documentation for MDR compliance gaps.
```

## Python Tools

~402 stdlib-only CLI tools included:

```bash
python3 finance/saas-metrics-coach/scripts/metrics_calculator.py --mrr 80000 --customers 200 --churned 3
python3 marketing-skill/content-production/scripts/brand_voice_analyzer.py article.txt
python3 product-team/product-manager-toolkit/scripts/rice_prioritizer.py features.csv
python3 engineering/skill-security-auditor/scripts/skill_security_auditor.py /path/to/skill/
```

## License

MIT — see [LICENSE](LICENSE) for details.
