---
name: reading-engineering-standards
description: Extract traceable requirements and design values from Eurocodes, ASME, ISO or IEC documents when checking applicability, sizing or assessing compliance.
---
# Read the governing text before applying a rule

## 1. Establish authority and edition

1. Record jurisdiction, project specification, contract date, component type,
   service conditions and the question to be decided. Identify who has authority
   to resolve conflicts or approve alternatives.
2. Determine which instrument adopts the standard and what parts it adopts.
   A published standard need not be legally required, and the newest edition
   may not be the edition specified. Check transition and withdrawal dates.
3. Record issuing body, complete designation, part, edition or year, language,
   amendments, corrigenda or errata and any applicable interpretations.
   Verify whether a consolidated text already incorporates each change.
4. For Eurocodes identify the applicable national adoption and National Annex.
   Check each nationally determined parameter and permitted choice against
   that edition. Do not transplant values from another country's annex.
5. For ASME identify the governing section and division where relevant and
   check whether any proposed Code Case is accepted for the project. For ISO
   and IEC check national deviations and referenced companion parts.

## 2. Check source access

- [ ] Read the relevant text, definitions, tables, figures, notes, annexes and
      cross-references in the identified edition. Verify scanned subscripts,
      inequality signs, minus signs and decimal separators against the page.
- [ ] Never quote from memory. Do not present a summary, search excerpt or
      handbook as a verified clause. Prefer a concise paraphrase with a locator.
- [ ] If unavailable, say **Source text unavailable; requirement unverified**.
      Specify what is missing and request the relevant permitted excerpt,
      including table headings and footnotes. Leave affected values symbolic.
- [ ] If only an excerpt is supplied, state its limits. Do not infer the
      absence of exceptions or claim compliance from a partial check.

## 3. Classify each provision in context

1. Read scope, exclusions and defined terms first. Test applicability against
   actual material, geometry, environment, load type and design situation.
2. Use the document's drafting conventions. Normally **shall** imposes a
   requirement, **shall not** a prohibition, **should** a recommendation,
   **may** permission and **can** possibility or capability.
3. Distinguish normative provisions from informative guidance. Check annex
   labels and the status of examples and notes. Inspect table footnotes for
   qualifying conditions. A normative section can still contain recommendations.
4. Check whether a contract separately makes a recommendation binding. Record
   that authority separately rather than changing the standard's wording.
5. Trace every referenced clause until definitions, exceptions, dependencies
   and input values are resolved. Check whether a reference is dated and apply
   the governing edition rules for dated and undated references.

## 4. Extract one auditable rule at a time

For each requirement create a record with these fields:

- **Locator:** designation and edition, amendment, clause, equation or table,
  row, column, note and annex. Page numbers alone are insufficient.
- **Trigger:** the precise conditions invoking the rule and any exceptions.
- **Obligation:** subject, action, modal force, limit and comparison operator.
  Preserve distinctions such as less than versus not greater than.
- **Inputs:** local symbol definitions, units, sign conventions, reference
  temperatures, nominal versus measured sizes and characteristic versus
  design values. Check whether partial factors are already included.
- **Calculation:** applicable range, permitted interpolation, rounding stage,
  load combinations and all referenced factors. Never assume extrapolation.
- **Evidence:** evaluated value, margin, status and unresolved dependencies.

## 5. Audit the value trail

1. Cite a clause and specific locator for **every** standard-derived value,
   including defaults and factors equal to unity. For project inputs record
   the actual data source and the clause governing how that input is used.
2. Reproduce the calculation in the specified units. For example, a tabulated
   0.25 N/mm² is 250 kPa, not 0.25 kPa. This is a conversion example only,
   not a design limit. Check units embedded in empirical coefficients.
3. Recheck table boundaries on either side of the chosen row. Verify each
   exception and any alternate route's prerequisites before accepting it.
4. Report pass, fail, not applicable or unresolved for each checked provision,
   with reasons. Escalate conflicting requirements rather than choosing a
   convenient value. Do not turn a clause check into whole-system certification.
