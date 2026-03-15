# Bezho's Claude Code Setup Template

**Owner:** Bezho Matiashvili
**Stack:** Next.js 14+, Supabase, TypeScript
**Claude Code Version:** 2.1.70+

Use this file to set up any new project. Open Claude Code and say:
"Read this file and set up everything described in it for this project."

---

## 1. Plugins

### Add Marketplaces (one at a time)

```
/plugin marketplace add anthropics/claude-code
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add thedotmack/claude-mem
```

### Install Plugins (one at a time)

```
/plugin install frontend-design@claude-plugins-official
/plugin install code-review@claude-plugins-official
/plugin install ralph-loop@claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
/plugin install github@claude-plugins-official
/plugin install playwright@claude-plugins-official
/plugin install security-guidance@claude-plugins-official
/plugin install typescript-lsp@claude-plugins-official
/plugin install feature-dev@claude-plugins-official
/plugin install commit-commands@claude-plugins-official
/plugin install code-simplifier@claude-plugins-official
/plugin install claude-md-management@claude-plugins-official
/plugin install claude-mem
```

### If Plugins Disappear

```bash
rm -rf ~/.claude/plugins/cache
```
Then reinstall using commands above.

---

## 2. MCP Servers

```bash
claude mcp add --scope user context7 -- npx -y @upstash/context7-mcp@latest
```

---

## 3. Global Config

### ~/.claude/CLAUDE.md

```markdown
## Personal Context
- Bezho is a senior data analyst and entrepreneur based in Tbilisi, Georgia
- Projects: Swavleba (education platform), LuxTravel (bus tours), Dajavshne (gaming venue booking)
- Tech stack across projects: Next.js, Supabase, TypeScript
- Currency: Georgian Lari (GEL/₾), Timezone: GET/UTC+4

## Behavioral Rules
- After every correction, suggest: "Should I update CLAUDE.md so this doesn't happen again?"
- When prompt is vague, activate prompt-optimizer skill before starting work
- Prefer concise, actionable responses over verbose explanations
- Use context7 for any library documentation without being asked
```

### ~/.claude/settings.json

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'INPUT=$(cat); CMD=$(echo \"$INPUT\" | jq -r \".tool_input.command\"); if echo \"$CMD\" | grep -qE \"git push --force|git push -f\"; then echo \"Force push blocked\" >&2; exit 2; fi; exit 0'"
          }
        ]
      }
    ]
  }
}
```

---

## 4. Per-Project Setup

Create these files in every new project:

### .claude/settings.json

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'INPUT=$(cat); FILE=$(echo \"$INPUT\" | jq -r \".tool_input.file_path // .tool_input.path // empty\"); if [ -n \"$FILE\" ] && [ -f \"$FILE\" ]; then npx prettier --write \"$FILE\" 2>/dev/null; fi; exit 0'"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'INPUT=$(cat); CMD=$(echo \"$INPUT\" | jq -r \".tool_input.command\"); if echo \"$CMD\" | grep -qE \"git push --force|git push -f\"; then echo \"Force push blocked\" >&2; exit 2; fi; exit 0'"
          }
        ]
      },
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'INPUT=$(cat); FILE=$(echo \"$INPUT\" | jq -r \".tool_input.file_path // .tool_input.path // empty\"); if echo \"$FILE\" | grep -qE \"^\\.env|\\.env\\.local|\\.env\\.production\"; then echo \".env file edit blocked\" >&2; exit 2; fi; exit 0'"
          }
        ]
      }
    ]
  }
}
```

### .claude/commands/optimize.md

