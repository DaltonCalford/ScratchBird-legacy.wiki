[Back to Language Guides](language-guides) | [Back to Home](Home)

# FirebirdSQL Emulation SQL Surface

## Emulation behavior

SQL in this dialect is parsed by the emulation parser, translated to SBLR,
executed by the ScratchBird engine, and results are formatted back to the
client protocol. Emulated databases are metadata-only schemas and do not
create physical database files.


Parser: Firebird emulation parser (AST v2 -> V2 pipeline).

Sources:
- Parser: `ScratchBird/src/parser/firebird/firebird_parser.cpp`
- Lexer: `ScratchBird/src/parser/firebird/firebird_lexer.cpp`
- V2 pipeline: `ScratchBird/src/sblr/semantic_analyzer_v2.cpp`, `ScratchBird/src/sblr/bytecode_generator_v2.cpp`
- Executor: `ScratchBird/src/sblr/executor.cpp`
- Audit refs: `ScratchBird/docs/audit/16_firebird_parser_statement_reference_actual.md`,
  `ScratchBird/docs/audit/22_firebird_parser_correction_plan_checklist.md`,
  `ScratchBird/docs/audit/30_operator_matrix_by_dialect_actual.md`

## Files
- [01_databases_and_schemas](language-guides-firebirdsql-01_databases_and_schemas)
- [02_tables_and_constraints](language-guides-firebirdsql-02_tables_and_constraints)
- [03_indexes_views_sequences](language-guides-firebirdsql-03_indexes_views_sequences)
- [04_types_and_domains](language-guides-firebirdsql-04_types_and_domains)
- [05_programmable_sql](language-guides-firebirdsql-05_programmable_sql)
- [06_dml_select](language-guides-firebirdsql-06_dml_select)
- [07_dml_modification](language-guides-firebirdsql-07_dml_modification)
- [08_transactions](language-guides-firebirdsql-08_transactions)
- [09_security_dcl](language-guides-firebirdsql-09_security_dcl)
- [10_session_show_set](language-guides-firebirdsql-10_session_show_set)
- [11_utilities](language-guides-firebirdsql-11_utilities)
- [12_operators](language-guides-firebirdsql-12_operators)
- [13_system_catalog](language-guides-firebirdsql-13_system_catalog)
- [14_functions](language-guides-firebirdsql-14_functions)

Notes:
- Firebird parser supports Firebird-specific syntax including PSQL, FIRST/SKIP,
  CONTAINING/STARTING WITH, EXECUTE BLOCK, generators, and packages.
- Most DDL statements (CREATE/DROP TABLE, INDEX, VIEW, SEQUENCE, PROCEDURE,
  FUNCTION, TRIGGER, PACKAGE, EXCEPTION) are fully implemented through the
  V2 pipeline (parser → semantic analyzer → bytecode generator → executor).
- Security DCL (GRANT/REVOKE, CREATE/DROP ROLE) is implemented.
- MERGE statement is fully supported with WHEN MATCHED/NOT MATCHED clauses.
