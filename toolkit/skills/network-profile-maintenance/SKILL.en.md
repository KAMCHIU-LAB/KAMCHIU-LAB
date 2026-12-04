---
name: network-profile-maintenance
description: Maintain a user-supplied contact workbook by adding or updating selected records from verified sources while retaining formulas and user-owned fields.
---

# Contact Workbook Maintenance

**English** · [简体中文](SKILL.md)

Use this skill when the user asks to add contacts, update specified contacts, or update contacts in batches based on existing flags. Read the [workbook field conventions and example](references/workbook-schema.en.md) first, then inspect the workbook the user provides.

1. **Define the scope.** Confirm the file, worksheets, matching keys, flag meanings, and writable fields. For batch updates based on flags, process only rows that meet the flag criteria. For targeted updates, process only the explicitly specified rows. Ask the user to confirm the target rows if their instructions conflict with existing flags.
2. **Verify identities and facts.** Use names, affiliations, fields of work, and timelines to distinguish people who share a name. Use verifiable public professional sources or materials supplied by the user. Retain the evidence or a source index. If an identity or fact remains uncertain, keep the current value and mark it as pending verification.
3. **Limit the edits.** Check for duplicates before adding a contact. Preserve formulas, formatting, other worksheets, update flags, and user-maintained notes. Record the verification date only for records you checked and are authorized to update. Use the workbook and purpose specified by the user and skip personal fields outside the authorized scope.
4. **Read back and verify.** Check row primary keys, values before and after the edit, unprocessed rows, untouched fields, formulas, and dates. Report counts for added, updated, skipped, and pending records, and identify the sources for verified facts.
