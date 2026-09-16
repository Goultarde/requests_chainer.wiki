# Installation

## Download

Download the latest `burp-request-chain.jar` from:

https://github.com/Goultarde/requests_chainer/releases

## Load in Burp Suite

1. Open Burp Suite.
2. Go to `Extensions`.
3. Click `Add`.
4. Select `Java`.
5. Choose `burp-request-chain.jar`.
6. Confirm that the `Requests Chainer` tab appears.

## Build Locally

From the repository root:

```sh
cd chain-extension
./gradlew test jar
```

The generated JAR is:

```text
chain-extension/build/libs/burp-request-chain.jar
```

## Requirements

- Burp Suite with Montoya API support.
- Java compatible with the Gradle project.

