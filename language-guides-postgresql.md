[Back to Language Guides](language-guides) | [Back to Home](Home)

# PostgreSQL Emulation SQL Surface

## Emulation behavior

SQL in this dialect is parsed by the emulation parser, translated to SBLR,
executed by the ScratchBird engine, and results are formatted back to the
client protocol. Emulated databases are metadata-only schemas and do not
create physical database files.


Parser: PostgreSQL emulation parser (direct SBLR bytecode emission; no V2 semantic stage).

Sources:
- Parser core: `ScratchBird/src/parser/postgresql/pg_parser.cpp`
- DDL: `ScratchBird/src/parser/postgresql/pg_parser_ddl.cpp`
- DML: `ScratchBird/src/parser/postgresql/pg_parser_dml.cpp`
- Expressions: `ScratchBird/src/parser/postgresql/pg_parser_expr.cpp`
- Misc: `ScratchBird/src/parser/postgresql/pg_parser_misc.cpp`
- Executor: `ScratchBird/src/sblr/executor.cpp`
- Audit refs: `ScratchBird/docs/audit/17_postgresql_parser_statement_reference_actual.md`,
  `ScratchBird/docs/audit/19_postgresql_parser_correction_plan_checklist.md`,
  `ScratchBird/docs/audit/30_operator_matrix_by_dialect_actual.md`

## Files
- [01_databases_and_schemas](language-guides-postgresql-01_databases_and_schemas)
- [02_tables_and_constraints](language-guides-postgresql-02_tables_and_constraints)
- [03_indexes_views_sequences](language-guides-postgresql-03_indexes_views_sequences)
- [04_types_and_domains](language-guides-postgresql-04_types_and_domains)
- [05_programmable_sql](language-guides-postgresql-05_programmable_sql)
- [06_dml_select](language-guides-postgresql-06_dml_select)
- [07_dml_modification](language-guides-postgresql-07_dml_modification)
- [08_transactions](language-guides-postgresql-08_transactions)
- [09_security_dcl](language-guides-postgresql-09_security_dcl)
- [10_session_show_set](language-guides-postgresql-10_session_show_set)
- [11_utilities](language-guides-postgresql-11_utilities)
- [12_operators](language-guides-postgresql-12_operators)
- [13_system_catalog](language-guides-postgresql-13_system_catalog)
- [14_functions](language-guides-postgresql-14_functions)

Notes:
- PostgreSQL parser emits SBLR bytecode directly (no V2 semantic analyzer stage).
- Most DDL statements are fully implemented: CREATE/DROP TABLE, INDEX, VIEW,
  MATERIALIZED VIEW, SEQUENCE, FUNCTION, PROCEDURE, TRIGGER, TYPE, DOMAIN.
- DML statements with RETURNING, ON CONFLICT, and MERGE are implemented via
  extended opcodes (EXT_RETURNING, EXT_ON_CONFLICT_*, EXT_MERGE_*).
- CTEs (WITH/WITH RECURSIVE) and window functions emit proper bytecode.
- GRANT/REVOKE emit EXT_GRANT_PRIVILEGE/EXT_REVOKE_PRIVILEGE opcodes.
- Transaction control (BEGIN/COMMIT/ROLLBACK/SAVEPOINT) fully implemented.
- Expression indexes and TABLESPACE clauses are explicitly not supported.
