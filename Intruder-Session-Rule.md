# Intruder Session Rule

Requests Chainer can prepare variables before Intruder sends a request by using a Burp session handling action.

## Workflow

1. Build a chain where one or more requests prepare values used by the final target request.
2. Select the target request in Requests Chainer.
3. Click `Send target to Intruder`.
4. Configure a Burp session handling rule that invokes the Requests Chainer extension action.
5. Start Intruder.

The preceding chain steps run before each matching Intruder request, then variables are rendered into the Intruder request.

## Configure the Burp Rule

In Burp:

1. Open `Settings > Sessions > Session handling rules`.
2. Click `Add`.
3. Add an action: `Invoke a Burp extension`.
4. Select `Requests Chainer - run preceding chain`.
5. Set the scope to include the target URLs you want Intruder to use.
6. Enable the rule and save it.

The extension also includes a `Configure Intruder session rule` button that shows these steps and lets you copy the action name.

## Notes

- The target is identified by the request URL selected when `Send target to Intruder` is clicked.
- Only preceding steps in the selected chain are used to prepare variables.
- If preparation fails, the original Intruder request is allowed to continue.

