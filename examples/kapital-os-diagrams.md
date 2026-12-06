# Example: Kapital OS Diagram Prompts

Use these with the `diagram-explainer` skill and the Technical Diagram style.

## 1. Chief + Specialists

```
Create a clean technical diagram.

Subject: Kapital OS agent graph

Elements:
- Owner (top)
- Chief / Orchestrator
- Scout, Economist, Compliance, Critic (below Chief)
- Approval gate before external actions

Style: Clean technical diagram, dark background, precise lines, labeled components, minimal decoration.
Flow: top to bottom.
```

## 2. Token-efficient handoff

```
Create a clean technical diagram.

Subject: Token-efficient handoff

Show:
- Specialist produces short result
- Full details written to file
- Only summary + file path passed forward
- Critic receives fresh context + result only

Style: Clean technical diagram, high clarity, labeled arrows.
```

## 3. Three gates

```
Create a clean technical diagram.

Subject: Three gates before external action

Gates:
1. Source Gate
2. Evidence Gate
3. Action Gate (requires owner approval)

Style: Clean technical diagram, sequential flow left to right.
```
