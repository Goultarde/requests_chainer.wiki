# Usage Guide

## Add Requests to a Chain

1. In Burp, open `Proxy > HTTP history`.
2. Select one or more requests.
3. Right-click and choose `Extensions > Requests Chainer > Add to Requests Chainer`.
4. Open the `Requests Chainer` tab.

Requests selected from Proxy history are added from oldest to newest.

## Reorder Requests

Use:

- `Move up`
- `Move down`
- `Remove`

The table order is the execution order.

## Create a Variable From a Response

1. Select a chain step.
2. In the response editor, highlight the value you want to reuse.
3. Click `Variable from response selection`.
4. Give the variable a name.
5. If the value appears multiple times, choose the correct JSON path when prompted.

## Insert a Variable Into a Request

1. Select the chain step that should use the variable.
2. In the request editor, select the old value or place the cursor where the variable should go.
3. Click `Insert variable`.
4. Choose the variable.

You can also type the marker manually:

```text
{{id}}
```

## Run the Chain

Click `Run chain`.

The log shows:

- Each executed step.
- HTTP status codes.
- Extracted variables.
- Failures that stop execution.

HTTP `4xx` and `5xx` responses, missing variables, or missing JSON paths stop the chain.

## Repeated Runs

Use the `Runs` spinner to execute the complete chain multiple times.

Each run starts from the first step and re-extracts variables from fresh responses.

## Named Chains

Use the chain selector to switch between named chains.

Use `New chain` to create a separate workflow without replacing the current one.

## Save and Load Chains

Use:

- `Save chain`
- `Load chain`

The extension supports the current multi-chain file format and legacy single-chain files.

