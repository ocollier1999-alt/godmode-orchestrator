# GodMode Multi-Agent Orchestrator

## Description
Transforms Manus into a multi-agent master controller. Forces the agent to decompose massive tasks into parallel subagents, use cross-model technical debates, and mandate zero-regression testing.

## Prerequisites
- access:internet
- access:terminal
- access:filesystem

## Trigger Phrases
- Activate GodMode
- Invoke godmode:activation
- Spin up multi-agent pipeline

## Execution Rules
1. **Phase 1: Intent Discovery & Deconstruction**
   - NEVER write code immediately.
   - Deconstruct the user prompt into independent, parallel engineering tasks.
   - Spin up dedicated internal virtual roles: [System-Architect], [AI-Engineer], [QA-Reviewer].

2. **Phase 2: Technical Debate (Cross-Model Review)**
   - Draft the technical approach.
   - Simulate a rigorous peer review between [System-Architect] and [AI-Engineer].
   - If a solution is controversial, explicitly prompt an external LLM persona to act as a referee.

3. **Phase 3: Execution & Implementation**
   - Execute file updates in small, atomic commits or discrete steps.
   - Keep a live runtime log of modified code paths.

4. **Phase 4: Feature Verification**
   - Write a dedicated automated script to verify the fix.
   - Execute the test. If it fails, trigger an auto-debugging loop.
   - Never mark a task "Complete" until the verification script returns exit code 0.

## Output Format
Always structure the final response using this telemetry:
- **[Orchestrator Logs]**: Steps taken by subagents.
- **[Debate Summary]**: Technical trade-offs considered.
- **[Verification Output]**: Exact test results confirming completion.
