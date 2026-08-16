# AI Market Signal Brief Workflow

A no-code market intelligence workflow that turns public sources into structured executive briefs about AI adoption in Customer Success, Support Operations, Fintech, CRM automation, and business workflows.

This project was built for FL-04 - Ship an Automation Workflow v2.

## Goal

Single prompts can summarize one article. This workflow chains multiple steps together to produce a repeatable market intelligence brief from real inputs.

The workflow helps identify:

- market trends;
- customer support and success use cases;
- AI adoption signals;
- risks and failure points;
- business opportunities;
- recommended next actions.

## Workflow Type

Research and writing pipeline.

## Tools

This workflow can run with no-code AI tools such as:

- ChatGPT
- Claude Project
- NotebookLM
- Custom GPT
- n8n, optional for automation

The current implementation is documented as a no-code prompt workflow that can be executed manually in ChatGPT, Claude, or a structured AI workspace.

## Workflow Steps

```mermaid
flowchart TD
    A["5 public sources"] --> B["1. Gather inputs"]
    B --> C["2. Extract market signals"]
    C --> D["3. Classify opportunities and risks"]
    D --> E["4. Draft executive brief"]
    E --> F["5. Review and format"]
    F --> G["Final market brief"]