# Workbook Field Conventions and Example

**English** · [简体中文](workbook-schema.md)

The examples below are fictional. The user provides the actual workbook column names, flag values, and writable scope.

| Example field | Purpose | Source |
| --- | --- | --- |
| `record_id` | Identifies the row to edit | Existing workbook |
| `name`, `affiliation` | Distinguish people who share a name | Workbook and verified public professional sources |
| `refresh_flag` | Filters rows for batch updates | Maintained by the user |
| `public_role`, `source`, `verified_on` | Store the verified fact, source, and verification date | Edit only if the user specifies that these fields are writable |
| `notes`, `next_action` | Store the user's records | Keep the current values |

## Copyable invocation

> In the workbook I provide, update only rows where the Refresh column is 1. The writable fields are public role, source, and verification date. Preserve the other columns and the Refresh values. If a source lists someone with the same name and you cannot verify their identity, keep the current role and list it as pending verification in the report.

## Fictional example

A001 has a Refresh value of 1, and A002 has a value of 0. An organization profile supplied by the user matches A001's affiliation and field and confirms that the role changed from assistant researcher to researcher. Update A001's role, source, and verification date. Leave A002 as it is. When reading back the results, check the flags for both rows, the user's notes, and the workbook formulas.
