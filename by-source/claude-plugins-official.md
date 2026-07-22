# claude-plugins-official (69 skills)

| name | description |
|---|---|
| `access` | Manage Discord channel access — approve pairings, edit allowlists, set DM/group policy. Use when the user asks to pair,  |
| `agent-development` | This skill should be used when the user asks to "create an agent", "add an agent", "write a subagent", "agent frontmatte |
| `ai-gateway` | Vercel AI Gateway expert guidance. Use when configuring model routing, provider failover, cost tracking, or managing mul |
| `ai-sdk` | Vercel AI SDK expert guidance. Use when building AI-powered features — chat interfaces, text generation, structured outp |
| `auth` | Authentication integration guidance — Clerk (native Vercel Marketplace), Descope, and Auth0 setup for Next.js applicatio |
| `bootstrap` | Project bootstrapping orchestrator for repos that depend on Vercel-linked resources (databases, auth, and managed integr |
| `build-mcp-app` | This skill should be used when the user wants to build an "MCP app", add "interactive UI" or "widgets" to an MCP server, |
| `build-mcp-server` | This skill should be used when the user asks to "build an MCP server", "create an MCP", "make an MCP integration", "wrap |
| `build-mcpb` | This skill should be used when the user wants to "package an MCP server", "bundle an MCP", "make an MCPB", "ship a local |
| `cardputer-buddy` | Iterate on the Cardputer-Adv MicroPython app bundle (Claude Buddy, Snake, Hello) after the device is already provisioned |
| `chat-sdk` | Vercel Chat SDK expert guidance. Use when building multi-platform chat bots — Slack, Telegram, Microsoft Teams, Discord, |
| `claude-automation-recommender` | Analyze a codebase and recommend Claude Code automations (hooks, subagents, skills, plugins, MCP servers). Use when user |
| `claude-md-improver` | Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix CLAUDE.md |
| `command-development` | This skill should be used when the user asks to "create a slash command", "add a command", "write a custom command", "de |
| `configure` | Set up the Discord channel — save the bot token and review access policy. Use when the user pastes a Discord bot token,  |
| `deployments-cicd` | Vercel deployment and CI/CD expert guidance. Use when deploying, promoting, rolling back, inspecting deployments, buildi |
| `env-vars` | Vercel environment variable expert guidance. Use when working with .env files, vercel env commands, OIDC tokens, or mana |
| `example-command` | An example user-invoked skill that demonstrates frontmatter options and the skills/<name>/SKILL.md layout  |
| `example-skill` | This skill should be used when the user asks to "demonstrate skills", "show skill format", "create a skill template", or |
| `figma-code-connect` | Creates and maintains Figma Code Connect template files that map Figma components to code snippets. Use when the user me |
| `figma-create-new-file` | "**MANDATORY prerequisite** — you MUST invoke this skill BEFORE every `create_new_file` tool call. NEVER call `create_ne |
| `figma-design-to-code` | "Use this skill when implementing a Figma design as code (design → code) — the read-FROM-Figma direction. Triggers: 'imp |
| `figma-generate-design` | "Use this skill alongside figma-use when the task involves translating an application page, view, or multi-section layou |
| `figma-generate-diagram` | "MANDATORY prerequisite — load this skill BEFORE every `generate_diagram` tool call. NEVER call `generate_diagram` direc |
| `figma-generate-library` | "Build or update a professional-grade design system in Figma from a codebase. Use when the user wants to create variable |
| `figma-implement-motion` | Translates Figma motion and animations into production-ready application code. Use when implementing animation/motion fr |
| `figma-swiftui` | "SwiftUI ↔ Figma translation. Use whenever the user mentions Swift, SwiftUI, iOS, iPhone, or iPad — in EITHER direction  |
| `figma-use-figjam` | "This skill helps agents use Figma's use_figma MCP tool in the FigJam context. Can be used alongside figma-use which has |
| `figma-use-motion` | "Motion / animation context for the `use_figma` MCP tool — animating Figma nodes via manual keyframes, animation styles, |
| `figma-use-slides` | "This skill helps agents use Figma's use_figma MCP tool in the Slides context. Can be used alongside figma-use which has |
| `figma-use` | "**MANDATORY prerequisite** — you MUST invoke this skill BEFORE every `use_figma` tool call. NEVER call `use_figma` dire |
| `frontend-design` | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthe |
| `generate-project-plan` | "Generate a FigJam project plan board from a PRD plus codebase context. Interactive flow: research → propose sections →  |
| `hook-development` | This skill should be used when the user asks to "create a hook", "add a PreToolUse/PostToolUse/Stop hook", "validate too |
| `knowledge-update` | Corrects outdated LLM knowledge about the Vercel platform and introduces new products. Injected at session start.  |
| `m5-onboard` | End-to-end onboarding for a freshly-plugged-in M5Stack ESP32 device (Cardputer, Cardputer-Adv, Core, CoreS3, Stick) — de |
| `marketplace` | Vercel Marketplace expert guidance — discovering, installing, and building integrations, auto-provisioned environment va |
| `math-olympiad` |   |
| `mcp-integration` | This skill should be used when the user asks to "add MCP server", "integrate MCP", "configure MCP in plugin", "use .mcp. |
| `microfrontends` | Guide for building, configuring, and deploying microfrontends on Vercel. Use this skill when the user mentions microfron |
| `next-best-practices` | Next.js best practices - file conventions, RSC boundaries, data patterns, async APIs, metadata, error handling, route ha |
| `next-cache-components` | Next.js 16 Cache Components guidance — PPR, use cache directive, cacheLife, cacheTag, updateTag, and migration from unst |
| `next-forge` | next-forge expert guidance — production-grade Turborepo monorepo SaaS starter by Vercel. Use when working in a next-forg |
| `next-upgrade` | Upgrade Next.js to the latest version following official migration guides and codemods. Use when upgrading Next.js versi |
| `nextjs` | Next.js App Router expert guidance. Use when building, debugging, or architecting Next.js applications — routing, Server |
| `playground` | Creates interactive HTML playgrounds — self-contained single-file explorers that let users configure something visually  |
| `plugin-settings` | This skill should be used when the user asks about "plugin settings", "store plugin configuration", "user-configurable p |
| `plugin-structure` | This skill should be used when the user asks to "create a plugin", "scaffold a plugin", "understand plugin structure", " |
| `project-artifact` | Generate and publish a project status artifact — an opinionated, tabbed status page for a project too big for one update |
| `react-best-practices` | React best-practices reviewer for TSX files. Triggers after editing multiple TSX components to run a condensed quality c |
| `receipts` | Generate a personal Claude Code usage & impact report ("receipts") from this machine's local session transcripts — for j |
| `routing-middleware` | Vercel Routing Middleware guidance — request interception before cache, rewrites, redirects, personalization. Works with |
| `runtime-cache` | Vercel Runtime Cache API guidance — ephemeral per-region key-value cache with tag-based invalidation. Shared across Func |
| `session-report` | Generate an explorable HTML report of Claude Code session usage (tokens, cache, subagents, skills, expensive prompts) fr |
| `shadcn` | shadcn/ui expert guidance — CLI, component installation, composition patterns, custom registries, theming, Tailwind CSS  |
| `skill-creator` | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a sk |
| `skill-development` | This skill should be used when the user wants to "create a skill", "add a skill to plugin", "write a new skill", "improv |
| `turbopack` | Turbopack expert guidance. Use when configuring the Next.js bundler, optimizing HMR, debugging build issues, or understa |
| `vercel-agent` | Vercel Agent guidance — AI-powered code review, incident investigation, and SDK installation. Automates PR analysis and  |
| `vercel-cli` | Vercel CLI expert guidance. Use when deploying, managing environment variables, linking projects, viewing logs, querying |
| `vercel-firewall` | Vercel Firewall expert guidance — automatic DDoS mitigation, the Vercel WAF (custom rules, IP blocking, managed rulesets |
| `vercel-functions` | Vercel Functions expert guidance — Serverless Functions, Edge Functions, Fluid Compute, streaming, Cron Jobs, and runtim |
| `vercel-react-best-practices` | React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be used when writing, r |
| `vercel-sandbox` | Vercel Sandbox guidance — ephemeral Firecracker microVMs for running untrusted code safely. Supports AI agents, code gen |
| `vercel-storage` | Vercel storage expert guidance — Blob, Edge Config, and Marketplace storage (Neon Postgres, Upstash Redis). Use when cho |
| `verification` | "Full-story verification — infers what the user is building, then verifies the complete flow end-to-end: browser → API → |
| `video-interaction-mapper` | >  |
| `workflow` | Vercel Workflow DevKit (WDK) expert guidance. Use when building durable workflows, long-running tasks, API routes or age |
| `writing-hookify-rules` | This skill should be used when the user asks to "create a hookify rule", "write a hook rule", "configure hookify", "add  |
