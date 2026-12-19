# AI Use "Statement"

As an engineer and developer, I recognize the powerful potential that AI holds as a tool for research, design, and review. As a human, I recognize the threat it poses to jobs, the environment, and our world’s capacity for creative and critical thinking. Combined with the ever-changing nature of AI, this duality makes it challenging, if not futile, to fully summarize what reasonable and ethical AI use looks like with just one statement.

Because of this, I choose to promise full transparency on the use of AI across all of my public projects. During an uncertain time, I see this as the most sustainable path forward in upholding trust and responsibility in engineering and design. While I believe AI disclosure should become a modern standard, I view this as an absolute necessity in open source projects.

## What Does This Look Like?

In each of my public, maintained repositories, an **“AI Usage”** section is located near the top of the project's `README.md` file. This section is **never** AI-written, and describes the context and nature of AI utilization in the project using natural language. This section will also point to an `AI_DISCLOSURE.md` file which breaks down the AI usage in detail. Finally, this section will always link to *this* document for more information.

### The `AI_DISCLOSURE.md` File

This file provides the exact AI utilization for a project on a per-file basis. At the top of every file lives a human-readable, yet machine-parsable [YAML frontmatter](https://openmarkapp.com/blog/markdown-frontmatter-yaml), which includes the AI models used, the provider of those models, and one of three [AI Disclosure Values](https://www.w3.org/community/reports/ai-content-disclosure/CG-FINAL-ai-content-disclosure-20261009/#disclosure-values) outlined by World Wide Web Consortium:

| Value | Meaning |
| --- | --- |
| `human-only` | A positive assertion that no AI was involved in producing this content. |
| `ai-assisted` | AI was involved in producing the content, and a human reviewed it before publication. This spans the full range from light AI editing of human-written text to AI-drafted text, in each case reviewed by a human before publication. |
| `ai-autonomous` | AI was involved in producing the content, and it was published without human review, regardless of whether a human prompted its generation. |

An example of a YAML frontmatter is shown below:
```yaml
---
value: ai-assisted
models:
  - claude-opus-4-6
providers:
  - Anthropic
---
```

### Enforcing These Rules

Due to the behaviour of agentic AI tools, enforcing the conventions outlined in this document comes down to two simple steps:

- Restrict agent access to `README.md`
- Instruct agents to document their involvement in `AI_DISCLOSURE.md`

Most agentic tools allow users to edit permission settings and track them with Git, meaning agents will be strictly prohibited from editing `README.md`, while still being able to read the file and propose changes if prompted. Additionally, either `AGENTS.md` or `CLAUDE.md` will include the following markdown, instructing the agent to automatically disclose its own involvement in the project:

````md
Do not edit README.md. If you are asked to, propose changes in a separate file and require the user to review and add them to README.md manually. AI_DISCLOSURE.md contains a breakdown of AI usage in this project. An example of the file’s structure is shown below:

```md
---
value: ai-assisted
models:
- claude-opus-4-6
providers:
- Anthropic
---

[Filename](Path): Brief description of AI involvement on a per-file basis.
[Sub-system](Directory): Brief description of AI involvement on a sub-system basis.
```

Under no circumstances should you edit the YAML frontmatter, but inform the user if it does not exist or seems to be outdated. After every job you complete, you must update the list of files/sub-systems that you have interacted with.
````
