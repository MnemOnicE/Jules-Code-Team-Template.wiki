# 📚 Repository Context & Memory
This repository uses an automated ingestion system to maintain a snapshot of the codebase history. Agents check the ingests/ directory for the latest codebase digest file. Reading this file provides a comprehensive understanding of the project's state, structure, and content at that point in time.

The ingestion process is managed by template_source/scripts/smart_ingest.py, running every 5 commits or when forced via the --force flag.


[[The-Solo-Developer-Codex.md]]
