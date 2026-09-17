# Requests Chainer Wiki

Welcome to the requests_chainer wiki!

Requests Chainer is a Burp Suite extension for building ordered HTTP request chains and reusing values extracted from earlier responses.

![Requests Chainer interface](Requests-Chainer.png)

Use this wiki as the practical documentation for installing the extension, chaining requests, configuring Intruder integration, and using scan helpers.

## Quick Links

- [Installation](Installation)
- [Usage Guide](Usage-Guide)
- [Variables and Templates](Variables-and-Templates)
- [Intruder Session Rule](Intruder-Session-Rule)
- [Active Scan Action](Active-Scan-Action)
- [Build and Release](Build-and-Release)
- [Troubleshooting](Troubleshooting)

## What It Does

Requests Chainer helps you:

- Add requests from Burp Proxy history into an ordered chain.
- Extract values from responses and store them as variables.
- Reuse variables in later raw HTTP requests with `{{variableName}}`.
- Run the complete chain repeatedly.
- Save and load chain files.
- Send a target request to Intruder and run preceding chain steps through a Burp session handling action.
- Start an active scan for selected chain requests.

## Current Release

Download the latest JAR from the GitHub releases page:

https://github.com/Goultarde/requests_chainer/releases
