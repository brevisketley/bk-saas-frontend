# BK Corp Club — Frontend Design and Animation Agent Guidance

This file supplements, and does not override, AGENT_RULES.md, PROJECT_STATE.md, TASK_QUEUE.md and HANDOFF.md.

## Approved reference skills
- Official GSAP agent skills: https://github.com/greensock/gsap-skills
- Taste Skill: https://github.com/Leonxlnx/taste-skill (design-taste-frontend)
- Three.js reference: https://threejs.org/ (library, not an agent skill)

## Agent setup (development machine)
Review upstream sources and pin versions before installing third-party code. For compatible Claude/Codex/Cursor development environments:

```bash
npx skills add https://github.com/greensock/gsap-skills
npx skills add https://github.com/Leonxlnx/taste-skill --skill design-taste-frontend
```

Run commands only in an authorized developer environment after reviewing upstream dependencies and permissions. Installing agent instructions does not automatically add runtime dependencies or deploy website changes.

## Implementation standards
1. Inspect existing components, styling, design tokens, routing and accessibility before modifications.
2. Apply Taste principles: consistent typography, spacing, premium black/gold BK Corp branding, authentic content, responsive design and browser screenshot QA.
3. Use GSAP only where motion improves usability; scope animations, clean up on unmount, honor prefers-reduced-motion, and avoid layout thrashing.
4. Use Three.js only for justified 3D scenes, with lazy loading, mobile performance budgets, reduced-motion alternatives and graceful fallbacks.
5. Never remove or break existing chatbots, admin actions, license allocation, ebook attachments, login or navigation while enhancing visuals.
6. Test keyboard navigation, mobile layouts, core business workflows, production builds and browser behavior before marking work complete.
7. Document actual installation status separately from recommendations. Update project handoff and task queue after verified changes.

## Exclusions
FreeClaw is not an animation/design skill. Do not install or execute an unfamiliar Claude proxy or credential-handling utility without security review, provenance verification and explicit configuration scope.
