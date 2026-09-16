# Variables and Templates

## Variable Syntax

Variables are inserted into raw HTTP requests with double braces:

```text
{{variableName}}
```

Example:

```http
GET /api/object/{{id}} HTTP/1.1
Host: example.test
```

## Extraction

Variables are extracted from previous responses. When creating a variable from a selected response value, Requests Chainer stores enough information to find that value again on future runs.

For JSON responses, the extension can use JSON paths to disambiguate repeated values.

## Request Rendering

Before a request is sent, Requests Chainer replaces variable markers with the latest values extracted during the current chain run.

For HTTP/1 requests, `Content-Length` is recalculated after substitution.

## Bulk Editing Helpers

The extension includes helpers to update several requests:

- `Replace in all requests`
- `Use variable in all headers`

These are useful when a token, ID, or header needs to be propagated across many steps.

## Practical Advice

- Keep variable names short and clear, such as `id`, `csrf`, `token`, or `session`.
- Put variables in the exact encoding context expected by the target field.
- If a variable is used inside JSON, make sure quotes and escaping are correct in the template.

