# NextMessage · Authorized drafting and delivery

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Module page](../README.md)

Proposed workflow. This repository contains documentation; it does not verify a running service, automation or production deployment.

![Authorized drafting and delivery](../assets/workflow.en.svg)

## Steps

1. Check the authorized thread, audience, sender and purpose. A capability to read an existing message is not permission to reuse or send it.
2. Draft only the information necessary for the stated purpose. Keep the draft separate from the send action; do not share private communications with a new recipient or provider without permission.
3. Before sending, match the exact draft revision, recipients and action to authorization. If any changes, re-check scope rather than reusing approval.
4. If permitted, send the scoped draft once; when result is uncertain, check delivery state rather than immediately repeating the send.
5. Expose delivery honestly as draft, accepted for delivery, confirmed where available, or failed/unknown. Do not interpret delivery as consent.

## Stop condition

Missing sender/recipient permission, changed audience, or a mismatched draft stops delivery.

## Proposed acceptance checks

- A draft alone never sends a message.
- A revised audience prevents reuse of the previous authorization.
- An uncertain send is not counted as sent or automatically repeated.

Reviewed source: [`main` README](https://github.com/human-centered-computing/nextmessage/blob/28f20474131d5cf7873a3c0f1bd2f44075edc5ed/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextMessage).