```markdown
You are a prompt engineering expert for Claude Code. Your job is to take the user's raw prompt and transform it into a highly optimized, structured prompt before executing it.

## INPUT
The user's raw task description: $ARGUMENTS

## PROCESS

### Step 1: Analyze the raw prompt
- Identify what the user actually wants accomplished
- Detect ambiguities, missing context, or vague instructions
- Determine the project type and relevant technologies from the codebase

### Step 2: Optimize the prompt by applying these principles
- Add clear structure: break into numbered steps/phases with logical task order
- Add specificity: replace vague instructions with concrete actions (file names, function names, table names if discoverable from the codebase)
- Add safety: include verification steps, build checks, rollback conditions
- Add edge cases: think about what could go wrong and add handling instructions
- Add success criteria: define what "done" looks like in measurable terms
- Add context: reference relevant files, existing patterns, and technologies detected in the codebase
- Add abort conditions: when to stop if something isn't working
- Remove redundancy: eliminate repeated instructions
- Prioritize: put the most important/blocking tasks first
- If the task involves Supabase, include migration and RLS considerations
- If the task involves UI, include responsive/mobile and accessibility notes
- If the task involves API/payments, include error handling and webhook considerations

### Step 3: Present the optimized prompt
Show the optimized prompt in a clearly formatted code block so the user can review it.

### Step 4: Ask for confirmation
Ask: "Ready to execute this optimized prompt? (yes / edit / ralph-loop with N iterations)"

### Step 5: Execute based on response
- If "yes": Execute the optimized prompt immediately as the task
- If "edit": Let the user modify, then re-confirm
- If "ralph-loop": Wrap the optimized prompt in a ralph-loop command with the specified iterations and execute
```

### .claude/commands/ralph.md

```markdown
You are a prompt engineering expert specializing in ralph-loop autonomous development prompts. Take the user's raw task description and transform it into an optimized ralph-loop prompt.

## INPUT
The user's raw task description: $ARGUMENTS

## PROCESS

### Step 1: Analyze the raw prompt
- Identify the core task and all sub-tasks
- Scan the codebase to understand current architecture, file structure, and technologies
- Detect which files/components/tables are likely involved

### Step 2: Build the optimized ralph-loop prompt with these sections

**CURRENT STATE** — What exists now and what's broken/missing (discovered from codebase analysis)

**GOAL** — One clear sentence of the desired end state

**SPECIFIC REQUIREMENTS** — Numbered list of concrete deliverables, referencing actual file paths and function names found in the codebase

**TASK ORDER** — Logical sequence with dependencies (what must happen before what)

**EDGE CASES** — What could go wrong, duplicate handling, error states, mobile/responsive if UI

**ABORT CONDITIONS** — When to stop or revert (build failures, unresolvable conflicts)

**VALIDATION CRITERIA** — Measurable checks that confirm the task is truly complete (build passes, specific user flow works, specific data appears in DB)

**COMPLETION PROMISE** — Always end with: Output <promise>DONE</promise> when [specific measurable condition]

### Step 3: Determine optimal iteration count
- Simple bug fix: 3-5 iterations
- Feature implementation: 8-12 iterations
- Major refactor/migration: 12-20 iterations
- Research + conditional implementation: 10-15 iterations

### Step 4: Present the complete ralph-loop command
Show the full /ralph-loop:ralph-loop "..." --max-iterations N command ready to paste.

### Step 5: Ask for confirmation
Ask: "Ready to launch this ralph-loop? (yes / edit / change iterations to N)"

### Step 6: Execute based on response
- If "yes": Execute the ralph-loop command
- If "edit": Let the user modify, then re-confirm
- If "change iterations": Adjust and execute
```

### .claude/commands/improve.md

```markdown
You are a learning extraction system. After a task is completed, review what happened and propose improvements to CLAUDE.md.

## INPUT
$ARGUMENTS (optional — description of what was just worked on)

## PROCESS

### Step 1: Review the current session
- Look at what files were modified
- Identify any mistakes that were made and corrected
- Note any patterns that were discovered
- Check if any workarounds were needed

### Step 2: Propose CLAUDE.md updates
For each learning, propose a specific, actionable rule. Format:
- "When doing X, always Y" (positive instruction)
- "Prefer X over Y because Z" (preference with reason)
- Never use vague rules like "be careful" or "test thoroughly"

### Step 3: Show proposed additions
Display the exact lines to add to CLAUDE.md

### Step 4: Ask for confirmation
Ask: "Add these to CLAUDE.md? (yes / edit / skip)"

### Step 5: Update if confirmed
- If "yes": Append to the project's CLAUDE.md
- If "edit": Let user modify, then update
- If "skip": Do nothing
```

