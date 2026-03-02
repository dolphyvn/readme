# 🤖 AI News Discussion Team

A collaborative AI agent team that discusses and analyzes the latest AI-related news from various perspectives of a big tech company.

## 👥 The Team

| Role | Name | Focus |
|------|------|-------|
| **Orchestrator** | System | Coordinates team, generates output |
| **News Scout** | System | Finds latest AI news from internet |
| **CEO** | Alexandra Chen | Strategy, market, business decisions |
| **CTO** | David Park | Technical feasibility, architecture |
| **AI Researcher** | Dr. Sarah Martinez | Research analysis, technical deep dive |
| **Product Manager** | Jordan Liu | User experience, product fit |
| **Security Lead** | Marcus Webb | Security, privacy, threats |
| **Ethics Officer** | Dr. Amara Okafor | Ethics, bias, societal impact |
| **Marketing** | Emma Rodriguez | Brand, messaging, public perception |
| **Investor Relations** | James Chen | Financial impact, investor sentiment |
| **Legal** | Vanessa Thorne | Compliance, regulations, IP |
| **Data Scientist** | Dr. Raj Patel | Evidence, metrics, validation |
| **Engineering Lead** | Kevin O'Brien | Implementation, timelines, resources |
| **DevRel** | Nina Foster | Developer experience, adoption |

## 📁 Repository Structure

```
.
├── README.md              # Latest discussion (updated after each run)
├── .agents/               # Agent definition files
│   ├── orchestrator.md    # Main coordinator
│   ├── news-scout.md      # News finder
│   ├── ceo.md             # CEO perspective
│   └── ...                # Other agents
├── news/                  # News items (JSON)
└── archive/               # Archived discussions
```

## 🚀 Running a Discussion

The orchestrator agent will:
1. **Find News** - Search internet for latest AI news
2. **Spawn Team** - Create discussion team
3. **Collect Perspectives** - Each agent analyzes from their role's perspective
4. **Synthesize** - Generate comprehensive discussion document
5. **Update Repo** - Archive old discussion, update README, commit to git

### Manual Trigger

To start a new discussion, use the Task tool to spawn the orchestrator:

```
Spawn agent: orchestrator
Agent type: general-purpose
```

The orchestrator will automatically:
- Find today's AI news
- Coordinate all team members
- Generate the discussion document
- Update this repository

## 📢 Latest Discussion

*No discussions yet. Run the orchestrator to start!*

---

**Repository:** `/opt/works/personal/github/readme`
**Team Size:** 14 agents
**Last Updated:** 2025-03-01
