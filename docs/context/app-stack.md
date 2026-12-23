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

## Flow

```
Plaud (meeting notes, transcripts)
   └─> Claude (summarise into specs, tasks, decisions)
          └─> Figma / Paper (sketch -> UI design)
                 └─> Lovable.ai (build app: React + Supabase)
                        └─> GoDaddy (domain + DNS points to Lovable deploy / website)
GitHub (this repo) = source of truth for context and decisions
```

## How each integration works

- **Plaud -> Claude:** The Plaud connector is connected in Claude [RETRIEVED]. Claude can list recordings and read transcripts and notes, then turn them into specs or tasks.
- **Lovable -> Claude:** The Lovable connector is connected in Claude [RETRIEVED]. Claude can create projects, send build instructions, review diffs and deploy. Credits are spent from the Lovable workspace.
- **Figma -> Lovable:** Paste a Figma frame link or screenshot into a Lovable chat (or send it through Claude) to build that screen [INFERRED].
- **Paper -> Lovable/Figma:** Export a sketch as an image and attach it as a design reference [INFERRED].
- **GoDaddy <- Lovable:** Connect a custom domain to a Lovable project: in Lovable, Settings > Domains, then add the DNS records Lovable gives (A / CNAME) in GoDaddy DNS Management [INFERRED — confirm against current Lovable docs].

## Open items (Owner Decision Queue)

- [ ] Figma connector is not yet connected in Claude — connect it to let Claude read designs directly.
- [ ] Decide: GoDaddy hosts the marketing site (GoDaddy Website Builder) **or** only the domain/DNS, with the site built in Lovable.
- [ ] Confirm which "Paper" app (icon: coloured brush strokes) so export steps can be documented.
- [ ] AI_CONTEXT.md lists model `claude-sonnet-4-6`; confirm whether to update to a current Claude model.