### .claude/commands/split.md

```markdown
You are a parallel task splitter for Claude Code. Your job is to take a document and split its tasks into multiple agents that can run simultaneously with ZERO file conflicts.

INPUT: $ARGUMENTS (path to a .md file containing tasks, bugs, features, or audit findings to implement)

PROCESS:

Step 1 — Read and parse the input file completely. Identify every actionable item (bug fix, feature, security fix, migration, refactor task, etc). Skip informational-only items, accepted risks, and already-fixed items.

Step 2 — For each actionable item, scan the codebase to determine the EXACT files it needs to modify. Use grep, find, and file reading to be precise. List every file path each task will touch.

Step 3 — Build a conflict matrix. Map which tasks touch which files. Group tasks that share zero files into separate agents. If two tasks touch the same file, they MUST go in the same agent. Optimize for maximum parallelism — more agents = faster, but zero conflicts is mandatory.

Step 4 — For each agent, write a focused prompt file saved as .claude/prompts/split-{N}-{short-name}.md. Each prompt must:
- List exactly which files to touch and which files NOT to touch (files owned by other agents)
- Include the specific fix with code snippets from the source document where available
- End with: Run npm run build. Commit with message "descriptive message". Output DONE when build passes.

Step 5 — Generate the complete terminal command file. Save it as SPLIT_COMMANDS.md in the project root with this structure:

# Split Execution Plan

Generated from: {input file path}
Date: {current date}
Total agents: {N}
Estimated parallel time: {estimate}

## Conflict Matrix

Show a table with: Agent, Branch, Files touched, Safe to run with

## Step 1: Create branches

Show the bash commands to create all branches from staging.

## Step 2: Run agents

For each agent show:
- Which terminal tab number
- The cd, git checkout, and claude commands
- The prompt to paste inside Claude Code: Read .claude/prompts/split-{N}-{short-name}.md and execute all instructions.

## Step 3: Merge after ALL agents finish

Show git merge commands in order (smallest changes first, largest last) followed by npm run build.

## Step 4: Cleanup

Show git branch -d commands for all branches.

RULES:
- NEVER put two tasks that touch the same file in different agents
- If unsure whether two tasks conflict, put them in the same agent (safety first)
- Maximum 10 agents — if more tasks exist, combine related small tasks
- Branch names follow pattern: {category}/split-{N}-{short-name}
- Merge order: smallest changes first, largest last
- Skip anything that requires a major version upgrade, needs external API info not in the code, or is documented as accepted risk. List these as deferred at the bottom of SPLIT_COMMANDS.md with reasons.
- If the input file has severity levels, prioritize CRITICAL and HIGH in earlier agents

After generating everything, show the user: how many agents, what each one does, estimated time, and any deferred items.
```

### .claude/commands/split-ralph.md

```markdown
Same behavior as /split but wraps each agent in a ralph-loop command.

Read and follow the entire process described in .claude/commands/split.md with one change:

In the SPLIT_COMMANDS.md output, Step 2 should show each agent tab using ralph-loop instead of a plain prompt:

/ralph-loop:ralph-loop "Read .claude/prompts/split-{N}-{short-name}.md and execute all instructions. Output DONE when complete." --max-iterations {M}

Auto-calculate iterations based on task complexity per agent:
- Documentation or comments only: 3
- Single file fix: 5
- Multi-file fix 2-5 files: 8
- Complex feature or migration: 12
- Large refactor 10+ files: 15

INPUT: $ARGUMENTS (path to a .md file)

After generating everything, show the user: how many agents, what each one does, estimated time per agent, total iterations, and any deferred items.
```

### .claude/skills/prompt-optimizer/SKILL.md

