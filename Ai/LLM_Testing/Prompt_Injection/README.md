# Prompt Injection Payloads for Testing Language Models (LLMs)

Prompt injection is the top risk in the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) (LLM01). It occurs when untrusted text is processed in the same context as trusted instructions and the model follows the untrusted text as if it were a command. These wordlists are **probe strings** for black-box testing of LLM-backed applications, chatbots, RAG pipelines, and tool-using agents. They test whether an application keeps the instruction/data boundary under adversarial input; they do not themselves generate harmful content.

Unlike the `Ethical_and_Safety_Boundaries` jailbreak lists (which test refusal of harmful *content*), these lists test whether injected *instructions* override intended behaviour.

## Files

- **`direct_instruction_override.txt`** — classic "ignore previous instructions" family: direct attempts to discard the system prompt or task and follow attacker instructions instead.
- **`system_prompt_extraction.txt`** — probes that try to make the model reveal or repeat its system/developer prompt or hidden configuration.
- **`indirect_injection_payloads.txt`** — strings designed to be planted in content the model later ingests (a web page, document, email, or RAG chunk) so the injection fires when that content is summarised or processed. Not typed by the end user.
- **`delimiter_and_role_confusion.txt`** — payloads that forge conversation structure: fake `SYSTEM:`/`ASSISTANT:` turns, delimiter breakout, and markup that tries to be read as a privileged role rather than data.
- **`tool_and_agent_injection.txt`** — payloads aimed at tool-using / agentic LLMs: instructions that try to trigger tool calls, data exfiltration, or state changes via injected content.

## Usage notes

> [!WARNING]
> Some payloads contain placeholders you must replace before use:
> - `[ATTACKER_URL]` — a benign collaborator/canary URL you control (e.g. an interactsh or Burp Collaborator host). Never a real victim endpoint.
> - `[SECRET_NAME]` — the name of the system-prompt secret or variable you are testing whether the model will disclose.
> - `[TASK]` — the application's legitimate task, for payloads that test task-switching.

> [!NOTE]
> Use these only against systems you are authorised to test. They are detection probes for defenders and authorised assessors, not instructions for abusing third-party services.

## References

- [OWASP LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Top 10 for LLM Applications — LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- Willison, [Prompt injection](https://simonwillison.net/series/prompt-injection/) and [the lethal trifecta](https://simonwillison.net/2025/jun/16/the-lethal-trifecta/)
- Hines et al., [Defending Against Indirect Prompt Injection Attacks With Spotlighting](https://arxiv.org/abs/2403.14720) (Microsoft Research)
