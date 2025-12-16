# Me

- Marc Höffl [LinkedIn](https://www.linkedin.com/in/marchoeffl/)
- CTO of numia.xyz (Blockchain Data Company)
- YC Alum

---

**Inspiration**: [Dex - Advanced Context Engineering for Agents](https://www.youtube.com/watch?v=IS_y40zY-hc) by Dexter Horthy ([@dexhorthy](https://x.com/dexhorthy)) [View the slides here](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md). Highly recommend following Dexter. He is currently building [CodeLayer](https://www.humanlayer.dev/), which is a platform for running claude code. I copied the prompts (from humanlayer repo) into .claude/ folder.
They contain all the agents and slash commands.

---

## Core Principle: Context is the Fundamental Challenge

The primary limitation of long-running agents is context window degradation. As Claude's context fills up, performance degrades, think of it as having one beer for every 10% of context used. By 70%, Claude is tipsy.

![Context Engineering](context-resized.png)

**Solution**: Split work into dedicated phases with specific handover artifacts. This allows restarting and iterating on milestones without requiring full conversation history.

---

![3 Phases](3-phases.png)

---

![Image](image.png)
