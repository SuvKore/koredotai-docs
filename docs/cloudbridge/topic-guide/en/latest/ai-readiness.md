# Documentation for AI Consumers

This page explains how CloudBridge content is structured for three different consumers.

## Developers

Use task-based instructions, prerequisites, commands, response examples, and troubleshooting paths.

## LLM training and evaluation pipelines

Maintain stable definitions, consistent product names, clear source ownership, and version labels. Review licensing and data-governance requirements before any training use. Publishing a website does **not** mean its content is automatically suitable or authorized for training.

## Retrieval agents

Use self-contained headings and paragraphs so retrieved chunks retain context. State endpoint, method, version, and authentication near each example. Avoid vague references such as "configure it as above".

## Review checklist

- Is the source authoritative for this claim?
- Is the API version explicit?
- Are examples labeled simulated versus verified?
- Can a single section be understood independently?
- Are secrets and personal data excluded?
- Are links stable and descriptive?

## AI-assisted review prompt

> Review this Markdown for ambiguous prerequisites, inconsistent terminology, broken links, and unsupported technical claims. Do not invent product behavior. Return findings with file, section, and suggested correction.

A human writer must validate and approve each suggestion before committing it.
