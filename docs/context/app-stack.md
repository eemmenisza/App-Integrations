# App Stack — PRODION.ai

Owner's preferred tools and how they connect. Source: owner instruction, 2026-12-23 [STATED].

## Roles

| Layer | Tool | Role | Status |
|---|---|---|---|
| Primary app builder | **Lovable.ai** | Builds and hosts the product apps (React + Supabase) | Primary [STATED] |
| Website | **GoDaddy** | Domain, DNS and public marketing website | Website development [STATED] |
| AI | **Claude** | Coding, writing, agents; connects to the tools below via connectors | Preferred AI [STATED] |
| Design | **Figma** | UI design, wireframes, design handoff to Lovable | Preferred [STATED] |
| Meetings / voice | **Plaud** | Records and transcribes meetings and voice notes | Preferred [STATED] |
| Sketching / ideas | **Paper** | Freehand sketches and early concepts | Preferred [STATED] |
| Repository | **GitHub** | Source of truth for all code, context docs and decisions; Lovable projects sync here | Repository [STATED] |
| Claw apps / automation | **GitHub Copilot** | Builds and maintains Claw-type applications (e.g. OpenClaw Command Hub) and automation (GitHub Actions, scripts) | Preferred for Claw + automation [STATED] |

## Flow

```
Plaud (meeting notes, transcripts)
   └─> Claude (summarise into specs, tasks, decisions)
          └─> Figma / Paper (sketch -> UI design)
                 └─> Lovable.ai (build app: React + Supabase)
                        └─> GoDaddy (domain + DNS points to Lovable deploy / website)
                        └─> GitHub (all code + context; Lovable two-way sync)
                               └─> Copilot (Claw apps, Actions, scripts e.g. scripts/sync-axxess.ps1)
```

## How each integration works

- **Plaud -> Claude:** The Plaud connector is connected in Claude [RETRIEVED]. Claude can list recordings and read transcripts and notes, then turn them into specs or tasks.
- **Lovable -> Claude:** The Lovable connector is connected in Claude [RETRIEVED]. Claude can create projects, send build instructions, review diffs and deploy. Credits are spent from the Lovable workspace.
- **Figma -> Lovable:** Paste a Figma frame link or screenshot into a Lovable chat (or send it through Claude) to build that screen [INFERRED].
- **Paper -> Lovable/Figma:** Export a sketch as an image and attach it as a design reference [INFERRED].
- **Lovable <-> GitHub:** Connect each Lovable project to GitHub (Lovable: GitHub > Connect) for two-way sync, so all app code lands in eemmenisza repos [INFERRED — confirm against current Lovable docs].
- **Copilot -> GitHub:** Copilot (in VS Code, or the Copilot coding agent assigned to GitHub issues) works on Claw-type apps and automation in their repos; changes arrive as pull requests for owner review [INFERRED].
- **Claude + Copilot split:** Copilot for Claw apps and automation; Claude for planning, specs, docs, Lovable builds and cross-tool work (Plaud, Notion, Gmail etc.) [INFERRED from owner preference].
- **GoDaddy <- Lovable:** Connect a custom domain to a Lovable project: in Lovable, Settings > Domains, then add the DNS records Lovable gives (A / CNAME) in GoDaddy DNS Management [INFERRED — confirm against current Lovable docs].

## Open items (Owner Decision Queue)

- [ ] Confirm which apps count as "Claw type" (OpenClaw Command Hub only, or others too) and which repos Copilot may work in.
- [ ] Copilot coding agent: enable it on the relevant repos and set branch protection so its PRs need owner approval.

- [ ] Figma connector is not yet connected in Claude — connect it to let Claude read designs directly.
- [ ] Decide: GoDaddy hosts the marketing site (GoDaddy Website Builder) **or** only the domain/DNS, with the site built in Lovable.
- [ ] Confirm which "Paper" app (icon: coloured brush strokes) so export steps can be documented.
- [ ] AI_CONTEXT.md lists model `claude-sonnet-4-6`; confirm whether to update to a current Claude model.
