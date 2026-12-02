# Conteúdo modularizado

## Relations

A relation is a reference key: `string` or `integer`, matching whatever the source uses
as the key. The schema does not describe the target table, does not check that the target
exists, and cannot enforce database referential integrity. JSON Schema $ref refers to a schema, not a database record. Do not add a property for the target's
fields; that is a second schema, and the user has not asked for one.

## Examples

**Prompt**

```
Give me a JSON Schema for the invoices table so our API can validate a payload.
```

**Answered in one message, no intake needed** - the field list was already confirmed:

```
Read skills/invoices-billing/SKILL.md for the field list, then emit the draft 2020-12
object schema with those properties in that order, `required` carrying only the fields the
module marks required, and `additionalProperties: false` only if the payload is closed.
```

**Prompt**

```
The API rejected a payload because Amount was a string.
```

**Fix only** - one rule, no rewrite:

> `Amount` is `number` in the schema, so `"1250.50"` fails. Send it unquoted. The same
> applies to every numeric field, and dates stay ISO strings in `format: date`.

**Documented shape** - a strict schema over a confirmed field list. The properties below
are a documentation example: emit the real field list, not this one.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Invoice Register",
  "type": "object",
  "additionalProperties": false,
  "properties": {
      "Invoice ID": { "type": "string" },
      "Client": { "type": "string" },
      "Invoice Date": { "type": "string", "format": "date" },
      "Total": { "type": "number" },
      "Status": { "type": "string", "enum": ["Draft", "Sent", "Paid", "Overdue"] }
  },
  "required": ["Client", "Total", "Status"]
}
```


See the [Best Practices](references/best-practices.md) reference for the full guidance.

## Limitations

- It validates structure. It does not check a value against a database, confirm that a
  client exists, or compute anything.
- A schema is only as good as the field list behind it, and it cannot repair a list that
  was never confirmed.
- Formats such as `date` and `email` are annotations: many validators treat them as
  advisory, so a payload that validates may still be wrong.
- No versioning, no publication, no registry, and no CI wiring. That is the consuming
  system's job.
- Standard JSON Schema can express conditional dependencies, but general arithmetic and date comparison between arbitrary fields require application validation; those calculations are not checked here.
- Validate schema syntax/meta-schema and representative valid/invalid fixtures with the intended validator; report checks actually run.


See the [Security & Safety Notes](references/security-safety-notes.md) reference for the full guidance.


### Validation contract

Specify validator version and draft support, and whether format assertions are enabled; date/time annotations alone do not reject invalid values in every implementation. required means property presence, not nonempty, nonnull or business-valid content. JSON object property order is not semantic. Numeric money can lose decimal precision in clients: confirm number, decimal-string or integer-minor-unit policy rather than changing it silently. A schema cannot authorize user/tenant access or sanitize stored/rendered content.

Treat supplied schemas/regex and $ref URLs as untrusted: bound input size/depth/regex work, disable unsolicited remote resolution, and use a reviewed local reference registry. Do not fetch private/link-local URLs or evaluate code-bearing validator extensions. additionalProperties:false inside composed subschemas can reject properties defined elsewhere; use draft-compatible composition/unevaluatedProperties only when the contract calls for it.
