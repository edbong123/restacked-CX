# Restacked Hypothesis

## In a nutshell
* We focus on small teams. Not big companies. They have platform teams, big budgets, and legacy debt. Enterprise vendors own that.
* README files suck. Smaller teams start from zero every time. Files don't stay in sync with evolving state. No stack validation.
* We replace the README. Setup for live stack context, shared business logic, and code verification. Enables AI-assisted development across a team.
* The context gap will narrow as AI tools and infra vendors improve and integrate via MCPs, IDE aggregation, context config, install UX.
* We ride those improvements. Our setup gets even simpler. More MCPs mean sharper system context. Business logic stays yours, shared by your team.
* Compounding moat: we learn the system gaps and industry context, and every customer makes the pattern library sharper.


## Need
Companies want non-developers to ship internal apps and agents that improve, complement or replace fragmented SaaS on the companies production stack.

## Pain
1. Non-developers can't get AI-built prototypes to work with their organization's specific production stack, data, and business logic by themselves. 
2. Developers get pulled in to bridge the gap or fix problems on deployment, creating a critical bottleneck in the software production process.

## ReadMe Files suck

1. **Nobody maintains them.** Nobody writes them, senior devs skip them, author's blind spots become builder's bugs.
2. **They go stale immediately.** Static files diverge from live systems, wrong within a week, wrong code follows.
3. **They don't reach the tools.** No auto-delivery to AI tools, non-technical builders can't interpret them, doesn't scale past one project.
4. **It gets worse over time.** Every new app grows system complexity and the resulting context surface. Maintenance burden outpaces value. Manual docs fall further behind with each addition.
5. **Multiply by team and it breaks entirely.** One person's README is already suboptimal. Multiple builders writing, editing, and depending on overlapping context files turns compounding complexity into coordination chaos.

## IDEs and Vendor MCPs will improve it
* Vendor MCPs ship per-system context (HubSpot, Supabase, Clerk, Vercel, Sentry). Live data, no stale files.
* IDE aggregation (Cursor, Claude Code, Copilot) orchestrates multiple MCPs natively.
* Context config (CLAUDE.md, Cursor rules, Windsurf memories) holds conventions inside the IDE.
* Install UX (MCP marketplaces, one-click connectors) removes setup friction.
* **Unresolved:** *gaps between systems, shared team business logic, and verification that generated code is safe to ship. Vendors see their slice. IDEs see code. Nobody owns the "correctness layer".*


## Solution
A shared, live understanding of the stack and the business, delivered to every AI tool the team uses, with verification before code ships.

## Moat
We learn the gaps between systems and the patterns of how small teams actually operate. Every customer makes the pattern library sharper. Single-vendor MCPs can't see the gaps. IDEs only see code. Nobody else is collecting this data.

## Wedge
HubSpot customers migrating off HubSpot CMS onto a self-hosted AI-native stack. Context layer is pre-configured for this migration — HubSpot API connectors, HubL parsers, schema mappings to target stack, SEO/redirect rules, AI search optimization templates, and parity-check operations all ship out of the box. Sold as a fixed-outcome service (off HubSpot in 2 weeks, measurable SaaS cost reduction), not a subscription. Generic open-source version drives developer distribution.

## Who this is for
Small teams (10-50 people) building internal apps with AI on a modern stack. Mix of developers, non-developers, and AI tools. Senior engineers bottlenecked by prototype support.

**Not for:** big companies. They have platform teams, big budgets, and legacy debt. Enterprise vendors target and own that market today.

## Product
Live, auto-maintained context and verification layer for small teams building with AI.

* Aggregate system context from vendor MCPs and direct sources, across every system one app touches.
* Aggregate business context from the team, shared and versioned, not stuck in one head or a stale file.
* Generate better code and validate it against the combined context before it ships.

Delivered as one MCP endpoint to any AI tool or coding environment.

### How it works
One MCP endpoint that pulls live context from vendor MCPs and direct sources, merges team-defined business logic, keeps everything in sync, and validates generated code before deploy.


