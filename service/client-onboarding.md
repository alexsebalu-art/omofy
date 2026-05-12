# Client Onboarding Questionnaire

Send this to the client after they book:

## Basic Info
1. What's your project's main language(s)? (e.g., TypeScript, Python, Go, Rust)
2. What framework(s) are you using? (e.g., React, Next.js, Django, FastAPI)
3. What OS do you develop on? (macOS, Linux, Windows/WSL)
4. Which LLM providers do you have API keys for? (Anthropic, OpenAI, Google, other)
5. Do you already have OpenCode installed? (Y/N)
6. What's the main problem you want the agent team to help with?
   - Code generation
   - Debugging / code review
   - Research / documentation
   - Testing
   - General productivity
   - Other: __________

## Customization
7. Any agents you DEFINITELY want enabled? (sisyphus, oracle, explore, librarian, metis, momus, atlas, multimodal-looker, sisyphus-junior)
8. Any agents you DON'T want?
9. Preferred coding conventions/style guide? (link or describe)
10. Any existing AI workflows/tools you want the agents to integrate with?

## Logistics
11. Preferred time for the 30-min walkthrough call?
12. Email for delivery:
13. How did you hear about this service?

---

## Internal Use: What We Deliver

### Config Package Contents
```
client-name/
├── oh-my-openagent.json      # Main agent configuration
├── opencode.json              # OpenCode plugin entry
├── README.md                  # Usage guide written for this client
├── scripts/
│   ├── install.bat            # Windows install script
│   └── install.sh             # macOS/Linux install script
└── prompts/
    ├── sisyphus-custom.md     # Custom orchestrator prompt additions
    └── oracle-custom.md       # Custom Oracle prompt additions
```

### Delivery Checklist
- [ ] Config loads without errors (`opencode --dry-run`)
- [ ] All specified agents registered and callable
- [ ] Category models configured (visual-engineering, ultrabrain, quick, etc.)
- [ ] Tool permissions set per agent
- [ ] Model fallback chains configured
- [ ] README written and tailored to client's stack
- [ ] Install scripts tested on a clean machine
- [ ] Walkthrough call completed
- [ ] Client confirms everything works