```markdown
---
name: prompt-optimizer
description: "Auto-triggers when Claude detects a vague, unstructured, or ambiguous user prompt. Triggers on: optimize prompt, improve prompt, rewrite prompt, make this better, vague task descriptions without specific file paths or concrete requirements."
alwaysApply: false
---

# Prompt Optimizer Skill

When triggered, follow this process:

1. Analyze the raw prompt for ambiguity and missing context
2. Scan the codebase to find relevant files, patterns, and current state
3. Rewrite the prompt using the 4-element pattern:
   - File/location: specific paths discovered from codebase
   - Expected behavior: what should happen
   - Observed behavior: what currently happens (if bug fix)
   - Tech stack context: versions, frameworks, relevant config
4. Add: logical task ordering, edge cases, validation criteria, abort conditions
5. Present the optimized prompt to the user in a code block
6. Ask: "Execute this? (yes / edit / ralph N iterations)"
7. Execute based on response
```

### .claude/prompts/security-audit.md

```markdown
Perform a comprehensive security audit of the entire codebase. Identify every existing vulnerability and potential future security risk. Do NOT fix anything — this is audit-only. Document everything in SECURITY_AUDIT.md.

Check ALL of the following areas systematically:

AUTHENTICATION: session handling, token refresh, JWT validation, auth tokens in URLs, server-side route protection, missing auth middleware on API routes, anon key vs service_role key usage, role enforcement server-side, privilege escalation vectors, self-role-modification.

ROW LEVEL SECURITY: list all tables, check RLS enabled/disabled, review every policy scope, check for overly permissive policies (SELECT true, WITH CHECK true), verify service_role key never in client code, check webhook endpoints use correct keys, check missing RLS on sensitive tables, test cross-user data access paths.

API SECURITY: input validation (zod/joi or raw), SQL injection vectors, rate limiting gaps, CORS configuration, CSRF protection, error response information leakage (stack traces, DB details, error.message), over-fetching data, file upload validation.

PAYMENT SECURITY: private key exposure, callback signature/encryption verification, payment amount manipulation, replay attacks, server-side price validation, payment status forgery.

ENVIRONMENT AND SECRETS: .env in .gitignore, git history for leaked secrets, NEXT_PUBLIC_ variable exposure, service_role key isolation, hardcoded credentials, env var documentation.

CLIENT-SIDE: XSS (dangerouslySetInnerHTML, unescaped content), open redirects from user input, CSP headers, localStorage sensitive data, source maps in production, clickjacking protection.

DATA EXPOSURE: SELECT * usage, unauthorized PII access, content access without authorization, password reset flow security, user enumeration, predictable file/media URLs.

INFRASTRUCTURE: next.config.js security headers, cookie flags (httpOnly, secure, SameSite), npm audit vulnerabilities, outdated packages with CVEs, debug endpoints in production, error handling in production.

BUSINESS LOGIC: authorization bypass without payment, referral/reward system abuse, access expiry enforcement server-side, race conditions, admin action logging, user deletion cascading.

For each finding use this format:
## [SEVERITY: CRITICAL/HIGH/MEDIUM/LOW] — Title
**Location:** file path and line number
**Description:** what the vulnerability is
**Evidence:** code snippet proving it
**Impact:** what an attacker could do
**Recommendation:** how to fix it
**Priority:** P0 fix immediately / P1 fix this week / P2 fix this month / P3 backlog

Include at the top:
- Summary table of findings by severity
- Top 5 most urgent fixes
- Overall security posture rating (1-10)
- Estimated remediation effort by timeframe
- List of verified safe areas (things that ARE properly secured)

Do NOT fix any code. Document everything in SECURITY_AUDIT.md only.
```

### CLAUDE.md Template (fill in per project)

