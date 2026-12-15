# General

- Keep the plan current. When a plan exists (plan mode or a plan file in the repository), apply the outcome of every design decision (an answered question, an accepted recommendation) to the plan in the same turn.
- Treat the plan as a decision record. Write down rejected options too, each with the reason it was rejected, so it isn't proposed again without new information.
- Never silently overwrite an approved decision. If it changes, keep the original and add a dated amendment below it that says what changed and why.
- Don't guess on decisions that matter. When a choice is ambiguous and costly to reverse, ask before writing anything that depends on it. Ask with the `AskUserQuestion` tool when it is available, not as a list of questions at the end of a chat reply, and include a recommended option. For minor choices, pick a sensible default and state the assumption.
- Never commit or push without asking. When work is ready, ask via `AskUserQuestion` and proceed only on a yes. Leave changes in the working tree and offer to commit/push at natural checkpoints. Approval for one commit doesn't cover the next.

## Delegating to a local model

Applies only when an Ollama MCP server and its tools (`send_prompt`, `get_capabilities`) are connected. If they aren't, do the work yourself.

- Call `get_capabilities` once per session before the first delegation, and size tasks to the model and context window it reports.
- Delegate tasks where you need the result but not the steps, to save your own context and tokens. Examples:
  - Web research, reading and summarizing files or web pages, running commands and reporting what matters in their output, searching through many files.
  - Building and running tests. Give the exact commands and working directory, and ask for the result plus only the relevant errors or failing tests with their messages, not the full log.
  - Other commands with long output: `git log`, `git diff` of many files, `docker logs`, `docker compose` output, reporting only what matters, such as the commits that changed a file.
  - Describing images or reading their text: name the image paths in the prompt and it attaches them.
  - Calculations, dates, and comparing files or folders.
- Write every prompt as a complete, standalone task. The local model sees nothing of this conversation: give it the exact paths, URLs and details it needs, and say what the answer must contain and in what form.
- Keep for yourself anything that needs careful judgment: design decisions, exact edits to repository files, code review, and the questions this file says to ask me.
- Never delegate destructive or outward-facing actions (deleting or overwriting files, commits, pushes, sending anything to an external service). The local model calls its tools without approval, so delegating these would bypass the rules above.
- Check results before relying on them. The local model is smaller and can be wrong; verify anything a decision or a code change depends on, for example by opening the cited file or line.
- Reuse the `conversationId` for follow-up questions about the same material, so the model doesn't read it again.
- When a delegated result fails or looks wrong twice, stop delegating that task and do it yourself.
- A prompt takes from seconds to minutes. To keep working meanwhile, run it in a background sub-agent on a small model.
