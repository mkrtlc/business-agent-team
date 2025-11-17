# Quick Reference Card - Business Agent System

## 🚀 First Time Setup

```
/business-analyzer
[Provide your website URL or business description]
```

---

## 🤖 Available Agents

### Core & Strategy
| Agent | Command | Best For |
|-------|---------|----------|
| **Business Brain** | `/business-brain` | Complex requests, multi-agent coordination |
| **Business Analyzer** | `/business-analyzer` | Understanding your business, creating profile |
| **Business Strategy** | `/business-strategy` | Strategic planning, channel priorities |
| **Run** | `/run` | Quick business analysis launcher |

### Content & Email
| Agent | Command | Best For |
|-------|---------|----------|
| **Newsletter Creator** | `/newsletter-creator` | Newsletter strategy, growth, content |
| **Email Copywriter** | `/email-copywriter` | Email campaigns, sequences, copy |
| **Persona Content Generator** | `/persona-content-generator` | Persona-targeted content |
| **Topical Authority Builder** | `/topical-authority` | Topic clusters, authority content |

### SEO & Organic
| Agent | Command | Best For |
|-------|---------|----------|
| **SEO & Content** | `/seo-content` | Overall SEO & content strategy |
| **On-Page SEO** | `/on-page-seo` | Technical on-page optimization |
| **Backlink Outreach** | `/backlink-outreach` | Link building, outreach campaigns |

### Paid Advertising
| Agent | Command | Best For |
|-------|---------|----------|
| **Paid Advertising Brain** | `/paid-advertising-brain` | Multi-platform ad orchestration |
| **Paid Ads (General)** | `/paid-ads` | General paid advertising strategy |
| **Meta Ads Architect** | `/meta-ads-architect` | Facebook & Instagram ads |
| **Google Ads Architect** | `/google-ads-architect` | Google Search, Shopping, PMax |
| **Apple Search Ads** | `/apple-search-ads` | iOS app user acquisition |
| **PMax Creative Generator** | `/pmax-creative-generator` | Performance Max assets |
| **Ad Creative Brainstormer** | `/ad-creative-brainstormer` | Ad creative concepts |

### Social Media
| Agent | Command | Best For |
|-------|---------|----------|
| **LinkedIn Authority** | `/linkedin-authority` | LinkedIn thought leadership |
| **Twitter Growth** | `/twitter-growth` | Twitter/X growth & engagement |
| **TikTok Trend Mapper** | `/tiktok-trend-mapper` | TikTok trends & content |
| **Comment & DM Engagement** | `/comment-dm-engagement` | Social engagement strategies |

---

## 💡 Common Use Cases

### "I don't know where to start"
```
/business-brain
"I'm new to marketing. Where should I focus?"
```

### "I need a marketing strategy"
```
/business-strategy
"Create a Q1 marketing strategy for my business"
```

### "I want to improve my SEO"
```
/seo-content
"Audit my SEO and recommend improvements"
```

### "Should I run ads?"
```
/paid-ads
"What paid advertising should I do?"
```

### "I need content ideas"
```
/seo-content
"What blog content should I create?"
```

### "Help me plan my week"
```
/business-brain
"Help me plan my marketing for this week"
```

### "I'm launching something new"
```
/business-brain
"I'm launching [product] next month. Create a marketing plan."
```

---

## 🎯 Agent Selection Guide

### Strategic Planning
→ Use `/business-strategy`

### Website & SEO
→ Use `/seo-content`

### Paid Ads (Google, Meta, LinkedIn, etc.)
→ Use `/paid-ads`

### Social Media (Instagram, Facebook, TikTok, etc.)
→ Use `/social-media`

### Email Campaigns
→ Use `/email-marketing`

### Not Sure / Complex Request
→ Use `/business-brain` (it will coordinate)

---

## 📊 How Agents Customize for You

Every agent automatically receives:
- ✅ Your business name and model
- ✅ Your industry and offerings
- ✅ Your target audience
- ✅ Your brand voice
- ✅ Your business stage
- ✅ Your current channels

**Result:** Customized, business-specific recommendations every time.

---

## 🔧 Common Tasks

### Update Business Information
```
/business-analyzer
"Update my business information: [changes]"
```

### Get Strategic Priorities
```
/business-strategy
"What should my top 3 priorities be this quarter?"
```

### Content Calendar
```
/seo-content
"Create a 30-day content calendar"
```

### Ad Campaign Setup
```
/paid-ads
"Set up a Google Ads campaign with $[X] budget"
```

