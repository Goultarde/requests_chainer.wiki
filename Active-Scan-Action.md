# Active Scan Action

Requests Chainer can start a Burp active scan for selected chain requests.

## Start a Scan

1. Open the `Requests Chainer` tab.
2. Select one or more rows in the request table.
3. Right-click the selection.
4. Choose `Start active scan`.

The selected raw requests are submitted to Burp Scanner.

## Audit Configuration

The action uses Burp's legacy active audit checks.

## When to Use It

Use this when you have built or modified requests in a chain and want to scan the exact resulting request templates.

For workflows that require fresh runtime variables, run the chain first and confirm the templates contain the values or placeholders you expect.

