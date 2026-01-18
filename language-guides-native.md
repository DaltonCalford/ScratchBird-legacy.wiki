[Back to Language Guides](language-guides) | [Back to Home](Home)

# Native (V2) SQL Surface

Parser: V2 native ScratchBird parser (AST v2 -> SemanticAnalyzerV2 -> BytecodeGeneratorV2 -> executor).

Sources:
- Parser: `ScratchBird/src/parser/parser_v2.cpp`
- AST: `ScratchBird/include/scratchbird/parser/ast_v2.h`
- Semantic/bytecode: `ScratchBird/src/sblr/semantic_analyzer_v2.cpp`, `ScratchBird/src/sblr/bytecode_generator_v2.cpp`
- Executor: `ScratchBird/src/sblr/executor.cpp`
- Audit refs: `ScratchBird/docs/audit/parsers/V2/SUMMARY.md`,
  `ScratchBird/docs/audit/parsers/CRITICAL_FINDINGS.md`,
  `ScratchBird/docs/audit/25_show_set_commands_actual.md`,
  `ScratchBird/docs/audit/29_operator_inventory_actual.md`

## Files
- [01_databases_and_schemas](language-guides-native-01_databases_and_schemas)
- [02_tables_and_constraints](language-guides-native-02_tables_and_constraints)
- [03_indexes_views_sequences](language-guides-native-03_indexes_views_sequences)
- [04_types_and_domains](language-guides-native-04_types_and_domains)
- [05_programmable_sql](language-guides-native-05_programmable_sql)
- [06_dml_select](language-guides-native-06_dml_select)
- [07_dml_modification](language-guides-native-07_dml_modification)
- [08_transactions](language-guides-native-08_transactions)
- [09_security_dcl](language-guides-native-09_security_dcl)
- [10_session_show_set](language-guides-native-10_session_show_set)
- [11_utilities](language-guides-native-11_utilities)
- [12_operators](language-guides-native-12_operators)
- [13_system_catalog](language-guides-native-13_system_catalog)
- [14_functions](language-guides-native-14_functions)

Notes:
- V2 is the core dialect; features marked as PostgreSQL-style extensions are
  treated as intentional extensions unless explicitly flagged in spec gaps.
- Temporary table flags are parsed but not applied end-to-end (see critical
  findings).
