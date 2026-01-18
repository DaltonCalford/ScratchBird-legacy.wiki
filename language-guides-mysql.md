[Back to Language Guides](language-guides) | [Back to Home](Home)

# MySQL Emulation SQL Surface

## Emulation behavior

SQL in this dialect is parsed by the emulation parser, translated to SBLR,
executed by the ScratchBird engine, and results are formatted back to the
client protocol. Emulated databases are metadata-only schemas and do not
create physical database files.


Parser: MySQL emulation parser (direct SBLR bytecode emission; no V2 semantic stage).

Sources:
- Parser: `ScratchBird/src/parser/mysql/mysql_parser.cpp`
- Lexer: `ScratchBird/src/parser/mysql/mysql_lexer.cpp`
- Executor: `ScratchBird/src/sblr/executor.cpp`
- Audit refs: `ScratchBird/docs/audit/18_mysql_parser_statement_reference_actual.md`,
  `ScratchBird/docs/audit/20_mysql_parser_correction_plan_checklist.md`,
  `ScratchBird/docs/audit/30_operator_matrix_by_dialect_actual.md`

## Files
- [01_databases_and_schemas](language-guides-mysql-01_databases_and_schemas)
- [02_tables_and_constraints](language-guides-mysql-02_tables_and_constraints)
- [03_indexes_views_sequences](language-guides-mysql-03_indexes_views_sequences)
- [04_types_and_domains](language-guides-mysql-04_types_and_domains)
- [05_programmable_sql](language-guides-mysql-05_programmable_sql)
- [06_dml_select](language-guides-mysql-06_dml_select)
- [07_dml_modification](language-guides-mysql-07_dml_modification)
- [08_transactions](language-guides-mysql-08_transactions)
- [09_security_dcl](language-guides-mysql-09_security_dcl)
- [10_session_show_set](language-guides-mysql-10_session_show_set)
- [11_utilities](language-guides-mysql-11_utilities)
- [12_operators](language-guides-mysql-12_operators)
- [13_system_catalog](language-guides-mysql-13_system_catalog)
- [14_functions](language-guides-mysql-14_functions)

Notes:
- DDL coverage is limited; CREATE TABLE and CREATE/DROP DATABASE are implemented,
  but most other DDL statements are missing or stubbed.
- Many DML statements parse but do not execute due to bytecode format mismatch.
