# Skill Invocation Examples

**English** · [简体中文](skill-invocations.md)

## Resume Writing

> Use `$resume-writer` to update the project experience in the materials provided. The target role is in algorithm engineering, with an emphasis on baseline design, offline evaluation, and reproducibility. My responsibilities were the validation scripts and results table. The evidence covers 10 runs in a fixed simulation environment, with 7 passes for the baseline and 8 for the candidate. Deliver one resume bullet and a note that traces it to the evidence.

A sample bullet supported by these materials is “Wrote validation scripts and a results table to verify pass counts across 10 runs in a fixed simulation environment. The candidate passed 8 runs and the baseline passed 7.” The data source, individual responsibilities, and experimental scope can each be checked. For a real application, use the [Resume Writer Skill](../skills/resume-writer/SKILL.md) to verify the actual materials.

## Contact Workbook Maintenance

> Use `$network-profile-maintenance` to update A001 in the fictional sample workbook provided. Update only the public job title, source, and verification date. Preserve filter flags, notes, and all formulas.

Find the row by its unique record ID first, then confirm that the source refers to the same person. Report the three columns changed, the supporting evidence, and the verification results. If multiple people share the name and the sources cannot establish a match, flag the record for verification. See the [Contact Workbook Skill's field definitions and batch example](../skills/network-profile-maintenance/references/workbook-schema.en.md).
