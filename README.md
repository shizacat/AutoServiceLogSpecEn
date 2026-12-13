# Specification. Vehicle Service Log

A standard for the file format of a vehicle service log.

It allows storing:
- the service history of a vehicle;
- attached files (post-visit documents, photographs);

## Project Structure

The entry point of the specification is this file. It contains the list of materials and links to them.

Directory structure:
- `docs/` — specification texts;
- `schemas/` — JSON Schemas of the log files (`root.schema.json`, `record.schema.json`, `files.schema.json`);

## Materials

- [Requirements](./docs/01.requirements.md) — scope, terms, scenarios, and numbered requirements for the log. Draft.
- [File Format](./docs/02.0.file-format.md) — ZIP archive of the log. Draft.
  - [2.1. `root.json`](./docs/02.1.root.md) — vehicle and edition of the standard.
  - [2.2. Record File](./docs/02.2.record.md) — one visit in the `works/` directory.
  - [2.3. `files.json`](./docs/02.3.files.md) — metadata registry of attached files from the `files/` directory.
