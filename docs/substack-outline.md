# Building a Multi-Step Research Agent with Claude

## Substack Post Outline
**Target length:** 1,800-2,200 words
**Publish timing:** After the agent is shipped and live (around Week 7-8)

---

## Hook (150 words)
- Open with a concrete example: show a query going in and a synthesised report coming out
- State the core claim: most "AI research tools" are single-pass. This one actually reasons about what it finds and goes back for more.

## The Architecture (400 words)
- Three layers: interface, agent (Claude orchestrator), tools
- Walk through the data flow for a single query

## The Agentic Loop (500 words)
- Why single-pass is insufficient
- Show the loop: decompose > search > evaluate > loop or synthesise
- The core code snippet goes here
- The evaluation step: how Claude decides whether results are sufficient

## Conflict Resolution (300 words)
- Lead with an example of conflicting sources
- Confidence-based approach: high = resolve, low = flag

## MCP for Brave Search (250 words)
- Why MCP server instead of a plain function call
- What MCP gives you that tool-use alone does not

## What Did Not Work (300 words)
- Prompt iteration, token costs, search quality, synthesis quality

## What I Would Do Differently (200 words)
- v2 features: full paper reading, streaming, vector store

## Closing (100 words)
- Link to repo and live demo
