# Changelog

## 0.2.0 - 2026-12-22

- Preserve thinking, tool deltas and terminal usage on streamed responses.
- Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The driver tests require the pinned SDK and fail with v1.2.0.

- Apply HTTPS and bearer validation, redirect restrictions, response limits, and credential redaction to chat, models, and embeddings.
- Preserve tool turns and reasoning controls in SDK requests and normalize terminal SSE usage and tool calls.
- Require Kujo 1.6.0 and pin the AI SDK revision in Kennel.

## 0.1.1

- Standardized README, examples, and documentation layout.

## 0.1.0

- Initial Mistral client, reasoning/tool controls, and AI SDK driver.
