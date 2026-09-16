# Troubleshooting

## The Extension Does Not Appear

Check:

- The JAR was loaded as a Java extension.
- Burp shows no extension loading error.
- The JAR was built from `chain-extension/build/libs/burp-request-chain.jar`.

## A Variable Is Not Replaced

Check:

- The marker is written as `{{variableName}}`.
- The variable was extracted during the same chain run.
- The variable name matches exactly.

## The Chain Stops Early

Common causes:

- A request returned `4xx` or `5xx`.
- A variable could not be extracted.
- A JSON path no longer matches the response.
- A previous request did not return a response.

## Intruder Does Not Run the Preceding Chain

Check:

- You clicked `Send target to Intruder` from Requests Chainer.
- A Burp session handling rule is enabled.
- The rule invokes `Requests Chainer - run preceding chain`.
- The rule scope includes the Intruder target URL.

## Saved Chain Will Not Load

Requests Chainer supports the current multi-chain format and legacy single-chain format.

If loading fails, confirm the file was created by Requests Chainer and was not manually edited in a way that breaks tab-separated records.