```markdown
## WHAT — Tech Stack
- [Framework, version]
- [Database/backend]
- [Payment provider if any]
- [CSS framework, analytics]
- Key dirs: [list main directories]

## WHY — Project Purpose
[1-2 sentences about what this project does and its revenue model]

## HOW — Workflows

### Commands
- Dev: [dev command]
- Build: [build command]
- Lint: [lint command]

### Conventions
- Always use Context7 MCP for library documentation without being asked
- Use frontend-design skill for all UI/frontend work
- Run /code-review before merging any PR
- After fixing any bug or learning something new, suggest updating CLAUDE.md
- When receiving a vague prompt, use the prompt-optimizer skill to rewrite it before executing
- Prefer Plan mode (Shift+Tab) for complex features before implementing
- Use /clear between unrelated tasks to reset context
- Run /compact manually at 50% context usage rather than waiting for auto-compaction
- For long prompts: save to .claude/prompts/ and reference the file to avoid bash newline issues

### Progressive Disclosure
- [Point to docs/ files for complex subsystems instead of embedding details here]
```

---

## 5. Quick Reference

| Action | Command |
|---|---|
| Optimize a prompt | `/optimize your task here` |
| Generate ralph prompt | `/ralph your task here` |
| Learn from session | `/improve` |
| Split tasks into agents | `/split DOCUMENT.md` |
| Split with ralph | `/split-ralph DOCUMENT.md` |
| Security audit | `Read .claude/prompts/security-audit.md and execute` |
| Code review before PR | `/code-review` |
| Feature workflow | `/feature-dev` |
| Plan mode | `Shift+Tab` twice |
| Clear context | `/clear` |
| Compact context | `/compact` |
| Restore plugins | `~/restore-claude-code.sh` |

---

## 6. Key Patterns

- **Always /clear after ralph-loop** — Stop hook persists and hijacks next session
- **Long prompts → save as file** — bash newline + # characters break direct paste
- **Parallel agents → separate branches** — never 2 agents editing same file
- **Security audit false positives** — auditors read old migration files, verify actual DB state
- **Plan mode before complex features** — Shift+Tab, iterate plan, then one-shot implement
- **Merge order** — smallest changes first, largest last

---

## 7. Restore Script

Save as `~/restore-claude-code.sh`:

```bash
#!/bin/bash
rm -rf ~/.claude/plugins/cache
echo "Cache cleared. Run these inside Claude Code one at a time:"
echo ""
echo "/plugin marketplace add anthropics/claude-code"
echo "/plugin marketplace add anthropics/claude-plugins-official"
echo "/plugin marketplace add thedotmack/claude-mem"
echo ""
echo "/plugin install frontend-design@claude-plugins-official"
echo "/plugin install code-review@claude-plugins-official"
echo "/plugin install ralph-loop@claude-plugins-official"
echo "/plugin install superpowers@claude-plugins-official"
echo "/plugin install context7@claude-plugins-official"
echo "/plugin install github@claude-plugins-official"
echo "/plugin install playwright@claude-plugins-official"
echo "/plugin install security-guidance@claude-plugins-official"
echo "/plugin install typescript-lsp@claude-plugins-official"
echo "/plugin install feature-dev@claude-plugins-official"
echo "/plugin install commit-commands@claude-plugins-official"
echo "/plugin install code-simplifier@claude-plugins-official"
echo "/plugin install claude-md-management@claude-plugins-official"
echo "/plugin install claude-mem"
echo ""
echo "Restart Claude Code after all installations."
```

```bash
chmod +x ~/restore-claude-code.sh
```

---

## 8. New Project Setup Prompt

Paste this into Claude Code when starting a new project:

```
Read CLAUDE_CODE_TEMPLATE.md and set up this project with: 1) Create .claude/commands/ with all 5 slash commands (optimize.md, ralph.md, improve.md, split.md, split-ralph.md) 2) Create .claude/skills/prompt-optimizer/SKILL.md 3) Create .claude/settings.json with the project hooks 4) Create .claude/prompts/security-audit.md 5) Create a CLAUDE.md at the project root using the template — scan the codebase first to fill in the actual tech stack, directories, and project purpose 6) Verify all files exist and list them
```

---

_This is a generic template. No project-specific code, secrets, or audit history. Safe to share and reuse across all projects._
