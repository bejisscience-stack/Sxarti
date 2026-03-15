## WHAT — Tech Stack
- React 19, Vite 6.4, Tailwind CSS 3.4
- Express 5.1 (server), Supabase (PostgreSQL 17)
- AI APIs: Claude (claude-sonnet-4-6), Nano Banana, Kling AI, Gemini, ElevenLabs
- Deploy: Render.com
- Key dirs: `src/components/`, `src/hooks/`, `src/lib/`, `server/`, `supabase/`

## WHY — Project Purpose
YouTube Shorts automation — AI-driven video pipeline from chat to finished clips. Orchestrates multiple AI services to generate scripts, images, audio, and video from natural language prompts.

## HOW — Workflows

### Commands
- Dev: `npm run dev`
- Build: `npm run build`
- Serve: `npm run serve`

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
- See `supabase/migrations/` for database schema history
- See `server/` for Express proxy and download endpoints
- See `src/lib/` for all external API integrations (Claude, Kling, ElevenLabs, Gemini, Nano Banana)
