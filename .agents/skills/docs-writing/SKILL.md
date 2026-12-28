---
name: docs-writing
description: Write, edit, or review Spotlight documentation in content/docs/. Apply Diátaxis to the page’s purpose, use Spotlight terminology, and check instructions and quoted messages against the product.
---

# Writing Spotlight docs

Start with the reader’s question. What do they already know, and what should they be able to do, find, or explain after reading? Use that answer to decide what belongs on the page.

## Choose the right kind of help

Read the MDX frontmatter, introduction, and nearby pages. Use [Diátaxis](https://diataxis.fr/) to interpret the existing `type`. Keep the repository’s type names.

| Page type | Reader’s question | How to answer |
| --- | --- | --- |
| `get-started` · Tutorial | Can you walk me through my first task? | Choose one working path. State what the reader needs, guide them through a real example, and show what they should see at key steps. Finish with a result they can recognize. |
| `how-to` · How-to guide | How do I move a task to another station? | Start with the goal and any permissions or prerequisites. Give the shortest reliable sequence. Explain choices where they arise and show how to verify the result. |
| `reference` · Reference | What does this run state mean? | Use the product’s names and group related entries consistently. Include applicable values, defaults, units, limits, and exceptions. Keep exact messages separate from explanations. |
| `concept` · Explanation | Why does Spotlight replay past tasks? | Explain the problem and how the parts fit together. Use a concrete example to show consequences and trade-offs. Link to the procedure when readers are ready to act. |
| `troubleshooting` · Diagnostic how-to | Why is my run still queued? | Use the visible symptom as the heading. Give a check that distinguishes causes, then the fix for each result. Say who can act and how to confirm recovery. |
| `overview` · Navigation | Where should I start? | Organize links by reader goal. Give enough context to choose a destination. |

Keep short explanations that help readers make a decision safely. If a section answers a separate question, prefer a descriptive link to the relevant page. Flag larger splits, moves, or changes of purpose during a copy review.

## Describe the product as it works today

Read the page as someone encountering Spotlight for the first time. Organize it around the decisions they face today. Keep release history in upgrade guides unless it changes what a reader can see or do now.

1. Trace the same workflow through the overview, tutorial, how-to, explanation, troubleshooting, and reference pages. Search for old labels, defaults, and assumptions as well as current names. Check examples, tables, and error recovery steps.
2. Check who can act, where they start, what Spotlight chooses automatically, what they can override, and who sees the result. Compare fresh setups with existing workspaces. Distinguish a default from a requirement.
3. Rewrite the affected passage as a whole. Put prerequisites before the first action that needs them. Introduce alternatives at the decision point. Remove obsolete steps and repeated caveats. Keep details in the page best suited to explain them and link there from other pages.
4. Preserve supported exceptions, compatibility rules, and migration paths. Explain older behavior through the reader’s present question, such as where to find an existing chat.
5. Follow the links as a reader. Check that the next page starts from the state the previous page produced. Report any conflicting evidence you couldn’t resolve.

For example, a person planning work can choose a named agent. Starting from a station opens a private chat with the team’s oldest agent. Say which choice each entry point offers. Calling both “the team’s agent” hides that distinction.

## Sound like Spotlight

- Write like a teammate who knows the product. Address the reader as “you.” Name the actor when readers need to distinguish their own actions from those of an agent, a workspace admin, or Spotlight.
- Lead with the outcome. Use everyday verbs, natural contractions, and sentence case. Avoid routine apologies, filler, and claims that a task is easy.
- Keep the domain model precise. A **task** is the work. A **line** defines its workflow. A **station** is a step on that line. A **run** is an execution. Say which one starts, stops, or moves. Check the glossary for unfamiliar terms.
- Use “sign in” and “sign out” for account access and “repository” in prose. Match visible labels exactly, including **Inbox** and **Your teams**. Keep product names and identifiers intact.
- Distinguish requirements from options and confirmed outcomes from possibilities. Before a destructive action, explain what readers will lose. If a request may have succeeded, explain how to check before retrying.

## Make the page easy to use

- Give the title and description distinct jobs. Name the subject or goal in the title. Use the description to help readers decide whether the page applies to them.
- Use numbered steps when order matters, bullets for alternatives, and tables for comparable values. Put the expected result beside the step that produces it. State any condition before the instruction it changes.
- Use **bold** for controls and destinations. Use inline code for literal values, paths, flags, and identifiers. Keep commands copyable. Explain placeholders, use safe example values, and distinguish command output from input.
- Link to the specific procedure or reference entry using meaningful link text. Preserve MDX components, frontmatter, navigation order, paths, and anchors during copy edits. Check incoming links before renaming headings.

## Examples from Spotlight

| Page | Before | Suggested wording |
| --- | --- | --- |
| Add a task | Where you add a task decides whether work begins at once. | Where you create a task determines when work starts. |
| Troubleshoot a run | Some of the fixes below need the host's log, others the line's Terraform, so have access to both. | Depending on the problem, you may need access to the host’s logs or the line’s Terraform configuration. |

For a task guide, follow the first example with the decision the reader faces. “Choose **Backlog** to save the task for later. To start a run immediately, choose a work station whose agent has a harness.” Preserve that condition even when shortening the sentence.

## Check the product before changing a claim

Use the version the page documents. Check the rendered UI or the corresponding product source. A change on a development branch may still be awaiting release.

- For UI instructions, trace the control to its English label in Spotlight’s `web/src/locales/en/` and check when it appears. Verify the reader’s role, the action’s scope, and the resulting state.
- For errors, locate the code that emits the message and check what the client displays. Search for the error identifier and old wording across the docs, including `reference/errors-and-messages.mdx` and the feature reference. Keep literal quotes verbatim. Put recovery advice outside the quote.
- For CLI, API, and Terraform examples, check the relevant help, schema, or implementation. Preserve flags, field names, status codes, units, and placeholders. Edit the source of generated content if applicable.
- If evidence is missing or versions disagree, identify the unverified claim in the review. Avoid guessing a label, permission, default, or release date.

## Review checklist

- [ ] Do related pages agree on prerequisites, defaults, permissions, and outcomes for each entry point?
- [ ] Does the page answer its reader’s question in the right form?
- [ ] Can the reader tell what happens next, who can act, and how to recognize success where relevant?
- [ ] Do names, examples, and quoted messages match the documented version?
- [ ] Have conditions, exceptions, and safety warnings survived the edit?
- [ ] For page edits, run `npm run lint:links`. For MDX or component changes, run `npm run build` and inspect the affected pages for rendering issues.
- [ ] Report what changed, what you verified, and anything still uncertain. For review-only requests, give findings and suggested wording without editing pages.