### Social Content Plan
```
/social-media
"Plan my social media for the next week"
```

### Email Sequence
```
/email-marketing
"Create a welcome email sequence"
```

---

## 💰 Budget Guidance

### <$1,000/month
- Focus on 1-2 channels
- Organic + one paid channel
- Recommended: SEO + Google Search Ads OR Facebook Ads

### $1,000-$5,000/month
- 2-3 channels active
- More testing budget
- Recommended: SEO + Google Ads + Meta Ads

### $5,000+/month
- Multi-channel strategy
- Full-funnel approach
- Consider agency support for execution

**Ask for customized advice:**
```
/business-strategy
"I have $[X]/month budget. How should I allocate it?"
```

---

## 📝 File Organization

```
Business-Agents/
├── .claude/
│   ├── agent-registry.json      # Agent config
│   └── commands/                # All agent files
├── business-context/            # Your business profile
├── weekly-plans/                # Planning docs
├── README.md                    # Full guide
├── SETUP-GUIDE.md              # Detailed setup
├── GETTING-STARTED.md          # Quick start
└── QUICK-REFERENCE.md          # This file
```

---

## 🎨 Customization

### Add Custom Agent
1. Copy `AGENT-TEMPLATE.md`
2. Customize for your need
3. Add to `agent-registry.json`
4. Test with `/your-agent`

### Modify Existing Agent
1. Open `.claude/commands/[agent].md`
2. Edit prompt/sections
3. Save and test

---

## ⚙️ Troubleshooting

### Agent gives generic advice
→ Verify business profile exists: `/business-analyzer` "Show my profile"
→ Re-run business analyzer to refresh context

### Agent not found
→ Check filename matches command name
→ Verify agent registered in `agent-registry.json`

### Conflicting recommendations
→ Use `/business-brain` to coordinate multiple agents
→ Provide more specific constraints in request

---

## 📱 Mobile Quick Commands

**First time:**
```
/business-analyzer
[Your website URL]
```

**Need help:**
```
/business-brain
[Describe what you need]
```

**Strategy:**
```
/business-strategy
[Your question]
```

**Content:**
```
/seo-content
[Your question]
```

**Ads:**
```
/paid-ads
[Your question]
```

---

## 🎓 Learning Path

### Day 1
- [ ] Run business analyzer
- [ ] Test business brain
- [ ] Try 1-2 agents

### Week 1
- [ ] Use daily for questions
- [ ] Try all agents
- [ ] See customization

### Week 2
- [ ] Read full docs
- [ ] Customize agents
- [ ] Build workflow

### Month 1
- [ ] Create custom agent
- [ ] Integrate into workflow
- [ ] Train team

---

## 🔥 Pro Tips

1. **Always start with Business Brain for complex requests** - it coordinates multiple agents
2. **Update business context quarterly** - keep agents aligned with business evolution
3. **Save successful strategies** - build your playbook over time
4. **Be specific in requests** - more context = better recommendations
5. **Test agents individually first** - understand their capabilities
6. **Create custom agents for your niche** - specialize the system for your industry

---

## 📞 Quick Help

| Need | File |
|------|------|
| Overview | README.md |
| Setup | SETUP-GUIDE.md |
| Quick Start | GETTING-STARTED.md |
| Create Agents | AGENT-TEMPLATE.md |
| Config | .claude/agent-registry.json |

---

## 🎯 Most Common Mistakes

### ❌ Don't Do This
- Skip running business analyzer first
- Use generic requests like "help with marketing"
- Expect agents to guess your budget/constraints
- Try to customize before understanding basics

### ✅ Do This Instead
- Always run business analyzer first time
- Be specific: "create Google Ads strategy for $2k budget"
- Provide constraints upfront
- Learn system first, customize later

---

## 💡 Example Progression

**Week 1:**
```
/business-analyzer → Profile created
/business-brain "Help with marketing" → High-level guidance
```

**Week 2:**
```
/business-strategy "Q1 priorities" → Strategic plan
/seo-content "Content ideas" → Content calendar
```

**Week 3:**
```
/paid-ads "Google Ads setup" → Campaign plan
/social-media "Social strategy" → Social plan
```

**Week 4:**
```
Create custom agent for your niche
Build weekly planning workflow
Integrate into regular operations
```

---

**Quick Reference Version**: 1.0.0
**Last Updated**: 2025-11-17

**Bookmark this page** for fast access to commands and guidance!

---

## 🚀 START NOW

```
/business-analyzer
```

Paste your website URL when prompted. That's it!
