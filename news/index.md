# Changelog

## hcc 0.0.0.9088 (2026-12-11)

- bumped `S7` & `vctrs` versions

## hcc 0.0.0.9087 (2026-11-20)

- updated to S7 1.0.0

## hcc 0.0.0.9086 (2026-10-24)

- parsing 837P Details segments
- parsing 837I details

## hcc 0.0.0.9085 (2026-10-24)

- refactored parsing 820 detail segments

## hcc 0.0.0.9084 (2026-10-23)

- added tests for
  [`hierarchies()`](https://andrewallenbruce.github.io/hcc/reference/hierarchies.md)

## hcc 0.0.0.9083 (2026-10-17)

- `split_interval2` for nested hierarchies

## hcc 0.0.0.9082 (2026-10-17)

- `Detail834` class
- `edi_parse` refactoring

## hcc 0.0.0.9081 (2026-10-17)

- `Detail802` classes

## hcc 0.0.0.9080 (2026-10-14)

- `HeaderEDI` & `TrailerEDI` classes

## hcc 0.0.0.9079 (2026-10-14)

- 837 indexer/parser
- [`coefficients()`](https://andrewallenbruce.github.io/hcc/reference/coefficients.md)

## hcc 0.0.0.9078 (2026-10-13)

- `apply_edits()`

## hcc 0.0.0.9077 (2026-10-13)

- [`edi_parse()`](https://andrewallenbruce.github.io/hcc/reference/edi_parse.md)

## hcc 0.0.0.9076 (2026-10-13)

- 834 parser

## hcc 0.0.0.9075 (2026-10-09)

- 834 Indexer, print method

## hcc 0.0.0.9074 (2026-10-08)

- [`edi_parse()`](https://andrewallenbruce.github.io/hcc/reference/edi_parse.md),
  print method

## hcc 0.0.0.9073 (2026-10-07)

- [`hierarchies()`](https://andrewallenbruce.github.io/hcc/reference/hierarchies.md)

## hcc 0.0.0.9072 (2026-10-06)

- `apply_hierarchies()`
- `get_prefix()` -\>
  [`prefix()`](https://andrewallenbruce.github.io/hcc/reference/prefix.md)

## hcc 0.0.0.9071 (2026-10-04)

- 834 indexer convert/print methods

## hcc 0.0.0.9070 (2026-10-03)

- `Document820` class

## hcc 0.0.0.9069 (2026-10-03)

- [`edi_text()`](https://andrewallenbruce.github.io/hcc/reference/edi_text.md)
  is now a generic
- fixed bug in 820 indexer
- `prop_date_range`
- print method for `Index820`
- Redocument with dev roxygen2, doclisting

## hcc 0.0.0.9068 (2026-10-02)

- 820 indexer/parser now groups ENT/RMR blocks together

## hcc 0.0.0.9067 (2026-09-30)

- removed the offending line of code (closes
  [\#3](https://github.com/andrewallenbruce/hcc/issues/3))
- fixed bug in
  [`edi_text()`](https://andrewallenbruce.github.io/hcc/reference/edi_text.md)

## hcc 0.0.0.9066 (2026-09-30)

- EDI processors now prefixed with `edi_`

## hcc 0.0.0.9065 (2026-09-30)

- 820 is parsing again

## hcc 0.0.0.9064 (2026-09-30)

- new version of indexing

## hcc 0.0.0.9063 (2026-09-28)

- restored IndexX12 print method

## hcc 0.0.0.9062 (2026-09-28)

- `create_index()` dispatching correctly now

## hcc 0.0.0.9061 (2026-09-27)

- S7 stubs for raw X12 input
- `create_index()` generic

## hcc 0.0.0.9060 (2026-09-27)

- work on S7 820 parsed class
- S7 document class

## hcc 0.0.0.9059 (2026-09-26)

- fixed arg checks in
  [`icd_to_cc()`](https://andrewallenbruce.github.io/hcc/reference/hierarchies.md)
- removed unnecessary parsing step in 834 parser

## hcc 0.0.0.9058 (2026-09-26)

- removed unnecessary regex lookups from 834 indexer
- handle semicolons in 834 parsing

## hcc 0.0.0.9057 (2026-09-25)

- `problems()` generic
- prop_integer

## hcc 0.0.0.9056 (2026-09-25)

- fixed bug in index print method

## hcc 0.0.0.9055 (2026-09-25)

- 834 indexer/parser mvp

## hcc 0.0.0.9054 (2026-09-25)

- 820 indexer/parser mvp impl

## hcc 0.0.0.9053 (2026-09-25)

- Convert parsers to accept S7 indices

## hcc 0.0.0.9052 (2026-09-24)

- `index_x12()` centralized function

## hcc 0.0.0.9051 (2026-09-24)

- S3 to S7 index class conversion completed

## hcc 0.0.0.9050 (2026-09-24)

- S7 index class
- `check_text_` helper

## hcc 0.0.0.9049 (2026-09-22)

- fixed problems in 837 indexer
- `icd_to_cc`
- indexers
- sort indices in order of first integer
- fleshed out `interactions` generic

## hcc 0.0.0.9048 (2026-09-17)

- 834 indexer

## hcc 0.0.0.9047 (2026-09-17)

- `EditRule` updates

## hcc 0.0.0.9046 (2026-09-17)

- indexers

## hcc 0.0.0.9045 (2026-09-17)

- more parsing

## hcc 0.0.0.9044 (2026-09-17)

- parsing refactor

## hcc 0.0.0.9043 (2026-09-14)

- added `ivs_iv` S3 placeholder class for Coverage Period date intervals

## hcc 0.0.0.9042 (2026-09-13)

- new `prop_date`

## hcc 0.0.0.9041 (2026-09-12)

- class `x12_index`

## hcc 0.0.0.9040 (2026-09-11)

- exported indexers

## hcc 0.0.0.9039 (2026-09-11)

- parse_race_code

## hcc 0.0.0.9038 (2026-09-11)

- added RxHCC model to diagnostics

## hcc 0.0.0.9037 (2026-09-10)

- bumped S7 to dev version

## hcc 0.0.0.9036 (2026-09-08)

- date related helpers

## hcc 0.0.0.9035 (2026-09-07)

- `x12_type()` helper

## hcc 0.0.0.9034 (2026-09-02)

- `apply_coefficients()` reworking + tests

## hcc 0.0.0.9033 (2026-09-01)

- more S7, work on parsers

## hcc 0.0.0.9032 (2026-09-01)

- `EditRule` fix
- `disease_interactions` clean up

## hcc 0.0.0.9031 (2026-08-31)

- more S7 classes
- more interaction tests
- added more ESRD interactions tests
- added ESRD-specific
  [`interactions()`](https://andrewallenbruce.github.io/hcc/reference/interactions.md)
  tests
- `apply_coefficients()`

## hcc 0.0.0.9030 (2026-08-30)

- `coefficient_prefix()` + tests
- [`apply_interactions()`](https://andrewallenbruce.github.io/hcc/reference/apply_interactions.md) +
  tests
- added tests for `disease_interactions()`

## hcc 0.0.0.9029 (2026-08-30)

- `diagnostic_categories()`

## hcc 0.0.0.9028 (2026-08-28)

- `any_hcc`

## hcc 0.0.0.9027 (2026-08-25)

- `get_diagnostic_categories()` & tests

## hcc 0.0.0.9026 (2026-08-24)

- added interaction helpers and tests
- added possible dual interactions to
  [`interactions()`](https://andrewallenbruce.github.io/hcc/reference/interactions.md)
- 837 parser
- `get_cc()` -\> `apply_map()`

## hcc 0.0.0.9025 (2026-08-23)

- added `get_cc()`
- fixed mistakenly labelled sample
- added minimal X12 examples

## hcc 0.0.0.9024 (2026-08-16)

- parse_834, parse_837
  ([\#1](https://github.com/andrewallenbruce/hcc/issues/1))
- interactions polishing
- 820 parser more robust
- `Demographics` -\> `PatientDemographics`

## hcc 0.0.0.9023 (2026-08-16)

- more S7
- convert to S7

## hcc 0.0.0.9022 (2026-08-16)

- interactions updated

## hcc 0.0.0.9021 (2026-08-12)

- polishing 820 parser
  ([\#1](https://github.com/andrewallenbruce/hcc/issues/1))

## hcc 0.0.0.9020 (2026-08-11)

- initial 820 parser
  ([\#1](https://github.com/andrewallenbruce/hcc/issues/1))

## hcc 0.0.0.9019 (2026-08-11)

- added json/ndjson example files

## hcc 0.0.0.9018 (2026-08-11)

- added X12-820/834/837 examples

## hcc 0.0.0.9017 (2026-08-10)

- Work on X12 820 parser
  ([\#1](https://github.com/andrewallenbruce/hcc/issues/1))

## hcc 0.0.0.9016 (2026-08-09)

- class skeletons

## hcc 0.0.0.9015 (2026-08-08)

- `map_to_dual()` helper
- added several internal datasets

## hcc 0.0.0.9014 (2026-08-07)

- `create_demographic_interactions()`

## hcc 0.0.0.9013 (2026-08-07)

- refactored several helpers

## hcc 0.0.0.9012 (2026-08-07)

- renamed `is_` function family
- constants now a set of related lists

## hcc 0.0.0.9011 (2026-08-07)

- `Demographics` class container refactored

## hcc 0.0.0.9010 (2026-08-06)

- shortened argument names

## hcc 0.0.0.9009 (2026-08-06)

- `create_demographic_interactions()`

## hcc 0.0.0.9008 (2026-08-06)

- added internal data

## hcc 0.0.0.9007 (2026-08-06)

- class sketches (Demographics, HCCDetail, HCPCoveragePeriod, RAFResult,
  ServiceLevelData)

## hcc 0.0.0.9006 (2026-08-06)

- print method for `Demographics` model

## hcc 0.0.0.9005 (2026-08-05)

- tests for `categorize_demographics()`

## hcc 0.0.0.9004 (2026-08-05)

- fixed bugs in `categorize_demographics()` tests

## hcc 0.0.0.9003 (2026-08-05)

- `categorize_demographics()`
- `in_between()` helper

## hcc 0.0.0.9002 (2026-08-05)

- exported helpers

## hcc 0.0.0.9001 (2026-08-05)

- constants & helpers

## hcc 0.0.0.9000 (2026-08-04)

- Initial commit.
