# AI / LLM App Security Checklist

For chatbots, assistants, RAG search and AI agents. Test only applications you own or are authorized to test. The list follows the main risk areas of the OWASP Top 10 for LLM Applications.

## Prompt injection

☐ Treat all user input, uploaded files, web pages and emails read by the model as untrusted.

☐ Do not rely on the system prompt alone to enforce security rules. Enforce them in code.

☐ Test both direct injection (typed by a user) and indirect injection (hidden in content the model reads).

☐ Require human approval before actions that send data, spend money, delete or change records.

## Data and secrets

☐ Keep API keys, passwords and connection strings out of prompts, client-side code and repositories.

☐ Assume the system prompt can be extracted. Put nothing secret in it.

☐ Send the model only the data needed for the current request.

☐ Redact personal data from logs and set a retention period for chat history.

## Retrieval (RAG)

☐ Check the user's permissions before retrieval, not after the answer is generated.

☐ Separate the data of different customers in the vector store and test that one cannot reach another.

☐ Control who can add documents to the knowledge base, and record the source of each one.

## Tools and agents

☐ Give each tool the smallest permission it needs. Prefer read-only access.

☐ Authorize every tool call on the server as the current user, not as a shared admin account.

☐ Validate tool arguments against a strict schema and allow-list of targets.

☐ Restrict outbound network access so the agent cannot send data to unknown hosts.

## Output handling

☐ Treat model output like user input. Encode it before showing it in a page.

☐ Never pass output straight into SQL, a shell, eval or a file path.

☐ Block or review external images and links in answers, which can be used to leak data.

## Cost, abuse and reliability

☐ Set rate limits, input and output size limits, and a daily spending limit per user.

☐ Limit the number of steps an agent can take in one task.

☐ Tell users that answers can be wrong, and require review for legal, medical or financial content.

## Supply chain and monitoring

☐ Use models, libraries and plugins from trusted sources and keep their versions pinned.

☐ Log prompts, tool calls and refusals, and alert on unusual volume or repeated injection attempts.

☐ Repeat security testing after changing the model, prompt, tools or data sources.

## Need help?

Authorized AI application security review: https://bugpentest.com | https://www.fiverr.com/adhikary2019 | https://www.upwork.com/freelancers/~01fa1215fafe8fd56b
