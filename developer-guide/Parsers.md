# Parsers and Emulation

Parsers translate dialect SQL into SBLR and format results back to the client
protocol. Emulated parsers must not expose ScratchBird-only features.

## Primary Specs

- `../../docs/specifications/EMULATED_DATABASE_PARSER_SPECIFICATION.md`
- `../../docs/specifications/parser/`
- `../../docs/specifications/core/Y_VALVE_ARCHITECTURE.md`

## Audit Language Guides (source of truth for implemented SQL)

- `../../docs/audit/languages/native/README.md`
- `../../docs/audit/languages/firebirdsql/README.md`
- `../../docs/audit/languages/postgresql/README.md`
- `../../docs/audit/languages/mysql/README.md`
