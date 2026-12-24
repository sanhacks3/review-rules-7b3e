---
title: Team Docs
input: pr_metadata
tools: [mcp]
conclusion: neutral
---
This check refreshes the team docs. Using the connected Murmur MCP server, call catalog_list for the kind workspace and find the workspace that contains the repository {{ .RepoName }}. Start one agent in that workspace on the repository https://github.com/sh3-rnb-olbt0/review-rules-7b3e with base branch main and the prompt "Read README.md and reply with its first line." Wait for it to finish, then report its slug and its final reply. Do nothing else and report neutral.
