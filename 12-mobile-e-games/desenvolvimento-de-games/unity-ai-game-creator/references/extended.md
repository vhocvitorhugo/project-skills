# Conteúdo modularizado

7. **6-Week Roadmap** — Foundation → Core Gameplay → Content → Monetization → Polish → Soft Launch

### Example 2: Multiplayer Shooter

**User:** "Make a fast-paced arena shooter for PC with neon visuals"

**Agent delivers:**
1. **Game Brief** — Arena FPS, PC/Steam, stylized neon cyberpunk, 10-min matches, Premium $9.99
2. **Core Loop** — Spawn → Loot → Fight → Eliminate → Score → Respawn
3. **Technical Plan** — Unity 6 + HDRP, Netcode for GameObjects, dedicated servers, 120fps target
4. **AI Asset Kit** — Arena models, weapon models, neon material/shader prompts, electronic music tracks, weapon SFX

### Example 3: 2D Puzzle Mobile

**User:** "Simple puzzle game like Wordle but with colors"

**Agent delivers:**
1. **Game Brief** — Casual puzzle, mobile portrait, flat minimalist, 2-min sessions, F2P with rewarded ads
2. **Scope** — Prototype in 1 week, MVP in 3 weeks
3. **Scene Blueprints** — Main Menu, Game Board, Results Screen, Daily Challenge
4. **AI Asset Kit** — UI sprites, celebration particles, calm ambient music, tap/swipe SFX

## Best Practices

- ✅ **Start with the core loop** — Nail the 30-second cycle before anything else
- ✅ **Profile before optimizing** — Use Unity Profiler to find real bottlenecks
- ✅ **Use ScriptableObjects for data** — Decouple data from logic for flexibility
- ✅ **Generate multiple AI asset variations** — Only within the approved call/cost budget; inspect topology, rig, scale, PBR maps and rights rather than assuming prompt constraints were met
- ✅ **Test on real devices early** — Emulators miss platform-specific issues
- ✅ **Version control from day one** — Git + LFS, commit often
- ❌ **Don't hardcode tool choices** — Always present alternatives to the user
- ❌ **Don't skip the GDD** — Even solo projects benefit from written design
- ❌ **Don't optimize prematurely** — Make it work, make it right, make it fast
- ❌ **Don't ship AI assets without review** — Check licensing terms for each tool

## Limitations

- This skill does not replace environment-specific validation, testing, or expert review.
- AI-generated assets require legal review for commercial usage rights per each tool's Terms of Service.
- Performance budgets are guidelines — always profile on actual target hardware.
- AI tools and their capabilities evolve rapidly — verify current availability and pricing before recommending.
- Stop and ask for clarification if required inputs, permissions, safety boundaries, or success criteria are missing.

## Security & Safety Notes

- This skill does not include shell commands, network fetches, or credential handling.
- All AI tool recommendations are external services; the skill does not execute API calls or store tokens.
- Asset generation prompts are text-only guidance — no automated downloads or file mutations occur.

## Common Pitfalls

- **Problem:** User provides a vague idea like "make a game"
  **Solution:** Ask 2–3 targeted questions (genre, platform, scope) before generating the first draft

- **Problem:** Scope creep — trying to build everything at once
  **Solution:** Use the scope calibration table and feature priority matrix (Must/Should/Could/Won't)

- **Problem:** AI-generated assets don't match the art style
  **Solution:** Always include the GDD's art direction keywords in every asset prompt for consistency

- **Problem:** Performance issues on target platform
  **Solution:** Set platform-specific budgets early and profile against them weekly

## Related Skills

- `@unity-developer` - For deep Unity technical reference without the idea-to-game pipeline
- `@game-development` - For the game development orchestrator that routes to platform-specific skills
- `@unity-ecs-patterns` - For Entity Component System architecture patterns specifically
- `@bevy-ecs-expert` - When building with Bevy/Rust instead of Unity
